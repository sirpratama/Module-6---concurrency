# hello

## Commit 1 Reflection notes

`handle_connection` runs once per accepted TCP client. It wraps the socket in a `BufReader` so we can read the incoming bytes line by line instead of one byte or one big chunk at a time. It walks those lines until it hits the first empty line, which marks the end of the HTTP request headers (the blank line between headers and optional body in HTTP/1.x). The collected lines are stored in a `Vec` and printed with debug formatting so we can see each header line as its own string.

`BufReader` maintains an internal buffer and fills it from the underlying `TcpStream` in larger reads, which reduces how often we call into the OS while still letting us use convenient iterator APIs like `lines()`. That makes line-oriented parsing cheap and simple for a tutorial server, even though production code would add error handling instead of `unwrap()`.

The first line of the request is the **request line**: method (often `GET`), the path (for example `/` or `/favicon.ico`), and the HTTP version. Following lines are **header** fields in `Name: value` form, such as `Host` (which virtual host the client meant) and `User-Agent` (which client is talking to us). Together they tell the server what resource was asked for and how the client prefers the response. Seeing this printed in the terminal confirms that the browser really opened a TCP connection to our listener and sent a well-formed HTTP request before waiting for a response we have not implemented yet.
