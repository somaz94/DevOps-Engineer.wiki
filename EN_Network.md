# Network Deep Dive: Interview Q&A

A summary of networking concepts for DevOps engineers. Click each link for full details.

<br/>

## Glossary

### Protocols & Communication

- **HTTP**: Protocol for transferring data between browser and server without encryption
- **HTTPS**: Encrypted HTTP using SSL/TLS
- **TLS (Transport Layer Security)**: Successor to SSL — stronger encryption
- **HTTP Methods**: GET(read), POST(create), PUT(full update), PATCH(partial update), DELETE(remove)
- **Idempotency**: Same request sent multiple times yields the same result (GET, PUT, DELETE)
- **HTTP Status Codes**: 2xx(success), 3xx(redirect), 4xx(client error), 5xx(server error)
- **IPsec VPN**: Encrypts entire IP packets at OSI Layer 3
- **SSL/TLS VPN**: Encrypts application data at OSI Layer 5-6 (web-based)
- **Head-of-Line Blocking**: When the request at the front of the line stalls, every request queued behind it waits too

### OSI 7 Layers & TCP/IP 4 Layers

- **Physical (Layer 1)**: Electrical signal transmission (Ethernet, Wi-Fi)
- **Data Link (Layer 2)**: Reliable data transfer, MAC addresses (Ethernet, PPP)
- **Network (Layer 3)**: Routing and packet forwarding (IP, ICMP, ARP, BGP)
- **Transport (Layer 4)**: Data delivery guarantee and error recovery (TCP, UDP)
- **Session (Layer 5)**: Connection management (NetBIOS, RPC)
- **Presentation (Layer 6)**: Data format conversion and encryption (SSL, JPEG)
- **Application (Layer 7)**: Application services (HTTP, FTP, DNS, SMTP)

### Routing & Network Architecture

- **BGP (Border Gateway Protocol)**: Standard internet backbone routing protocol (EGP between ASes)
- **OSPF**: Link State algorithm-based intra-AS routing (IGP)
- **AS (Autonomous System)**: A group of routers under one administrative policy
- **AS-PATH**: BGP path attribute showing the sequence of ASes
- **Hub & Spoke**: Network topology with a central hub and multiple spokes
- **Transit Gateway**: AWS service that connects multiple VPCs and VPNs through a central hub
- **NAT/PAT**: IP/port address translation for private network internet access

### DNS (Domain Name System)

- **Recursive DNS**: Queries Root → TLD → Authoritative on behalf of the client
- **Authoritative DNS**: Server that holds the actual IP for a domain
- **TTL**: Cache validity duration for DNS records
- **DNS Records**: A(IPv4), AAAA(IPv6), CNAME(alias), MX(mail), TXT(verification)
- **DNSSEC**: Verifies DNS response integrity using digital signatures
- **DNS Cache Poisoning**: Attack that hijacks traffic by injecting forged DNS responses

### Proxy & Load Balancing

- **Reverse Proxy**: Receives requests on behalf of backend servers (NGINX, HAProxy)
- **Forward Proxy**: Sends requests on behalf of clients
- **Load Balancing Algorithms**: Round Robin, Least Connections, IP Hash, Weighted
- **SSL Termination**: Centralized SSL encryption/decryption at the reverse proxy
- **Circuit Breaker**: Isolates failing services to prevent cascade failures

### Service Mesh & API Gateway

- **Service Mesh**: Infrastructure layer managing microservice-to-microservice communication (Istio, Linkerd)
- **Sidecar Pattern**: Proxy container deployed alongside each service (Envoy)
- **mTLS**: Mutual TLS authentication between services
- **API Gateway**: Single entry point for all client requests (Rate Limiting, Auth, Routing)

### Packet Analysis & Security

- **MTU (Maximum Transmission Unit)**: Maximum packet size per transmission (default 1500 bytes)
- **MSS (Maximum Segment Size)**: Max TCP data size = MTU - IP Header - TCP Header
- **PMTUD (Path MTU Discovery)**: Automatically discovers the minimum MTU along a path
- **BPF (Berkeley Packet Filter)**: Packet filtering expressions used by tcpdump and Wireshark
- **TCP Congestion Control**: Slow Start → Congestion Avoidance → Fast Recovery
- **ARP Spoofing**: Attack that modifies MAC-IP mapping using forged ARP replies
- **STP (Spanning Tree Protocol)**: Loop prevention protocol (IEEE 802.1D)

<br/>

## Q&A List

### Q1-Q5: HTTP & HTTPS

Covers how HTTP and HTTPS differ in operation and the TLS Handshake process, idempotency and safety of HTTP methods, how HTTP/1.1, HTTP/2, and HTTP/3 improve performance, TLS Handshake optimization strategies, and practical use of HTTP status codes along with caching strategies.

→ [Details](EN_Net_HTTP)

---

### Q6-Q12: OSI 7 Layers & Routing

Compares the OSI/TCP-IP encapsulation process, TCP 3-Way/4-Way Handshake, the BGP path selection algorithm and AS-PATH, OSPF Areas and LSA types, NAT/PAT operation and NAT Traversal, ARP Spoofing defense, and Hub & Spoke vs Transit Gateway architectures.

→ [Details](EN_Net_OSI_Routing)

---

### Q13-Q18: DNS & Security

Covers the DNS Recursive vs Iterative Query process, DNS cache poisoning and how DNSSEC works, DNS load balancing and GeoDNS, Reverse Proxy performance optimization and caching strategies, Service Mesh Traffic Management and Circuit Breakers, and practical selection criteria for IPsec VPN vs SSL/TLS VPN.

→ [Details](EN_Net_DNS_Security)

---

### Q19-Q23: Packet Analysis & Troubleshooting

Summarizes Ethernet Frame, IP Packet, and TCP Segment header structures with real packet analysis, MTU/MSS mismatch and how PMTUD works, hands-on tcpdump and Wireshark troubleshooting scenarios, TCP Congestion Control algorithms and Window Scaling, and writing BPF filters with performance optimization.

→ [Details](EN_Net_Packet_Analysis)

---

### Q24-Q25: Services & Proxies

Compares the selection criteria for Service Mesh (Istio, Linkerd) and API Gateway, and explains Reverse Proxy architecture, load balancing algorithms, and SSL Termination patterns.

→ [Details](EN_Net_Services)

---

### Basics & Reference

Covers HTTP vs HTTPS, OSI/TCP-IP layers, AS/BGP, HTTP methods and status codes, DNS, Service Mesh vs API Gateway, Reverse Proxy, STP/RSTP, Hub & Spoke, IPsec vs SSL/TLS, and a packet-level Kubernetes-vs-EC2 comparison, from the ground up.

→ [Details](EN_Net_Basics)

<br/>

## Reference

- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [RFC 2616 - HTTP/1.1](https://www.rfc-editor.org/rfc/rfc2616)
- [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [Wireshark Official Docs](https://www.wireshark.org/docs/)
