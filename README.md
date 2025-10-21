# HTTP Server

A lightweight HTTP/1.1 server built in **C++** using low-level socket programming with `sys/socket.h`.  
This project demonstrates manual handling of TCP connections, request parsing, and dynamic response generation.

---

## Features

- **Low-Level Socket Programming** – Built directly on `sys/socket.h` for socket creation, binding, listening, and accepting connections.  
- **HTTP/1.1 Compliant** – Handles GET requests, response headers, and content-length management.  
- **JSON Endpoints** – Supports routes like `/hello` and `/time` with dynamically generated responses.  
- **Error Handling** – Graceful recovery from connection and I/O failures with detailed console logging.  
- **Modular Design** – Clear separation between connection handling, routing, and response generation.
