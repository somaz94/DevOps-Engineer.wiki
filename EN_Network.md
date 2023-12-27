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

### 3. What is AS (Autonomous System)?

AS stands for **Autonomous System** and is a group of routers managed by one network manager, a group of routers operated under one management regulation, or a group of routers composed of one management strategy.

#### Interior Routing Protocols
- Protocol used by routers to exchange routing information between routers within the AS
- Types: `RIP, IGRP, EIGRP, OSPF`

#### Exterior Routing Protocols
- Protocol used by routers to exchange routing information externally between ASs
- Type: `EGP, BGP (nowadays, the trend is to use BGP rather than EGP)`

#### Necessity of AS
You can manage the information contained in the router efficiently and provide Internet services more easily.
The routers in the AS only know the internal network information about the routers belonging to their own AS, and when going outside, that is, outside the AS, they ask the ASBR (Autonomous System Boundary Router), the gatekeeper router, for information and then go out to the external Internet. will be.
The gatekeeper router ASBR has information about other ASs adjacent to its own AS and has
It serves to provide information to the router coming from an external AS to its own AS.
Because of this system, routers do not need to have information about all networks around the world even when connected to the Internet.
All you need is information about the AS you belong to.
At this time, the routing protocol used by the router inside the AS is called Interior Routing Protocols or IGP.
The routing protocols used to exchange routing information between ASs, that is, outside the AS, are called Exterior Routing Protocols, or EGP.

---

### 4. What is BGP (Border Gateway Protocol)?

BGP is Border Gateway Protocol. The protocol between BGs (Border Gateways) located at the edge of the AS is called BGP.
Therefore, not all BGP protocols connect different ASs.
So, of course, it is involved in connections between BGs belonging to different ASs, but it is also involved in connections between BGs within the same AS. According to these differences in roles, BGP is largely divided into two types.

#### iBGP
BGP is responsible for connecting border gateways on the same AS.

#### eBGP
BGP, inter-AS routing, is responsible for connecting border gateways on different AS.

<br/>

Additionally, the BGP router uses the decision-making algorithm and policy set in the AS peering contract to analyze the data it collects through prefix declarations and select the optimal peer to send each packet stream to at that point.
In most cases, the path with the fewest number of network hops is chosen, but longer paths may be faster due to congestion and delay.
As traffic travels through an AS and reaches another BGP router connected to another AS, this process repeats until the data reaches the AS where the destination site is located.
TCP port 179 is used and exchanged using unicast method.
Unlike IGP, it is possible to form a BGP Peer (Neighbor) relationship with devices that are not directly connected.

#### Network communication method

**Unicast (1:1)**
- One-to-one communication where origin and destination must be accurate
- One-to-one method in which one transmitting node transmits data to one receiving node

**Broadcast(1:All)**
- A way to communicate with all devices in the network I belong to
- Affects the performance of individual PCs and overall network traffic.

**Multicast(1:Group)**
- Used when information needs to be sent to a specific group of people at the same time (ex. 8 out of 10 people)
- Prevent unnecessary traffic or performance degradation by selectively transmitting data

**Anycast (1:1)**
- Method of communicating with the nearest node
- The difference with unicast is that the sending node transmits data to only one of the receiving nodes connected to the network.

---
