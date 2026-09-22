# Network: Basics & Reference

## References

<br/>

### 1. HTTP vs HTTPS

> One-line answer: **HTTP communicates in plaintext and is vulnerable to eavesdropping and tampering, while HTTPS adds TLS encryption, server authentication, and integrity. HTTP uses port 80, HTTPS port 443.**

#### HTTP

HTTP defines how data is transferred between a web browser and a server.

This data can include HTML, images, video, audio, and content in other formats.

HTTP is generally transmitted as unencrypted text. As a result, it is vulnerable from a security standpoint.

HTTP works as follows.

- The client sends an HTTP request message to the server.
  - This request message consists of an HTTP method (GET, POST, PUT, DELETE, etc.) and a request URI (Uniform Resource Identifier).
  - The GET method requests data from the server, while the POST method sends data from the client to the server, and so on.
- The server receives the client's request, locates the requested data, and sends back an HTTP response message.
  - This response message consists of a status code (200, 404, 500, etc.) and a response body.
  - The status code indicates whether the client's request succeeded, and the response body contains the requested data.
- The client interprets the response message received from the server and may send additional requests as needed.
  - For example, when the client requests a web page, the server sends a response that includes files such as `HTML, CSS, JavaScript`.
  - The client then receives these files and renders the web page.

#### HTTPS

HTTPS is the secure version of HTTP.

HTTPS uses SSL (Secure Sockets Layer) or TLS (Transport Layer Security) to encrypt data and uses certificates to verify the identity of the server it communicates with.

With HTTPS, data is encrypted when transmitting sensitive information, so no one in the middle can intercept and read it.

In short, HTTP transmits data over an unencrypted internet connection, whereas HTTPS transmits data over an encrypted connection.

Using HTTPS maintains the confidentiality and integrity of data and protects against man-in-the-middle attacks and other security threats.

HTTPS works as follows.

- The client connects to an HTTPS-protected server. At this point, the client must use a browser that supports SSL/TLS.
- The client requests the server's public key. To this end, the server sends an SSL/TLS certificate. The certificate includes the public key for securing communication between the client and server, information about the certificate authority, and so on.
- The client verifies the server's certificate. To do this, the client uses the certificate authority's public key to confirm that the server's public key is correct.
- The client generates a session key. This session key is a symmetric key used to encrypt communication between the client and server.
- The client encrypts the session key using the server's public key and sends it to the server.
- The server decrypts the session key using its own private key.
- The client and server now carry out encrypted HTTPS communication using the session key.

#### Reference

- [What is HTTP / HTTPS?](https://somaz.tistory.com/175)

---

### 2. What are the OSI 7 Layers & TCP/IP 4 Layers?

> One-line answer: **OSI conceptualizes communication into 7 layers (physical, data link, network, transport, session, presentation, application), while TCP/IP is the practical model that condenses them into 4 layers (network access, internet, transport, application).**

Both the OSI 7 layers and the TCP/IP 4 layers are components of a network protocol stack. However, each organizes its layers in a different way.

Comparing the OSI 7 layers and the TCP/IP 4 layers, the top three layers of the OSI model — the session layer, presentation layer, and application layer — handle functions related to applications, and standard protocols are defined for them.

On the other hand, the TCP/IP model places TCP and UDP in the transport layer and merges the OSI session, presentation, and application layers into a single application layer.

While the session layer and presentation layer handle functions such as data format conversion, data structuring, compression, and encryption, the TCP/IP model has no layer responsible for these functions. These functions can be handled directly at the application layer.

#### OSI 7 Layers

The OSI 7 layers refer to the Open Systems Interconnection model. This model is a reference model for the network protocol stack developed by the International Organization for Standardization (ISO).

The 7 layers are composed as follows:

- **Physical Layer**: The layer that transmits electrical and physical signals.
  - Protocols: `Ethernet, Fast Ethernet, Gigabit Ethernet, Wi-Fi, Bluetooth, USB`
- **Data Link Layer**: Responsible for reliable data transmission across the network.
  - Protocols: `Ethernet, Token Ring, FDDI, HDLC, PPP, SLIP`
- **Network Layer**: Selects the path to deliver data to its destination and manages packet transmission.
  - Protocols: `IP, ICMP, ARP, RARP, OSPF, BGP, IS-IS`
- **Transport Layer**: Guarantees data delivery and is responsible for error detection and recovery.
  - Protocols: `TCP, UDP, SCTP`
- **Session Layer**: Manages connections between users at both ends and controls the communication method.
  - Protocols: `NetBIOS, RPC, SQL`
- **Presentation Layer**: Performs processing such as data format conversion, encryption, and decryption.
  - Protocols: `JPEG, MPEG, SMB`
- **Application Layer**: The layer that provides services to applications.
  - Protocols: `HTTP, FTP, SMTP, POP3, IMAP, Telnet, SSH`

#### TCP/IP 4 Layers

The TCP/IP 4 layers refer to the Transmission Control Protocol/Internet Protocol model. This model is the reference model for the internet protocol stack.

The 4 layers are composed as follows.

- **Network Interface Layer**: Manages the physical network. It performs the roles of the physical layer and the data link layer. At this layer, equipment such as network interfaces and LAN cards is used.
- **Internet Layer**: Transmits data using IP addresses. It performs the role of the network layer. At this layer, the IP protocol is used.
- **Transport Layer**: Uses TCP or UDP protocols to guarantee data delivery and is responsible for error detection and recovery. It performs the role corresponding to the transport layer of the OSI model.
- **Application Layer**: The layer that provides services to applications. It performs the roles of the application, presentation, and session layers of the OSI model. At this layer, protocols such as HTTP, FTP, and SMTP are used.

#### Reference

- [What are the OSI 7 Layers & TCP/IP 4 Layers?](https://somaz.tistory.com/176)

---

### 3. What is an AS (Autonomous System)?

> One-line answer: **A collection of routers/networks operated by a single administrative authority, holding a unique AS number and exchanging routes with other ASes via BGP — the unit of internet routing.**

AS stands for **Autonomous System** — a group of routers managed by a single network administrator, a group of routers operated under a single administrative policy, or a group of routers configured under a single management strategy.

#### Interior Routing Protocols

- Protocols used by routers to exchange routing information among themselves within an AS
- Types: `RIP, IGRP, EIGRP, OSPF`

#### Exterior Routing Protocols

- Protocols used by routers to exchange routing information between ASes (externally)
- Types: `EGP, BGP (BGP is more commonly used than EGP these days)`

#### Why an AS is Needed

It allows routers to manage the information they hold efficiently and makes internet service simpler.

Routers within an AS only know internal network information about the routers belonging to their own AS. When traffic needs to go outside — that is, beyond the AS — the router asks the AS's gatekeeper, the ASBR (Autonomous System Boundary Router), for information before heading out to the external internet.

The gatekeeper router, the ASBR, holds information about other ASes adjacent to its own AS, and it serves to provide information to routers leaving its AS or to routers entering its AS from external ASes.

Because of this system, even when routers connect to the internet, they do not need to hold information about every network in the world; they only need information about the AS they belong to.

At this point, the routing protocol a router uses within an AS is called an Interior Routing Protocol (IGP), and the routing protocol used to exchange routing information between ASes — that is, externally — is called an Exterior Routing Protocol (EGP).

#### Reference

- [What is AS, BGP (Border Gateway Protocol)?](https://somaz.tistory.com/144)

---

### 4. What is BGP (Border Gateway Protocol)?

> One-line answer: **The internet's standard inter-AS routing protocol (EGP), a path-vector protocol that selects the best route using attributes like AS-PATH.**

BGP is the Border Gateway Protocol. The protocol between the BGs (Border Gateways) located at the edges of ASes is called BGP.

Therefore, not all BGP protocol connections link different ASes.

So while it is of course involved in connections between BGs belonging to different ASes, it is also involved in connections between BGs within the same AS. According to this difference in roles, BGP is broadly divided into two types.



#### iBGP

The BGP responsible for connections between Border Gateways within the same AS.



#### eBGP

The BGP responsible for connections between Border Gateways in different ASes — that is, inter-AS routing.

<br/>

In addition, a BGP router uses the decision-making algorithms and policies set in the AS peering agreements to analyze the data it collects through prefix announcements and selects the optimal peer to send each packet stream to at that moment.

When policy attributes (such as Local Preference) are equal, the path through the fewest ASes (shortest AS-PATH) is selected, but BGP does not consider latency, so a longer path may actually be faster due to congestion and delay.

As traffic travels through an AS and reaches another BGP router connected to another AS, this process repeats until the data reaches the AS where the destination site is located.
It uses TCP port 179 and exchanges data via unicast.

Unlike IGP, it is possible to form a BGP Peer (Neighbor) relationship with a device that is not directly connected.

#### Network Communication Methods

**Unicast (1:1)**

- One-to-one communication where the source and destination must be exact
- A one-to-one method in which a single sending node transmits data to a single receiving node

**Broadcast (1:All)**

- A method of communicating with all devices within the network you belong to
- Affects the performance of individual PCs and also affects overall network traffic

**Multicast (1:Group)**

- Used when information must be sent simultaneously to a specific subset (e.g., 8 of 10 people)
- Transmits data selectively to prevent unnecessary traffic or performance degradation

**Anycast (1:1)**

- A method of communicating with the nearest node
- The difference from unicast is that the sending node transmits data to only one of the reachable nodes connected to the network

#### Reference

- [What is AS, BGP (Border Gateway Protocol)?](https://somaz.tistory.com/144)

---

### 5. What is an HTTP Method?

> One-line answer: **GET (read), POST (create), PUT (full update), PATCH (partial update), DELETE (remove), etc. define actions on resources — and their safe/idempotent properties drive caching and retry design.**

An HTTP method is **a way for the client to indicate to the web server what kind of action it wants**.
Each method is designed to perform a specific kind of operation.

#### GET

- Mainly used to retrieve information from the server. (Get)
- A GET request is not used to change or create data; it is used only to read data.



#### POST

- Mainly used to add a resource to the server. (Create)
- Used when the client wants to create a resource on the server.
- A POST request sends data to the server and asks the server to use that data to create a new resource or update an existing one.



#### HEAD

- Almost identical to a GET request, but it returns only the HTTP header information without the actual body content. (No Body)
- There is no body in the response.
- It is efficient because you can obtain information about a resource without actually fetching it.

#### PUT

- Used to update the entire content of the resource corresponding to a specific URL. (Update)
- If a resource already exists at that URL, the PUT request replaces it with the new one; if the resource does not exist, it creates a new resource.



#### DELETE

- Used to remove a specific resource.
- A DELETE request usually does not include data in the response body when it succeeds.



#### PATCH

- Used to apply partial changes to a resource.
- Because a PATCH request changes only a part, it can be more efficient than a PUT request.



#### OPTIONS

- Used to check which methods a resource supports.
- An OPTIONS request returns a list of HTTP methods available for that resource along with an "Allow" header.



#### TRACE

- Mainly used for diagnostic purposes.
- A TRACE request is sent from the client to the server and can be used to check what changes or additions are made along the way. When the TRACE request reaches the server, the server returns the request as-is in the response body.
- This allows the client to verify how the request was processed.



#### CONNECT

- Mainly used to create a network tunnel. The most common example is the SSL tunnel for HTTPS communication.
- When a client uses the CONNECT method, the web server establishes a network connection with the destination server and relays data between the client and the destination server.

#### Reference

- [What is an HTTP Method? / HTTP Status Code](https://somaz.tistory.com/236)

---

### 6. What is an HTTP Status Code?

> One-line answer: **1xx (informational), 2xx (success), 3xx (redirect), 4xx (client error), and 5xx (server error) classify the response outcome so the client can decide its next action.**

An HTTP status code is **a way for the server to convey the result of request processing to the client in an HTTP response**.

This code consists of three digits, and each digit means the following.

- **1xx (Informational)**: Indicates that the request has been received and the process is continuing.
- **2xx (Successful)**: Indicates that the request was successfully received, understood, and accepted. The most common code is `200 OK`, indicating that the request was processed successfully.
- **3xx (Redirection)**: Indicates that the client must take additional action to complete the request. For example, `301 Moved Permanently` indicates that the URI of the requested resource has changed and provides the new URI to the client.
- **4xx (Client Error)**: Indicates that the client's request is malformed or cannot be completed. The most commonly seen code is `404 Not Found`, returned when the requested resource cannot be found on the server.
- **5xx (Server Error)**: Indicates that the server failed to process a valid request. `500 Internal Server Error` is the most common code indicating a problem on the server.

#### Reference

- [What is an HTTP Method? / HTTP Status Code](https://somaz.tistory.com/236)

---

### 7. What is DNS?

> One-line answer: **A distributed hierarchical directory that resolves domain names to IP addresses, querying Root → TLD → Authoritative in order and using caching for performance.**

DNS (Domain Name System) is a system used on the internet to convert host names (domain names) into actual IP addresses.

#### Root DNS Server

The Root DNS server is one of the most important DNS servers on the internet. This server is distributed worldwide and serves as the top-level DNS server for all domain names on the internet, forming the foundation of the entire internet DNS system.

It also manages the root domain name. The root domain name is the top-level domain name among the domain names used on the internet. The root domain name is represented by a `.` (dot). For example, in `www.aaa.com.` the trailing `.` is the root, and `.com` is the top-level domain (TLD) beneath it.

The Root DNS server knows the IP addresses of the TLD DNS servers. Therefore, when a user performs a query for the domain name `www.aaa.com`, it first asks the Root DNS server where the TLD DNS server for that domain name is. The Root DNS server then returns the IP address of the TLD DNS server, and the user's DNS query is subsequently forwarded to that TLD DNS server.

In other words, the Root DNS server is the starting point for all DNS servers on the internet and plays the core role in the entire internet DNS system. Root DNS servers are distributed worldwide and are managed by ICANN (Internet Corporation for Assigned Names and Numbers).




#### TLD DNS Server (Top-Level Domain)

A TLD DNS server is a DNS server that manages the top-level domain names used on the internet. As DNS servers for top-level domain names such as `.com, .org, .edu`, they process DNS queries for each domain name.

A TLD DNS server manages the IP addresses and other DNS record information for each TLD domain name. For example, the TLD DNS server for the .com domain name processes all DNS queries for .com domain names. The main purpose of these DNS queries is to find the IP address for the given domain name.



TLD DNS servers are also registered with ICANN (Internet Corporation for Assigned Names and Numbers) and cooperate with the domain name registrars that use the relevant TLD domain name to update information about those domain names.

A TLD DNS server receives queries sent to the address the Root DNS server handed out. The Root DNS server does not forward the query; it answers with the IP address of the relevant TLD DNS server, and the TLD DNS server in turn answers with the address of the domain's authoritative DNS server.

Therefore, the TLD DNS server plays an important role in processing DNS queries for all domain names on the internet. TLD DNS servers are distributed worldwide and are managed by domain name registrars and ICANN.




#### Second-Level DNS Server (Authoritative DNS Server)

Second-Level DNS is one of the core elements of DNS — a DNS server that provides IP address information for a specific domain name.

It generally refers to the nameserver of a domain/hosting provider.



It also serves as the final responder that holds the information for that domain name. For example, if there is a DNS server that knows the IP address for the `aaa.com` domain name, that DNS server is the Second-Level DNS server.

#### DNS Records

A DNS record is a data item used in the Domain Name System (DNS) to map a domain name to the IP address associated with that domain. A DNS record contains information related to a domain name and is used by servers that perform DNS queries.

There are many types of DNS records. The following are a few examples of common DNS record types.

- **A Record**: Maps a domain name to an IP address. This record is used to resolve a domain name into an IP address.
- **CNAME Record**: Maps a domain name to another domain name. This record is used to change a domain name to another domain name.
- **MX Record**: Specifies the priority of the mail servers associated with a domain name. This record is used to find the mail server associated with a domain name when sending email.
- **NS Record**: Identifies the authoritative DNS servers for a domain name. This record is used to find the authoritative DNS server for a domain name when a DNS query is performed.
- **TXT Record**: Contains text information associated with a domain name. This record is used for various purposes such as security and authentication.
- **SPF (Sender Policy Framework) Record**: Used to verify a domain name's email-sending authorization in order to prevent email spam. The SPF record looks up the domain name to verify email-sending authorization, thereby preventing email spam for that domain name.
- **SRV (Service) Record**: Used to identify the location of a specific service provided by a DNS server. This record is used to find the location of specific services such as web services, VoIP, and FTP.
- **AAAA Record**: Used to map an IPv6 address to a domain name. IPv6 is a new IP addressing scheme developed to solve the address exhaustion problem of IPv4.
- **SOA (Start of Authority) Record**: Provides the basic settings for a domain name. This record provides information such as the owner of the domain name, the DNS server, and the validity period of cached information.
- **PTR (Pointer) Record**: This record is used to map an IP address to a domain name. While an A record maps a domain name to an IP address, a PTR record maps an IP address to a domain name. A PTR record is also called reverse DNS and is mainly used by email servers. An email server can perform a reverse DNS query on the IP address of a sent email to verify whether that IP address came from a trusted source.

#### Reference

- [How DNS Works](https://somaz.tistory.com/172)

---

### 8. Service Mesh vs API Gateway

> One-line answer: **A Service Mesh handles service-to-service (East-West) mTLS, retries, and observability via sidecars, while an API Gateway handles authentication, routing, and rate limiting at the external→internal (North-South) entry point.**

#### Service Mesh

A Service Mesh is an infrastructure for managing communication between services in distributed applications.
In a microservices architecture, you build an application composed of several small services, and these small services communicate with each other to make up the application. Since communication between services occurs over the network, an infrastructure is needed to manage it.

A Service Mesh abstracts and manages this inter-service communication. In other words, it helps you easily manage the network infrastructure for communication between services. A Service Mesh provides functions such as distributed tracing, security, logging, and load balancing, and these functions help process communication between services safely and efficiently.

There are several ways to implement a Service Mesh, but the sidecar pattern is generally used. The sidecar pattern deploys a sidecar container on each service instance and manages communication between services through it. In this case, the sidecar container consists of a proxy or agent provided by the Service Mesh solution.

Service meshes such as Istio or Linkerd are frequently used in Kubernetes environments.

##### Key Features of Service Mesh

- **Distributed Tracing**: Tracks and analyzes communication between services, enabling rapid response when problems occur.
- **Security**: Improves security by providing functions such as traffic encryption, authentication, authorization, and access control.
- **Logging**: Records the history of communication between services, helping with troubleshooting.
- **Load Balancing**: Distributes traffic across multiple service instances, enabling stable service delivery.

Major Service Mesh solutions include Istio, Linkerd, and Consul. Using these solutions, you can easily implement and operate a Service Mesh.

#### API Gateway

An API Gateway is a service that exposes multiple services as a single API in a microservices architecture. When a client sends an HTTP request to the API Gateway, the API Gateway calls the various internal services, appropriately transforms the results, and delivers them to the client.

##### Main Features of API Gateway

- **Authentication and Authorization**: Verifies client requests and performs user authentication and authorization checks. This makes it possible to provide a secure API from a security perspective.
- **Load Balancing**: When handling multiple services, it distributes requests and delivers them evenly to each service. This distributes the load on each service and improves availability.
- **Caching**: To provide fast responses to repetitive requests, the API Gateway uses a cache to reduce the load on services.
- **Logging and Monitoring**: The API Gateway can record and monitor client requests and service responses. This enables immediate response when problems occur.
- **API Management**: The API Gateway can manage APIs and their versions. It can deploy new versions of an API or remove old versions.

The API Gateway is an essential service in microservices architecture, providing diverse functions and flexibility to efficiently manage and operate applications.

#### Differences between Service Mesh and API Gateway

Both **API Gateway** and **Service Mesh** are tools for managing communication between services in distributed applications. However, the two differ in purpose and implementation method.

An **API Gateway** is a server that mediates communication between clients and backend services. Clients send requests to backend services through the **API Gateway**, which receives those requests, performs the necessary authentication, authorization, logging, and so on, and then forwards them to the backend services. The **API Gateway** provides a single entry point, simplifying communication between clients and backend services and improving security and monitoring.

On the other hand, a **Service Mesh** manages communication between services within a distributed application. By deploying a sidecar container on each service instance, it mediates communication between services. A **Service Mesh** provides functions such as distributed tracing, security, logging, and load balancing to help process communication between services safely and efficiently.

Therefore, an **API Gateway** is a server that mediates communication between clients and backend services and is used to manage and protect externally accessed services, while a **Service Mesh** manages communication between services within a distributed application and is used to protect and reliably operate distributed applications.

#### Reference

- [Service Mesh vs Api Gateway](https://somaz.tistory.com/177)

---

### 9. What is a Reverse Proxy?

> One-line answer: **A server that sits in front of backends, receiving client requests on their behalf and providing load balancing, SSL termination, caching, and backend hiding (the opposite direction of a Forward Proxy, which represents the client).**

A **Reverse Proxy** is a type of server that sits in front of a web server and forwards client (e.g., web browser) requests to the web server. The main difference between a reverse proxy and a forward proxy lies in the direction of service. A forward proxy acts as a gateway between users and the vast resources of the internet, whereas a reverse proxy acts as a gateway between the internet and a smaller group of servers.

#### Features of a Reverse Proxy

- **Load Balancing**: Distributes client requests across multiple servers to balance the load, improving the speed and stability of resources.
- **Global Server Load Balancing**: This involves routing client requests to the nearest server based on the client's geographic location, improving user response time.
- **SSL Encryption**: Centralizes SSL certificate management in one place instead of managing it on individual servers.
- **Caching Content**: Reduces server load by serving static and dynamic content cached on the web server.
- **Compression**: Compresses files before sending them to the client to reduce response bandwidth.
- **Security and Anonymity**: Provides security by hiding the characteristics and origin of backend servers.

#### Example of a Reverse Proxy Tool: Nginx

In addition to being used as a web server, load balancer, HTTP cache, and mail proxy, Nginx is one of the most popular reverse proxy servers in the world. It is well known for its high performance, stability, rich feature set, simple configuration, and low resource consumption.

```bash
http {
    upstream backend {
        server backend1.example.com weight=5;
        server backend2.example.com;
        server backend3.example.com;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

- `upstream backend` defines a group of server backends with different weights (if not specified, each weight is the same). This allows Nginx to distribute the load by not only forwarding traffic to different servers, but also assigning more traffic to servers with higher weights.
- The `proxy_pass` directive forwards the request to the upstream server group.
- The `proxy_set_header` directive modifies the request headers passed to the backend server. This may include passing the actual client IP address and other details to the backend.

---

### 10. What are STP (Spanning Tree Protocol) and RSTP (Rapid Spanning Tree Protocol)?

> One-line answer: **STP blocks redundant paths to prevent loops in a switched network, and RSTP is the enhanced version that improves convergence speed to the order of seconds.**

STP (Spanning Tree Protocol) and RSTP (Rapid Spanning Tree Protocol) are two network protocols used to prevent loop conditions in a network environment. This is especially important in Ethernet networks that include multiple paths between switches.

#### Spanning Tree Protocol (STP)

Standardized as IEEE 802.1D, STP is designed to maintain a loop-free topology for Ethernet networks. It works by selectively blocking some of the redundant paths that could cause loops. STP allows network designs to provide fault tolerance and automatic backup-path activation in case an active link fails, without the risk of bridge loops or the associated broadcast radiation.

It works as follows.

- **Root Bridge Selection**: All switches participate in a selection process to choose the root bridge, the logical center of the network. The switch with the lowest bridge ID becomes the root.
- **Path Selection**: Each switch determines the shortest path from itself to the root bridge based on path cost.
- **Blocking Redundant Paths**: To prevent loops, STP blocks redundant paths that could form a loop but keeps them as backup links.
- **Port States and Roles**: A port in an STP topology can be in one of several states, such as blocking, listening, learning, forwarding, or disabled. Each non-root-bridge port has one role: root port (the best port for reaching the root bridge), designated port (a port forwarding frames to and from a network segment), or non-designated port (a blocked port).

#### Rapid Spanning Tree Protocol (RSTP)

Defined in IEEE 802.1w, RSTP is an evolution of STP that provides faster convergence when the network changes. It is designed to be backward-compatible with standard STP.

It works as follows.

- **Faster Convergence**: RSTP can achieve faster convergence through rapid state transitions. By introducing new port roles and states, it can actively confirm whether a switch can safely move a port to the forwarding state without waiting for timers to expire.
- **Port Roles**: RSTP defines roles such as root port, designated port, alternate port (backup for the root port), and backup port (backup for the designated port).
- **Port States**: RSTP uses only three port states (discarding, learning, and forwarding) instead of STP's five.
- **Edge Ports**: Ports connected directly to end stations are unlikely to create network loops, so these ports can be configured as edge ports to bypass the traditional listening/learning states and transition directly to the forwarding state.
- **Link Type**: RSTP can also identify link types, and if a link is a point-to-point link, RSTP speeds up convergence on that link.

The benefits are as follows.
It provides much faster recovery in response to network changes or failures, in many cases reducing the time from tens of seconds (with STP) to under one second.
It simplifies network troubleshooting and improves network stability and performance.

#### Summary of STP and RSTP

In summary, STP is effective at preventing network loops, but RSTP improves on STP by providing faster convergence. This can be very important in networks where minimizing downtime is critical.

---

### 11. What is a Hub & Spoke Network Architecture?

> One-line answer: **An architecture with a central hub to which each spoke (site) connects — reducing the number of connections and easing centralized management, but the hub can become a SPOF.**

The Hub & Spoke network architecture is a fundamental design applied in various fields that require centralized management and efficient use of connections. It is suitable for organizations that want strong control over a central point and want to scale their network infrastructure efficiently.

#### Structure

- **Hub**: The central node that serves as the common connection point for all other nodes in the network. The hub is the core of the network through which all data passes, serving as a focal point that manages the flow of data.
- **Spoke**: A node connected to the hub. Each spoke connects only to the hub and not to other spokes. This setup reduces the number of connections between nodes, simplifying the overall network design.

#### Characteristics and Usage

- **Centralized Management**: The Hub & Spoke architecture enables centralized management, making it easier to implement policies and monitor network activity.
- **Efficiency in Resource Use**: By centralizing resources at the hub, the network can manage bandwidth efficiently and prioritize traffic, which is especially useful for WANs (Wide Area Networks).
- **Scalability**: Adding a new spoke is relatively simple, as it only requires extending a line from the hub to the new node without affecting existing spoke connections.

#### Advantages & Disadvantages

- Advantages
  - **Simplified Infrastructure**: Minimizes direct connections between multiple nodes, reducing the complexity of connecting many nodes.
  - **Cost-Effective**: Requires less cabling or routing compared to a fully meshed network, where each node connects directly to every other node.
  - **Easier Maintenance and Troubleshooting**: Centralizing management functions at the hub makes deploying updates and troubleshooting easier.
- Disadvantages
  - **Single Point of Failure**: The hub becomes a critical point of failure. If the hub goes down, all connections across the spokes may be lost.
  - **Potential Bottlenecks**: If not properly provisioned, especially when network traffic is very high, bottlenecks can occur at the hub, affecting performance and speed.
- **Extended Hub & Spoke**: Sometimes a secondary hub is introduced to distribute load and provide redundancy, mitigating some of the risks inherent in a single-hub system.

---

### 12. IPsec vs SSL/TLS

> One-line answer: **IPsec encrypts IP packets at the network (L3) layer for site-to-site VPNs, while SSL/TLS encrypts application traffic above the transport (L4) layer for remote-access VPNs and HTTPS.**

**IPsec (Internet Protocol Security)** and **SSL (Secure Sockets Layer)** are both protocols used to protect network traffic. They provide data integrity, confidentiality, and authenticity over the internet, but they operate at different layers of the network stack.

#### IPsec

IPsec is **a suite of protocols for securing Internet Protocol (IP) communications by authenticating and encrypting each IP packet of a communication session**. IPsec includes protocols for establishing mutual authentication between agents at the beginning of a session and for negotiating the cryptographic keys to be used during the session.

- **Network Layer Security**: IPsec operates at the IP layer, so it can protect all traffic passing through it, making it suitable for VPNs.
- **Encryption and Authentication**: It offers two operating modes: transport mode (encrypts the payload only) and tunnel mode (encrypts the entire IP packet).
- **Versatile in Application**: It can be used to create secure networks (VPNs) over untrusted networks such as the internet.

#### SSL/TLS

SSL (and its successor, TLS — Transport Layer Security) is **a protocol for securing connections between networked computers**. Although originally designed for HTTP traffic, it is used to secure various types of communication over the internet.

- **Session Layer Security**: SSL operates at the session layer but secures specific applications designed to leverage SSL.
- **Encryption, Authentication, and Integrity**: SSL uses encryption algorithms to encrypt data before it is transmitted over the internet and uses certificates for authentication.
- **Widely Used for Secure Web Browsing**: It is commonly used to secure credit card transactions, data transfers, and website logins.

#### Differences between IPsec and SSL

- **Layer of Operation**: **IPsec operates at the network layer**, protecting all traffic passing through it. **SSL operates at the session layer**, protecting specific sessions between users and applications.
- **Management of Certificates**: SSL typically uses a hierarchy of trusted certificate authorities to authenticate endpoint identities. IPsec may also use certificates, but is often managed via pre-shared keys or other forms of network-level authentication.
- **Flexibility and Setup**: SSL is generally considered easier to set up and manage on a per-application basis. IPsec, integrated into the network architecture, requires more setup and offers less granular security applications but broader coverage.
- **Usage Scenarios**: IPsec is preferred for VPNs where the security of all network traffic is required. SSL is preferred for specific applications, such as securing websites over HTTP (HTTPS).

| Feature          | IPsec                         | SSL/TLS                             |
| ---------------- | ----------------------------- | ----------------------------------- |
| Layer            | Network (IP layer)            | Session (Application)               |
| Security         | Encrypts entire packet        | Encrypts session data               |
| Usage            | VPNs, site-to-site            | Web browsers, specific applications |
| Authentication   | Certificates, pre-shared keys | Certificates, often from a CA       |
| Configuration    | Complex, network-level        | Simpler, application-specific       |
| Encryption Modes | Transport and Tunnel          | Secure channel per session          |

#### IPsec VPN vs SSL/TLS VPN

| Characteristic           | IPsec VPN                                                                                                     | SSL/TLS VPN                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Definition**           | A protocol suite that secures Internet Protocol communications by encrypting and authenticating all IP packets (supports TCP/UDP) | A protocol that encrypts and protects connections, encrypting only the data portion (TLS over TCP by default, DTLS over UDP for performance) |
| **Encryption**           | Operates at the network layer and encrypts all traffic at the IP level, ideal for full network encryption    | Operates at the session layer and encrypts at the application level, securing specific applications or services |
| **Protocol**             | IP                                                                                                            | Mainly TCP (UDP with DTLS) |
| **Layer**                | Operates at the network layer of the OSI model (Layer 3)                                                      | Operates above the transport layer (L4), commonly classified as the session layer (Layer 5)                                             |
| **Ease of Use**          | More complex to set up and manage. Operates at the network level and requires more comprehensive configuration | Easy to use and implement through a browser for standard secure web browsing                         |
| **Authentication**       | Can use certificates, pre-shared keys, or other authentication methods that may require more detailed configuration | Mainly uses certificates and keys managed by trusted certificate authorities                         |
| **Deployment**           | Best suited for full network access, site-to-site VPN, or entire subnets that require secure access           | Ideal for remote access to individual applications or services over the internet                     |
| **Flexibility**          | Less flexible for client configuration but provides strong security features                                  | More flexible for web-based access; with web SSL VPN, it can be used without installing client software |
| **Common Use Cases**     | Secure site-to-site connections when transmitting all data over the network, mainly used in enterprise environments | Used for secure connections to web applications, SaaS products, and other web-based resources        |
| **Security**             | Provides strong security at the cost of complexity, covering all data transmitted over the network            | Provides moderate security and is easy to set up and manage over an internet connection, especially for temporary access |
| **Characteristics**      | Requires two server devices, requires software installation, compatible with various applications, and usable as if directly connected to a private network | Requires one server device, usable with just a web browser, connected through an SSL portal          |

---

## Q24: Packet-Level Network Communication Comparison (Kubernetes vs Regular Instance)

**Question**: Explain, at the packet level, the process by which an HTTP request is delivered to a web application. Compare a Kubernetes environment with a regular EC2 instance environment, explaining the header changes and network components at each step.

**Answer**:

<br/>

### 1. Regular EC2 Instance Environment (Traditional Architecture)

#### Architecture Configuration
```
[Client] 
    ↓
[Internet Gateway]
    ↓
[ALB (Application Load Balancer)]
    ↓
[EC2 Instance (Web Server)]
```

#### Packet Transmission Process (Step-by-Step Header Changes)

**Step 1: Client → ALB**

```
클라이언트 측 패킷 구조:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header                                      │
│  - Src MAC: 클라이언트 MAC (aa:bb:cc:dd:ee:ff)      │
│  - Dst MAC: 게이트웨이 MAC (11:22:33:44:55:66)      │
├─────────────────────────────────────────────────────┤
│ IP Header                                            │
│  - Src IP: 클라이언트 IP (203.0.113.100)            │
│  - Dst IP: ALB Public IP (54.230.10.20)             │
│  - Protocol: TCP (6)                                 │
│  - TTL: 64                                           │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 50001 (ephemeral)                      │
│  - Dst Port: 443 (HTTPS)                            │
│  - Seq: 1000, Ack: 0                                │
│  - Flags: SYN                                        │
│  - Window: 65535                                     │
├─────────────────────────────────────────────────────┤
│ TLS Client Hello (Application Layer)                │
│  - SNI: example.com                                  │
│  - Cipher Suites                                     │
└─────────────────────────────────────────────────────┘

경로: 클라이언트 → ISP → AWS Edge Location → IGW → ALB
```

**Step 2: ALB → EC2 Instance**

```
ALB에서 EC2로 전송되는 패킷:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header (VPC 내부)                           │
│  - Src MAC: ALB ENI MAC (aa:aa:aa:aa:aa:aa)         │
│  - Dst MAC: EC2 ENI MAC (bb:bb:bb:bb:bb:bb)         │
├─────────────────────────────────────────────────────┤
│ IP Header                                            │
│  - Src IP: ALB Private IP (10.0.1.100)              │
│  - Dst IP: EC2 Private IP (10.0.2.50)               │
│  - Protocol: TCP (6)                                 │
│  - TTL: 63 (감소)                                    │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 45678 (ALB ephemeral)                  │
│  - Dst Port: 8080 (애플리케이션)                     │
│  - Seq: 2000, Ack: 1500                             │
│  - Flags: PSH, ACK                                   │
├─────────────────────────────────────────────────────┤
│ HTTP Request (평문 또는 ALB에서 TLS 종료)            │
│  GET /api/users HTTP/1.1                            │
│  Host: example.com                                   │
│  X-Forwarded-For: 203.0.113.100                     │
│  X-Forwarded-Proto: https                            │
└─────────────────────────────────────────────────────┘

주요 변경사항:
✓ TLS 종료: ALB에서 HTTPS → HTTP 변환 (선택사항)
✓ Source IP: 클라이언트 IP → ALB IP
✓ 헤더 추가: X-Forwarded-For로 원본 클라이언트 IP 전달
✓ 커넥션 풀: ALB와 EC2 간 Keep-Alive 연결 재사용
```

**Step 3: EC2 Response → Client**

```
EC2 → ALB:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: 10.0.2.50 (EC2)                          │
│  - Dst IP: 10.0.1.100 (ALB)                         │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 8080                                    │
│  - Dst Port: 45678                                   │
├─────────────────────────────────────────────────────┤
│ HTTP Response                                        │
│  HTTP/1.1 200 OK                                     │
│  Content-Type: application/json                      │
│  {"users": [...]}                                    │
└─────────────────────────────────────────────────────┘

ALB → 클라이언트:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: 54.230.10.20 (ALB Public)                │
│  - Dst IP: 203.0.113.100 (클라이언트)               │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 443                                     │
│  - Dst Port: 50001                                   │
├─────────────────────────────────────────────────────┤
│ TLS Encrypted HTTP Response                         │
│  (ALB에서 다시 TLS 암호화)                           │
└─────────────────────────────────────────────────────┘
```

---

### 2. Kubernetes Environment (Container Orchestration)

#### Architecture Configuration
```
[Client]
    ↓
[Internet Gateway]
    ↓
[NLB/ALB (Ingress)]
    ↓
[Kubernetes Service (ClusterIP)]
    ↓
[kube-proxy (iptables/IPVS)]
    ↓
[CNI (Calico/Cilium/AWS VPC CNI)]
    ↓
[Pod Network Namespace]
    ↓
[Container (Application)]
```

#### Packet Transmission Process (Kubernetes-Specific)

**Step 1: Client → NLB/ALB (Ingress)**

```
일반 인스턴스와 동일:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header                                      │
│ IP Header                                            │
│  - Src IP: 203.0.113.100                            │
│  - Dst IP: NLB Public IP (52.200.10.30)             │
│ TCP Header                                           │
│  - Dst Port: 443                                     │
│ TLS/HTTP Request                                     │
└─────────────────────────────────────────────────────┘
```

**Step 2: NLB → Kubernetes NodePort**

```
NLB가 워커 노드의 NodePort로 전송:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: NLB Private IP (10.0.1.50)               │
│  - Dst IP: Worker Node IP (10.0.3.100)              │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 54321                                   │
│  - Dst Port: 30080 (NodePort)                       │
├─────────────────────────────────────────────────────┤
│ HTTP Request (Ingress Controller가 TLS 종료)        │
└─────────────────────────────────────────────────────┘

NodePort 매핑:
- Service Type: NodePort
- 모든 워커 노드의 30080 포트가 열림
- kube-proxy가 iptables 규칙 생성
```

**Step 3: kube-proxy iptables NAT Processing**

```bash
# kube-proxy가 생성한 iptables 규칙 예시
iptables -t nat -A KUBE-SERVICES -p tcp --dport 30080 \
  -j KUBE-SVC-ABCD1234

iptables -t nat -A KUBE-SVC-ABCD1234 -m statistic \
  --mode random --probability 0.33 -j KUBE-SEP-POD1

iptables -t nat -A KUBE-SEP-POD1 -p tcp \
  -j DNAT --to-destination 10.0.3.50:8080
```

**Packet Transformation Process:**
```
NodePort 진입 후 DNAT 적용:
┌─────────────────────────────────────────────────────┐
│ IP Header (DNAT 후)                                  │
│  - Src IP: 10.0.1.50 (NLB) [SNAT 가능]              │
│  - Dst IP: 10.0.3.50 (Pod IP) ← 변경됨!           │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 54321                                   │
│  - Dst Port: 8080 ← 변경됨! (NodePort → Container)  │
├─────────────────────────────────────────────────────┤
│ HTTP Request                                         │
└─────────────────────────────────────────────────────┘

주요 변경:
✓ Destination IP: 노드 IP → Pod IP (VPC 서브넷 대역)
✓ Destination Port: 30080 → 8080
✓ kube-proxy가 로드밸런싱 (Pod 3개 중 랜덤 선택)
```

**Step 4: CNI Network Routing (AWS VPC CNI Example)**

```
AWS VPC CNI 동작:
┌─────────────────────────────────────────────────────┐
│ 워커 노드 라우팅 테이블                              │
│  10.0.3.50/32 → eni1a2b3c4d5e6 (Pod별 /32 라우트)    │
│  다른 노드의 Pod → VPC 라우팅 (오버레이 없음)       │
└─────────────────────────────────────────────────────┘

# 노드에서 라우팅 확인
ip route show
# 10.0.3.50 dev eni1a2b3c4d5e6 scope link

패킷이 veth pair를 통해 Pod Network Namespace로 전달:
┌──────────────────────────────────────┐
│ Host Network Namespace               │
│   eth0 (10.0.3.100)                  │
│   eni1a2b3c4d5e6 ← 호스트 측 인터페이스│
└──────────┬───────────────────────────┘
           │ veth pair
┌──────────▼───────────────────────────┐
│ Pod Network Namespace                │
│   eth0@if5 (10.0.3.50) ← Pod 측    │
│   Container Process (PID 1)          │
└──────────────────────────────────────┘
```

**Step 5: Reception Inside the Pod**

```
Pod 내 컨테이너가 수신하는 패킷:
┌─────────────────────────────────────────────────────┐
│ Ethernet Header (veth)                               │
│  - Src MAC: veth host side                          │
│  - Dst MAC: veth pod side                           │
├─────────────────────────────────────────────────────┤
│ IP Header                                            │
│  - Src IP: 10.0.1.50 (또는 SNAT된 IP)               │
│  - Dst IP: 10.0.3.50 (Pod IP)                     │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 54321                                   │
│  - Dst Port: 8080                                    │
├─────────────────────────────────────────────────────┤
│ HTTP Request                                         │
│  GET /api/users HTTP/1.1                            │
│  Host: example.com                                   │
│  X-Forwarded-For: 203.0.113.100                     │
│  X-Real-IP: 203.0.113.100                           │
└─────────────────────────────────────────────────────┘

컨테이너 수신 과정:
1. 커널이 netfilter 체인 통과 (PREROUTING → INPUT)
2. Socket Buffer에 패킷 저장
3. 애플리케이션이 read() 시스템 콜로 수신
```

**Step 6: Response Path (Reverse Direction)**

```
Pod → kube-proxy → Node → NLB → 클라이언트

Pod 송신:
┌─────────────────────────────────────────────────────┐
│ IP Header                                            │
│  - Src IP: 10.0.3.50 (Pod)                        │
│  - Dst IP: 10.0.1.50 (NLB)                          │
├─────────────────────────────────────────────────────┤
│ HTTP Response 200 OK                                │
└─────────────────────────────────────────────────────┘

kube-proxy SNAT 역변환:
┌─────────────────────────────────────────────────────┐
│ IP Header (SNAT 후)                                 │
│  - Src IP: 10.0.3.100 (Node IP) ← 변경됨!           │
│  - Dst IP: 10.0.1.50 (NLB)                          │
├─────────────────────────────────────────────────────┤
│ TCP Header                                           │
│  - Src Port: 30080 ← 복원됨!                        │
└─────────────────────────────────────────────────────┘

NLB → 클라이언트:
- NLB가 Source IP를 자신의 Public IP로 변경
- 클라이언트에게 응답 전달
```

---

### 3. Key Differences Comparison Table

| Item | Regular EC2 Instance | Kubernetes |
|------|------------------|------------|
| **Number of network layers** | 3 layers (Client→LB→Instance) | 5 layers (Client→LB→Node→kube-proxy→Pod) |
| **IP address translation** | ALB Private IP ↔ EC2 Private IP | Node IP → Pod IP (VPC subnet range) |
| **Port mapping** | ALB:443 → EC2:8080 | NodePort:30080 → Container:8080 |
| **Load balancing** | ALB (L7) | kube-proxy (iptables/IPVS L4) |
| **Network namespace** | Single (host) | Separated (isolated per Pod) |
| **MAC address** | Physical ENI MAC | veth pair virtual MAC |
| **Packet capture location** | `tcpdump -i eth0` | `tcpdump -i eth0` (host)<br>`nsenter` + `tcpdump` (Pod) |
| **Source IP preservation** | X-Forwarded-For header | X-Forwarded-For + Service externalTrafficPolicy |

---

### 4. Kubernetes Network Debugging Practice

#### Capturing Packets Inside a Pod

```bash
# 1. Pod 찾기
kubectl get pods -o wide
# NAME                     READY   STATUS    IP            NODE
# webapp-7d8f9c-abcd       1/1     Running   10.0.3.50   node-1

# 2. Pod의 Network Namespace 확인
kubectl exec webapp-7d8f9c-abcd -- readlink /proc/1/ns/net
# net:[4026532456]

# 3. 워커 노드에 SSH 접속 후 Pod Network Namespace에서 tcpdump
NODE_IP=$(kubectl get pod webapp-7d8f9c-abcd -o jsonpath='{.status.hostIP}')
ssh ec2-user@$NODE_IP

# Pod의 PID 찾기
sudo crictl inspect --output go-template --template '{{.info.pid}}' $(sudo crictl ps --name webapp -q)
# 12345

# nsenter로 Pod Network Namespace 진입
sudo nsenter -t 12345 -n tcpdump -i eth0 -nn port 8080

# 출력 예시:
# 10.0.1.50.54321 > 10.0.3.50.8080: Flags [P.], seq 1:100, ack 1, win 502
# GET /api/users HTTP/1.1
```

#### Tracing kube-proxy iptables Rules

```bash
# Service → Endpoint 매핑 확인
kubectl get svc webapp-service -o yaml
# clusterIP: 10.96.10.20
# ports:
# - port: 80
#   targetPort: 8080
#   nodePort: 30080

# iptables NAT 체인 확인
sudo iptables -t nat -L KUBE-SERVICES -n | grep 10.96.10.20
# KUBE-SVC-ABC123 tcp -- 0.0.0.0/0 10.96.10.20 tcp dpt:80

sudo iptables -t nat -L KUBE-SVC-ABC123 -n
# KUBE-SEP-POD1 all -- 0.0.0.0/0 0.0.0.0/0 statistic mode random probability 0.33
# KUBE-SEP-POD2 all -- 0.0.0.0/0 0.0.0.0/0 statistic mode random probability 0.50
# KUBE-SEP-POD3 all -- 0.0.0.0/0 0.0.0.0/0

sudo iptables -t nat -L KUBE-SEP-POD1 -n
# DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp to:10.0.3.50:8080
```

#### Packet Path per CNI Plugin

```bash
# AWS VPC CNI: Secondary IP 방식
ip addr show eth0
# eth0: <BROADCAST,MULTICAST,UP>
#     inet 10.0.3.100/24 (Primary)
# The Pod IP (secondary IP) moves into the Pod namespace, so it does not appear on host eth0

ip route show
# 10.0.3.50 dev eni1a2b3c4d5e6 scope link

# Calico: IP-in-IP 터널링
ip route show
# 10.244.2.0/24 via 10.0.3.101 dev tunl0 proto bird onlink

# Cilium: eBPF 기반 (iptables 우회)
cilium bpf lb list
# 10.96.10.20:80 => 
#   10.0.3.50:8080 (1/3)
#   10.0.4.30:8080 (1/3)
#   10.0.5.10:8080 (1/3)
```

---

### 5. Performance and Security Considerations

#### Advantages of a Regular Instance
- Fewer network hops (lower latency)
- No NAT/DNAT overhead
- Simpler debugging (single network namespace)

#### Advantages of Kubernetes
- Network isolation between Pods (security)
- Service Discovery (DNS automation)
- Dynamic load balancing (Pod Autoscaling)
- Microsegmentation via Network Policy

#### Performance Optimization
```yaml
# externalTrafficPolicy: Local (Source IP 보존 + 노드 간 홉 제거)
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: LoadBalancer
  externalTrafficPolicy: Local  # ← 패킷이 로컬 노드 Pod로만 전달
  ports:
  - port: 80
    targetPort: 8080
```

**Packet Path Difference:**
```
Cluster (기본값):
클라이언트 → NLB → Node1 → kube-proxy → Node2 Pod (노드 간 이동 가능)

Local:
클라이언트 → NLB → Node1 → kube-proxy → Node1 Pod (동일 노드만)
                   → Node2 → kube-proxy → Node2 Pod
```

**Debugging Scenario:**
```bash
# 문제: Pod로 트래픽이 안 들어옴

# 1. Service Endpoint 확인
kubectl get endpoints webapp-service
# NAME              ENDPOINTS
# webapp-service    10.0.3.50:8080,10.0.4.30:8080

# 2. kube-proxy 로그 확인
kubectl logs -n kube-system kube-proxy-xxxx
# I0106 sync iptables rules for service webapp-service

# 3. Pod에서 tcpdump (헬퍼 컨테이너 사용)
kubectl debug webapp-7d8f9c-abcd -it --image=nicolaka/netshoot
# 디버그 Pod에서:
tcpdump -i eth0 -nn port 8080

# 4. 노드에서 iptables NAT 추적
sudo iptables -t nat -nvL | grep 10.0.3.50
# 패킷 카운터 확인 (pkts bytes)

# 5. conntrack 테이블 확인
sudo conntrack -L | grep 10.0.3.50
# tcp 6 117 ESTABLISHED src=10.0.1.50 dst=10.0.3.50
```

---

## References

- [← Back to EN_Network](EN_Network)
