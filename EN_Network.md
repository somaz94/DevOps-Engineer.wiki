### 1. HTTP vs HTTPS

#### 1) HTTP
HTTP (Hypertext Transfer Protocol) is the protocol used for transmitting data over the web, including HTML, images, and multimedia content. Data transferred via HTTP is unencrypted, making it susceptible to security threats.

Here's how HTTP works:

- A client sends an HTTP request to the server, which includes an HTTP method (GET, POST, etc.) and a URI (Uniform Resource Identifier).
- GET requests data, while POST submits data to the server.
- The server responds with an HTTP message that has a status code (like 200 for success) and the requested content.
- The client processes this content, rendering web pages from files like `HTML, CSS, and JavaScript`.

#### 2) HTTPS
HTTPS (HTTP Secure) encrypts data transfers using SSL (Secure Sockets Layer) or TLS (Transport Layer Security) and verifies server identities with certificates.

The HTTPS process goes as follows:

- A client connects to an HTTPS-protected server using an SSL/TLS-capable browser.
- The server shares its SSL/TLS certificate, which includes a public key and certification authority (CA) details.
- The client authenticates the server's certificate using the CA's public key.
- The client then creates a session key, encrypts it with the server's public key, and sends it over.
- The server decrypts the session key with its private key.
- Encrypted HTTPS communication is now established, securing the data exchange.
- Using HTTPS ensures data privacy and security, protecting against eavesdropping and man-in-the-middle attacks.

<br/>
