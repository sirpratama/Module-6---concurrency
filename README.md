# hello

## Commit 1 Reflection notes

`handle_connection` runs once per accepted TCP client. It wraps the socket in a `BufReader` so we can read the incoming bytes line by line instead of one byte or one big chunk at a time. It walks those lines until it hits the first empty line, which marks the end of the HTTP request headers (the blank line between headers and optional body in HTTP/1.x). The collected lines are stored in a `Vec` and printed with debug formatting so we can see each header line as its own string.

`BufReader` maintains an internal buffer and fills it from the underlying `TcpStream` in larger reads, which reduces how often we call into the OS while still letting us use convenient iterator APIs like `lines()`. That makes line-oriented parsing cheap and simple for a tutorial server, even though production code would add error handling instead of `unwrap()`.

The first line of the request is the **request line**: method (often `GET`), the path (for example `/` or `/favicon.ico`), and the HTTP version. Following lines are **header** fields in `Name: value` form, such as `Host` (which virtual host the client meant) and `User-Agent` (which client is talking to us). Together they tell the server what resource was asked for and how the client prefers the response. Seeing this printed in the terminal confirms that the browser really opened a TCP connection to our listener and sent a well-formed HTTP request before waiting for a response we have not implemented yet.

## Commit 2 Reflection notes

The biggest thing I noticed moving from Milestone 1 to this one is that Milestone 1 was essentially eavesdropping — we could read what the browser sent but said nothing back. The browser just hung there waiting. Adding the response finally makes the whole TCP handshake mean something.

fs::read_to_string("hello.html") reads the file from disk into a String. The path is relative to wherever cargo run is executed, which is the project root, not src/. I got this wrong mentally at first — I kept thinking the path resolves from where main.rs lives. It doesn't.

The \r\n\r\n in the response format is not arbitrary. HTTP/1.1 requires carriage return + newline to end each header line, and then a blank line (another \r\n) to signal that headers are finished and the body starts. Without that blank line, the browser doesn't know where headers end and content begins. I tested this mentally: if you write just \n\n instead, some browsers handle it fine, others don't. The spec says \r\n, so we follow the spec.

Content-Length tells the browser exactly how many bytes to expect in the body. Without it, the browser would have to read until the connection closes to know if it got everything. With it, the browser can display the page as soon as it receives that many bytes even if the connection stays open. For our tiny HTML file it makes no visible difference, but for a large file it matters a lot.

unwrap() here is a conscious shortcut. If hello.html doesn't exist at the right path, the server panics instead of returning a proper 500 error. For a tutorial this is fine. In production you'd match on the Result and return an appropriate HTTP error response instead of crashing the whole server.

## Commit 3 Reflection notes

Before this milestone, the server read all the request headers into a Vec and then... ignored them completely. This milestone trims that down to just the first line, which is all you actually need to decide what to do with the request.

The request line has three parts: the method (GET), the path (/ or /bad or whatever), and the HTTP version (HTTP/1.1). Everything else — Host, User-Agent, Accept-Encoding — is metadata about the client and the request preferences. For our purposes, the only thing that changes which file we serve is the path in that first line.

The refactoring point here is more interesting than it first looks. Before refactoring, you'd have something like: if the path matches, read hello.html, format a 200 response, write it; otherwise read 404.html, format a 404 response, write it. That's the response-building code duplicated twice. If you later change how responses are formatted (say, add a Date header), you'd have to update it in two places and remember both exist. Extracting status_line and filename as the only variables that differ collapses this into one code path.

The match &request_line[..] syntax does a string slice comparison rather than comparing String to String. This avoids an allocation. It's a small thing but it starts to feel natural once you write Rust for a bit.

Visiting /bad now gets a proper 404 response with the 404.html body rather than a hanging connection or a mismatch between status code and body content. Real web servers route on the full URL including query parameters, headers like Host for virtual hosting, and HTTP method. We're only doing path-based routing on GET, but the principle is the same.

## Commit 4 Reflection notes

This milestone exists purely to make you feel the problem before solving it. Running the experiment with two browser tabs is worth doing even if you already know what will happen, because there's a difference between knowing "single-threaded means requests queue up" and watching a browser tab actually sit there frozen for 10 seconds because another tab asked for /sleep.

What happens at the OS level: when thread::sleep(Duration::from_secs(10)) runs, the main thread is suspended. The OS scheduler parks it and moves on to other things. Our server has only one thread, so while that thread sleeps there is literally nothing running that could accept and process the next connection. The TCP listener might buffer the incoming connection at the kernel level, but our code never gets to call handle_connection on it until the sleep finishes.

This is different from what most people imagine "slow" means. The server isn't slow because the CPU is busy doing something hard. It's slow because the only thread available is doing nothing, just sleeping. The CPU could be processing other requests with no extra cost. It just can't, because we never gave it a second thread to do so.

Think about this at scale. If the server handles 1000 requests per second normally, one request that takes 10 seconds doesn't just slow down those 10 seconds of traffic — it blocks every request that arrives during those 10 seconds. Under any real load that creates a cascade. Users retry, which creates more connections, which queue up further. This is how a single slow database query on an untuned single-threaded server can take down the whole thing.

From the module's framing using Amdahl's Law: the parallel portion of this server is currently 0%. Adding more CPU cores does nothing because the program never uses more than one. Milestone 5 changes that by splitting connection handling across multiple threads, which is the parallel portion that Amdahl's Law can actually reward.

## Commit 5 Reflection notes

The ThreadPool approach is different from just spawning a new thread per request. The difference matters. Spawning a thread per request means if 10,000 connections arrive simultaneously, you get 10,000 threads. Each thread consumes memory for its stack (typically 8MB by default on Linux). That's 80GB just for stacks. The server dies before processing anything. A bounded pool with 4 workers means at most 4 threads ever exist, regardless of how many connections come in. Requests beyond those 4 wait in the channel queue instead.

The Worker is what actually runs the jobs. Each Worker is a thread sitting in a loop, waiting to receive a Job from the channel. When one arrives it runs the job closure and then immediately goes back to waiting. The ThreadPool holds the sending end of that channel and hands jobs off through execute(). The two structs together are an implementation of the producer-consumer pattern that's been around since the early days of concurrent programming.

Arc<Mutex<Receiver<Job>>> is three layers and each one is doing something distinct. Arc lets multiple Worker threads hold a reference to the same receiver without any one of them owning it — if ownership transferred to one Worker, the others couldn't access it at all. Mutex ensures only one Worker at a time can actually call recv() on the channel, because mpsc::Receiver is not safe to access from multiple threads simultaneously. Without the Mutex, two Workers might both see a job and both try to run it. The Arc is for sharing, the Mutex is for exclusion.

The Drop implementation is what makes shutdown clean rather than abrupt. When the ThreadPool drops, it first takes the sender out of the Option and drops it. Dropping the sender closes the channel. Workers blocking on recv() now get an Err back, which our loop matches on to break out and let the thread finish. Then join() on each worker thread waits until they actually exit. Without this, dropping the pool while Workers are mid-job would be unsafe.

The thing that made this easier in Rust than it would have been in Java or C is that I didn't have to remember the thread safety rules — the compiler enforced them. When I first tried to share the receiver without Arc, Rust told me it couldn't move the receiver into multiple closures. When I tried Mutex without Arc, it told me Mutex<Receiver> isn't Send across threads on its own. The compiler's error messages were essentially a checklist of what the correct design needs to look like. I'm told this is what the Rust community calls "fearless concurrency" — you can write concurrent code and trust that if it compiles, the data races are gone.

## Commit Bonus Reflection notes

new() panicking on invalid input is fine for internal code where you control every call site and can guarantee the invariant holds. If you write ThreadPool::new(4) in your own main(), you know 4 is valid and the panic will never trigger. But if ThreadPool is a library type that other developers call, they can't always guarantee what value they're passing in. A user might pass a size from a config file, from user input, from a command-line argument — any of those could be zero. Panicking in that case crashes the whole program with no chance for the caller to recover.

build() returning Result<ThreadPool, String> gives the caller a choice. They can match on the error and show a friendly message to the user, fall back to a default size, or log the problem and exit gracefully. new() removes that choice entirely.

The Rust convention is roughly: new() for cases where failure is a programming error (wrong input means the caller has a bug), build() or similar for cases where failure is a runtime condition (wrong input comes from external data). The distinction is about who's responsible for the failure. If I write ThreadPool::new(0) in my own code, that's my bug. If I write ThreadPool::build(config.pool_size) and config gives me 0, that's a config problem the program can handle.

For a binary (an executable you run), panicking on misconfiguration is sometimes acceptable. For a library (code other people depend on), it's generally bad practice because you're taking away the caller's ability to handle errors in their own way. The Rust standard library itself follows this: Vec::new() never fails, but operations that might fail return Result or Option.

Returning Err(String::from("...")) here is a simple version. A more complete library would define a custom error type that implements std::error::Error, which lets callers use ? to propagate it and integrates with the broader Rust error handling ecosystem. For this tutorial, a String error is honest enough.
