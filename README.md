# hello

## Commit 1 Reflection notes

`handle_connection` runs once per accepted TCP client. It wraps the socket in a `BufReader` so we can read the incoming bytes line by line instead of one byte or one big chunk at a time. It walks those lines until it hits the first empty line, which marks the end of the HTTP request headers (the blank line between headers and optional body in HTTP/1.x). The collected lines are stored in a `Vec` and printed with debug formatting so we can see each header line as its own string.

`BufReader` maintains an internal buffer and fills it from the underlying `TcpStream` in larger reads, which reduces how often we call into the OS while still letting us use convenient iterator APIs like `lines()`. That makes line-oriented parsing cheap and simple for a tutorial server, even though production code would add error handling instead of `unwrap()`.

The first line of the request is the **request line**: method (often `GET`), the path (for example `/` or `/favicon.ico`), and the HTTP version. Following lines are **header** fields in `Name: value` form, such as `Host` (which virtual host the client meant) and `User-Agent` (which client is talking to us). Together they tell the server what resource was asked for and how the client prefers the response. Seeing this printed in the terminal confirms that the browser really opened a TCP connection to our listener and sent a well-formed HTTP request before waiting for a response we have not implemented yet.

## Commit 2 Reflection notes

In Milestone 1 the server read the HTTP request and printed it to the terminal but never wrote anything back to the client, so the browser displayed an empty page or a connection error. Milestone 2 changes `handle_connection` so that after collecting the request headers it constructs and sends a valid HTTP/1.1 response, which is why the browser finally renders a visible page.

The `Content-Length` header is essential: it tells the browser exactly how many bytes the response body contains, so the browser knows when the response is complete and does not wait for more data on a persistent connection. Without it, some browsers would hang waiting for the connection to close before rendering anything.

The sequence `\r\n\r\n` (carriage return + line feed, twice) is the HTTP/1.1 separator between the header section and the body. Each individual header line ends with `\r\n`, and the blank line produced by the second `\r\n` signals that no more headers follow and that the body begins immediately after. If this separator is wrong or missing, the browser cannot parse the response and will display garbage or nothing.

`fs::read_to_string("hello.html")` opens the file at the given relative path, reads its entire contents into a heap-allocated `String`, and returns a `Result<String, io::Error>`. Calling `.unwrap()` on that `Result` extracts the `String` if the file was read successfully, or panics and prints the `io::Error` if the file is missing or unreadable. Using `.unwrap()` is acceptable in a tutorial, but production code would propagate the error to the caller instead of crashing.

The response is assembled with `format!`, which interpolates the status line, the `Content-Length` value computed from `contents.len()`, and the file contents into a single `String`. That string is then written to the `TcpStream` with `write_all`, which keeps writing until all bytes are sent or an error occurs. The browser parses the response, sees a `200 OK` status, reads `Content-Length` bytes from the body, and renders the HTML — completing the full request–response cycle for the first time.

## Commit 3 Reflection notes

In HTTP/1.x the very first line of every request is the **request line**, which has exactly three space-separated fields: the method (`GET`, `POST`, etc.), the request-target (the path such as `/` or `/about`), and the protocol version (`HTTP/1.1`). Everything a server needs in order to choose a response — which resource was requested and how — is encoded in that single line, so reading only that line with `buf_reader.lines().next().unwrap().unwrap()` is sufficient to make routing decisions without consuming the rest of the request.

The `match &request_line[..]` expression borrows the request line as a `&str` and compares it against literal patterns. The pattern `"GET / HTTP/1.1"` matches only requests for the root path using the GET method and HTTP 1.1; any other combination falls through to the wildcard arm `_`, which returns the 404 status and the error page. This is deliberately minimal: a production router would parse the path and method separately and support many routes, but for a tutorial one `match` is sufficient to show the concept.

The key structural improvement in this milestone is that the code to build and send the response — reading the file, computing `Content-Length`, formatting the string, and writing to the stream — appears **exactly once** after the match, not once per branch. In Milestone 2 (where only the success path existed) this duplication was not yet visible, but once you add a second branch the temptation is to copy-paste the same response logic into each arm. Doing so creates two maintenance hazards: the two copies can silently drift apart, and every future change must be applied in multiple places. Binding only the values that differ (`status_line` and `filename`) in the match arms and sharing the response-building logic below keeps the code DRY and ensures that both paths always follow identical serialisation rules.

When a browser requests any path other than `/` — for example `/about`, `/favicon.ico`, or a typo — the wildcard arm produces `("HTTP/1.1 404 NOT FOUND", "404.html")`, and the server responds with the error page. The 404 status code tells the browser that the resource does not exist on this server, which is the semantically correct answer. Without this validation step the server silently returned `hello.html` for every URL, misleading both the user and any HTTP client inspecting the status code.

Real web frameworks (Axum, Actix-web, Express, Django) use the same conceptual split: a **router** inspects the method and path to select a handler, and the handler produces a response. The match expression here is a trivial router and the response-building block is the handler body. Understanding this structure at the raw TCP level makes the abstractions provided by frameworks much easier to reason about, because they are ultimately doing the same parse-then-dispatch work with more ergonomics layered on top.
