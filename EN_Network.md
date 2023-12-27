### 1. HTTP vs HTTPS

#### HTTP
HTTP (Hypertext Transfer Protocol) is the protocol used for transmitting data over the web, including HTML, images, and multimedia content. Data transferred via HTTP is unencrypted, making it susceptible to security threats.

Here's how HTTP works:

- A client sends an HTTP request to the server, which includes an HTTP method (GET, POST, etc.) and a URI (Uniform Resource Identifier).
- GET requests data, while POST submits data to the server.
- The server responds with an HTTP message that has a status code (like 200 for success) and the requested content.
- The client processes this content, rendering web pages from files like `HTML, CSS, and JavaScript`.

#### HTTPS
HTTPS (HTTP Secure) encrypts data transfers using SSL (Secure Sockets Layer) or TLS (Transport Layer Security) and verifies server identities with certificates.

The HTTPS process goes as follows:

- A client connects to an HTTPS-protected server using an SSL/TLS-capable browser.
- The server shares its SSL/TLS certificate, which includes a public key and certification authority (CA) details.
- The client authenticates the server's certificate using the CA's public key.
- The client then creates a session key, encrypts it with the server's public key, and sends it over.
- The server decrypts the session key with its private key.
- Encrypted HTTPS communication is now established, securing the data exchange.
- Using HTTPS ensures data privacy and security, protecting against eavesdropping and man-in-the-middle attacks.

---

### 2. What is OSI 7 layer & TCP/IP 4 layer?

OSI layer 7 and TCP/IP layer 4 are both components of the network protocol stack. However, each constructs the hierarchy in a different way.
Comparing the 7th layer of OSI and the 4th layer of TCP/IP, the top three layers of the OSI model, the session layer, presentation layer, and application layer, are responsible for functions related to application programs, and standard protocols are defined for them.
On the other hand, in the TCP/IP model, the application layer includes TCP and UDP protocols, so it serves to connect the application layer and the transport layer.

While the session layer and presentation layer are responsible for functions such as data format conversion, data structuring, compression, and encryption, the TCP/IP model has no layer responsible for these functions. These functions can be handled directly in the application layer.

#### OSI Layer 7

OSI layer 7 stands for Open Systems Interconnection model. This model is a reference model for the network protocol stack developed by the International Organization for Standardization (ISO).

Layer 7 consists of:

- **Physical Layer**: A layer that transmits electrical and physical signals.
  - Protocol: `Ethernet, Fast Ethernet, Gigabit Ethernet, Wi-Fi, Bluetooth, USB`
- **Data Link Layer**: Responsible for reliable data transmission in the network.
  - Protocol: `Ethernet, Token Ring, FDDI, HDLC, PPP, SLIP`
- **Network Layer**: Selects the path to deliver data to the destination and manages packet transmission.
  - Protocol: `IP, ICMP, ARP, RARP, OSPF, BGP, IS-IS`
- **Transport Layer**: Ensures data transmission and is responsible for error detection and recovery.
  - Protocol: `TCP, UDP, SCTP`
- **Session Layer**: Manages the connection between users at both ends and controls the communication method.
  - Protocol: `NetBIOS, RPC, SQL`
- **Presentation Layer**: Converts the format of data or performs processing such as encryption and decryption.
  - Protocol: `JPEG, MPEG, SMB`
- **Application Layer**: This is a layer that provides services to applications.
  - Protocol: `HTTP, FTP, SMTP, POP3, IMAP, Telnet, SSH`

#### TCP/IP Layer 4

TCP/IP layer 4 refers to the Transmission Control Protocol/Internet Protocol model. This model is a reference model for the Internet Protocol stack. The 4th layer is composed as follows.

- **Network Interface Layer**: Manages the physical network. It performs the roles of the physical layer and data link layer. Equipment such as network interfaces and LAN cards are used in this layer.
- **Internet Layer**: Data is transmitted using IP addresses. It performs the role of the network layer. The IP protocol is used in this layer.
- **Transport Layer**: Ensures data transmission using TCP or UDP protocols and is responsible for error detection and recovery. It performs a role corresponding to the transport layer of the OSI model.
- **Application Layer**: This is a layer that provides services to applications. It performs the roles of the application layer, expression layer, and session layer of the OSI model. Protocols such as HTTP, FTP, and SMTP are used in this layer.

---
