# Network DNS & Security (Q13-Q18)

<br/>

### Q13. How Does DNS Resolution Work, and How Do Recursive and Iterative Queries Differ?

**Full DNS resolution flow:**
```
1. Client: "What is the IP address of www.example.com?"
   ↓
2. Check the local DNS cache (/etc/hosts, browser cache)
   ↓ (cache miss)
3. Recursive DNS server (ISP DNS, 8.8.8.8)
   ↓
4. Root DNS server → "The .com TLD DNS server is at 192.5.6.30"
   ↓
5. TLD DNS server → "The authoritative DNS for example.com is ns1.example.com"
   ↓
6. Authoritative DNS → "www.example.com is 93.184.216.34"
   ↓
7. Cache the response (valid for the TTL)
   ↓
8. Client: TCP connection (93.184.216.34:80)
```

**Recursive Query:**
```
Client → Recursive DNS: "Tell me the address of www.example.com"
Recursive DNS: "Got it, I'll look everything up and give you the final answer"

Recursive DNS → Root
Recursive DNS → TLD
Recursive DNS → Authoritative
Recursive DNS → Client: "It's 93.184.216.34!"
```
- The client sends only one request
- The recursive DNS server does all the work
- ISP DNS and public DNS (8.8.8.8, 1.1.1.1) work this way

**Iterative Query:**
```
Client → Root DNS: "What is the address of www.example.com?"
Root DNS → Client: "Don't know, ask the .com TLD at 192.5.6.30"

Client → TLD DNS: "What is the address of www.example.com?"
TLD DNS → Client: "Don't know, ask ns1.example.com (203.0.113.1)"

Client → Authoritative DNS: "What is the address of www.example.com?"
Authoritative DNS → Client: "It's 93.184.216.34!"
```
- The client sends several requests
- Each DNS server only returns a referral
- Used by the recursive DNS server when it queries Root/TLD

**In practice:**
```
End User → Recursive DNS: Recursive Query
Recursive DNS → Root/TLD/Authoritative: Iterative Query
```

<br/>

### Q14. How Does DNS Cache Poisoning Work, and How Does DNSSEC Prevent It?

**DNS Cache Poisoning (Kaminsky Attack):**
```
Normal flow:
Client → Recursive DNS: "What is bank.com?"
Recursive DNS → Authoritative DNS
Authoritative DNS → Recursive DNS: "1.2.3.4"

Attack flow:
Attacker: floods the recursive DNS with queries (xyz123.bank.com)
Attacker: sends forged responses (bank.com → Attacker IP)
Recursive DNS: the forged response arrives first → cache poisoned
→ Every user is sent to the attacker's site (phishing)
```

**Attack conditions:**
- The DNS Query ID must match (16-bit, 65,536 possibilities)
- The source port must match (defended by randomization)
- While the TTL is still valid, that name is not re-queried (Kaminsky bypasses this with random subdomains)

**Defenses:**

**1. Source Port Randomization:**
```
Before: fixed port 53
After: random port (10000~65535)
→ Much harder to predict (16-bit * 16-bit = 2^32)
```

**2. DNSSEC (DNS Security Extensions):**

**How DNSSEC works:**
```
Zone Signing:
example.com Zone
  ├─ RRSIG (Resource Record Signature)
  ├─ DNSKEY (Public Key)
  └─ DS (Delegation Signer) → registered with the parent TLD

Validation:
1. Client: "Request the www.example.com A record + RRSIG"
2. Authoritative DNS: returns the A record + RRSIG
3. Client: verifies the RRSIG with the DNSKEY
4. Confirms the DNSKEY is trustworthy via the DS record
5. Chain of trust: Root → TLD → example.com
```

**DNSSEC record types:**
- **RRSIG**: Digital signature (signed with the zone's private key)
- **DNSKEY**: Public key
- **DS (Delegation Signer)**: Hash of the child zone's DNSKEY (stored in the parent zone)
- **NSEC/NSEC3**: Proof that a domain does not exist (NXDOMAIN validation)

**DNSSEC limitations:**
- No encryption; it only guarantees integrity and origin authentication (use DoH/DoT for encryption)
- Complex to deploy
- Zone walking is possible (mitigated by NSEC3)

**3. DNS over HTTPS (DoH) / DNS over TLS (DoT):**
```
DoH: encrypts DNS queries over HTTPS (port 443)
DoT: encrypts DNS queries over TLS (port 853)
→ Prevents DNS sniffing by the ISP
```

<br/>

### Q15. What Are the DNS Load Balancing Techniques, and How Does GeoDNS Work?

**DNS Round Robin:**
```
DNS Query: www.example.com

Response:
www.example.com  300  IN  A  1.2.3.4
www.example.com  300  IN  A  1.2.3.5
www.example.com  300  IN  A  1.2.3.6

→ The client picks the first IP (the order rotates)
```

**Pros:**
- Simple to implement
- No extra cost

**Cons:**
- No health checks (failed servers are still returned)
- Client-side caching skews the distribution
- Traffic cannot be shifted until the TTL expires

**Weighted Round Robin (AWS Route 53):**
```
www.example.com  A  1.2.3.4  Weight=70
www.example.com  A  1.2.3.5  Weight=30

→ Traffic split 70:30
→ Enables Blue-Green and Canary deployments
```

**GeoDNS (Geo-Location Routing):**
```
Query from Korea:
www.example.com → Seoul Region (ap-northeast-2)

Query from USA:
www.example.com → Virginia Region (us-east-1)

Query from Europe:
www.example.com → Ireland Region (eu-west-1)
```

**How it works:**
```
1. The DNS server looks up the client IP in a GeoIP database
2. Extracts the country/continent
3. Returns the IP of the nearest region
4. Lower latency + regulatory compliance (GDPR)
```

**Latency-Based Routing (AWS Route 53):**
```
Measures actual network latency
→ Returns the endpoint with the lowest latency

us-east-1: 150ms
ap-northeast-2: 50ms
→ Returns the Seoul IP (more accurate than GeoDNS)
```

**Failover Routing:**
```
Primary: Health Check OK → return Primary IP
Primary: Health Check Failed → return Secondary IP

Health Check:
- HTTP/HTTPS endpoint status check (200 OK)
- TCP connection check
- String matching (response body validation)
- CloudWatch Alarm integration
```

**Multi-Value Answer:**
```
Returns up to 8 IPs that passed the health check
www.example.com  A  1.2.3.4 (Healthy)
www.example.com  A  1.2.3.5 (Healthy)
www.example.com  A  1.2.3.6 (Unhealthy) → excluded

→ On retry, the client picks another IP
```

**Real-world configuration example (Route 53):**
```
1. GeoDNS: separate regions per continent
2. Latency-Based: pick the region with the lowest latency for each user
3. Weighted: Blue-Green deployment (90:10 → 50:50 → 0:100)
4. Failover: automatic switchover to the DR (Disaster Recovery) site
```

<br/>

### Q16. How Do You Optimize Reverse Proxy Performance, and What Caching Strategies Apply?

**Nginx reverse proxy optimization:**

**1. Connection Pooling (Upstream Keepalive):**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    
    keepalive 32;  # keep up to 32 idle connections per worker
    keepalive_requests 100;  # serve 100 requests per connection
    keepalive_timeout 60s;  # close after 60s idle
}

server {
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;  # HTTP/1.1 required
        proxy_set_header Connection "";  # clear the Connection header
    }
}
```
→ Removes TCP handshake overhead (skips the 3-way handshake)

**2. HTTP/2 to HTTP/1.1 Conversion:**
```nginx
server {
    listen 443 ssl http2;  # clients use HTTP/2
    
    location / {
        proxy_pass http://backend;  # backend uses HTTP/1.1
        proxy_http_version 1.1;
    }
}
```
→ Clients get multiplexing benefits while the backend stays compatible

**3. Gzip Compression:**
```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;  # compress only responses of 1KB or more
gzip_comp_level 6;  # compression level (1~9, higher uses more CPU)
gzip_types text/plain text/css application/json application/javascript;
gzip_proxied any;  # compress proxied responses too
```
→ 70~80% bandwidth savings (text-based content)

**4. Caching strategies:**

**Static Content Caching:**
```nginx
proxy_cache_path /var/cache/nginx 
    levels=1:2 
    keys_zone=static_cache:10m 
    max_size=1g 
    inactive=60m;

server {
    location ~* \.(jpg|jpeg|png|gif|css|js)$ {
        proxy_cache static_cache;
        proxy_cache_valid 200 1h;
        proxy_cache_valid 404 1m;
        proxy_cache_key $scheme$proxy_host$request_uri;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

**Cache Bypass:**
```nginx
location / {
    proxy_cache static_cache;
    proxy_cache_bypass $http_pragma $http_authorization;
    proxy_no_cache $cookie_nocache;
    
    # admins bypass the cache
    if ($http_user_agent ~* "AdminBot") {
        set $bypass 1;
    }
    proxy_cache_bypass $bypass;
}
```

**Microcaching (Dynamic Content):**
```nginx
location / {
    proxy_cache dynamic_cache;
    proxy_cache_valid 200 1s;  # cache for only 1 second
    proxy_cache_lock on;  # on concurrent requests, forward only one upstream
    proxy_cache_lock_timeout 5s;
    proxy_cache_use_stale updating;  # serve stale cache while refreshing
}
```
→ Prevents the thundering herd problem (a burst of concurrent requests)

**5. Advanced load balancing:**

**Least Connections:**
```nginx
upstream backend {
    least_conn;  # pick the server with the fewest connections
    server backend1.example.com;
    server backend2.example.com;
}
```

**IP Hash (Session Affinity):**
```nginx
upstream backend {
    ip_hash;  # hash on the client IP
    server backend1.example.com;
    server backend2.example.com;
}
```

**Health Check (Nginx Plus):**
```nginx
upstream backend {
    server backend1.example.com;
    server backend2.example.com;
    
    health_check interval=5s fails=3 passes=2;
    # check every 5s, remove after 3 failures, restore after 2 successes
}
```

**6. Rate Limiting:**
```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

location /api/ {
    limit_req zone=api_limit burst=20 nodelay;
    # 10 requests per second, burst of up to 20 allowed
    
    error_page 429 /rate_limit.html;
}
```

**7. SSL Termination:**
```nginx
server {
    listen 443 ssl http2;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_stapling on;
    ssl_stapling_verify on;
    
    location / {
        proxy_pass http://backend;  # backend uses HTTP
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
→ SSL offloading reduces backend CPU load

<br/>

### Q17. How Does Service Mesh Traffic Management Work, and What Is the Circuit Breaker Pattern?

**Istio Traffic Management:**

**1. Virtual Service (routing rules):**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: reviews
        subset: v2  # user jason goes to v2
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90  # 90% → v1
    - destination:
        host: reviews
        subset: v2
      weight: 10  # 10% → v2 (Canary)
```

**2. Destination Rule (subset definitions):**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 2
    loadBalancer:
      consistentHash:
        httpCookie:
          name: user
          ttl: 0s  # Session Affinity
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

**3. Circuit Breaker pattern:**

**How it works:**
```
Closed (healthy) → Open (failure detected) → Half-Open (recovery attempt) → Closed

Closed:
  Requests handled normally
  Error rate monitored

Open:
  Immediate failure response (Fail Fast)
  Upstream calls blocked
  Waits until the retry timer expires

Half-Open:
  Only some requests allowed
  On success, switches to Closed
  On failure, goes back to Open
```

**Istio Circuit Breaker configuration:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews-cb
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 1
        http2MaxRequests: 100
        maxRequestsPerConnection: 1
    outlierDetection:  # Circuit Breaker
      consecutive5xxErrors: 5  # after 5 consecutive 5xx failures
      interval: 30s  # check every 30 seconds
      baseEjectionTime: 30s  # eject for 30 seconds
      maxEjectionPercent: 50  # eject at most 50% of Pods
      minHealthPercent: 25  # keep at least 25% of Pods
```

**4. Retry & Timeout:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - route:
    - destination:
        host: ratings
    timeout: 5s  # overall timeout
    retries:
      attempts: 3  # up to 3 retries
      perTryTimeout: 2s  # 2 seconds per attempt
      retryOn: 5xx,reset,connect-failure,refused-stream
```

**5. Fault Injection (chaos engineering):**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - fault:
      delay:
        percentage:
          value: 10  # for 10% of requests
        fixedDelay: 5s  # inject a 5-second delay
      abort:
        percentage:
          value: 10  # for 10% of requests
        httpStatus: 500  # inject a 500 error
    route:
    - destination:
        host: ratings
```

**6. mTLS (mutual TLS authentication):**
```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: STRICT  # enforce mTLS for all traffic
```

**Performance monitoring:**
```
Istio Metrics (Prometheus):
- istio_requests_total: request count
- istio_request_duration_milliseconds: latency
- istio_request_bytes: request size
- istio_response_bytes: response size

Kiali Dashboard:
- Service topology visualization
- Traffic flow tracing
- Circuit Breaker status monitoring
```

<br/>

### Q18. How Do You Choose Between IPsec VPN and SSL/TLS VPN in Practice?

**IPsec VPN (Site-to-Site):**

**OSI layer:**
```
IPsec operates at OSI Layer 3 (the network layer)
→ Encrypts at the IP packet level
→ Transparently supports every upper-layer protocol (TCP/UDP, etc.)
```

**Architecture:**
```
On-Premise DC ← IPsec Tunnel → AWS VPC
       ┌───────────┐            ┌───────────┐
       │  Router   │──────────  VGW/TGW   │
       │  (ASA)    │   IPsec    │  (AWS)    │
       └───────────┘            └───────────┘
         |                          |
    Private Subnet            Private Subnet
```

**Configuration (AWS Site-to-Site VPN):**
```
1. Customer Gateway (CGW): on-premise public IP
2. Virtual Private Gateway (VGW) or Transit Gateway
3. Create the VPN Connection:
   - IKEv2 (Internet Key Exchange)
   - AES-256-GCM encryption
   - SHA-256 hashing
   - DH Group 14 or higher
4. BGP routing (dynamic) or static routing
5. Tunnel redundancy (HA)
```

**How IPsec works:**
```
Transport Mode:
[IP Header | IPsec Header | Encrypted Payload]
→ The IP header stays in plaintext; only the payload is encrypted
→ Used for host-to-host communication

Tunnel Mode:
[New IP Header | IPsec Header | Encrypted [Original IP Header | Payload]]
→ Encrypts the entire original IP packet, then encapsulates it in a new IP header
→ Used for site-to-site VPNs (the most common case)
```

**Pros:**
- **Network-level transparency**: Supports every protocol (TCP, UDP, ICMP, GRE, etc.)
- **High performance**: Hardware acceleration available (ASA, Fortinet, etc.)
- **Best for site-to-site**: Joins two networks as if they were one
- **Routing integration**: Dynamic routing via BGP

**Cons:**
- **High configuration complexity**: Requires Phase 1/2 negotiation and matching cipher suites
- **NAT traversal issues**: ESP packets are hard to handle behind NAT (solved by NAT-T)
- **Client software required**: Remote users must install an IPsec client
- **Harder to pass through firewalls**: UDP 500, 4500 and ESP (Protocol 50) must be allowed

**SSL/TLS VPN (Remote Access):**

**OSI layer:**
```
SSL/TLS operates at OSI Layers 5~6 (session ~ presentation layer)
→ Encrypts application data
→ TCP-based (uses port 443)
→ Tunnels specific applications such as HTTP, RDP, SSH
```

**Architecture:**
```
Remote User (Laptop) ← SSL VPN → Corporate Network
       ┌─────────┐                 ┌───────────┐
       │ Browser │────HTTPS────────│ SSL VPN   │
       │(443 Port)│                │ Gateway   │
       └─────────┘                 └───────────┘
                                        |
                                   Internal Apps
```

**How SSL VPN works:**
```
1. The client connects to the SSL VPN Gateway over HTTPS (443)
2. TLS handshake (certificate validation, session key exchange)
3. Two modes:

Portal Mode (Web-Based):
- Access with just a web browser
- Applications rendered with HTML5/JavaScript
- RDP and SSH web clients provided
- Limited functionality (file transfer, specific apps only)

Tunnel Mode (Full VPN):
- Lightweight client installed (OpenVPN, Pulse Secure)
- Creates a virtual network adapter (tun0)
- Tunnels all traffic or uses split tunneling
- Experience similar to IPsec
```

**Configuration (OpenVPN):**
```
1. Create the CA certificate
2. Issue the server certificate
3. Issue client certificates
4. OpenVPN server configuration:
   proto tcp        # use TCP (firewall-friendly)
   port 443         # HTTPS port (443)
   dev tun          # tunnel interface
   cipher AES-256-CBC
   auth SHA256
   comp-lzo         # compression
5. Distribute client profiles (.ovpn)
```

**Pros:**
- **Web-based access**: Works with just a browser (Portal Mode)
- **NAT/firewall-friendly**: Passes through almost any firewall on HTTPS (443)
- **Fine-grained access control**: URL-based, per-application permissions
- **Simple setup**: Good user experience, connects in a few clicks
- **Zero Trust integration**: Easy to pair with an Identity-Aware Proxy

**Cons:**
- **Application-level limits**: Portal Mode supports only some protocols (UDP limited)
- **Performance overhead**: TLS handshake + TCP encapsulation (the TCP-over-TCP problem)
- **Tunnel Mode limits**: Lower throughput than IPsec (software encryption)

**Layer-by-layer summary:**
```
OSI layer view:

IPsec (Layer 3 - Network):
┌─────────────────────────────────┐
│ Application (7)                 │
│ Presentation (6)                │
│ Session (5)                     │
│ Transport (4) - TCP/UDP         │ ← all encrypted
│ Network (3) - IP [IPsec runs]   │ ← IP packet encrypted
│ Data Link (2)                   │
│ Physical (1)                    │
└─────────────────────────────────┘

SSL/TLS (Layer 5-6 - Session/Presentation):
┌─────────────────────────────────┐
│ Application (7) - HTTPS         │ ← application data encrypted
│ Presentation (6) [TLS runs]     │ ← SSL/TLS encryption
│ Session (5) [TLS runs]          │ ← session management
│ Transport (4) - TCP             │ ← TCP in plaintext (headers only)
│ Network (3) - IP                │ ← IP in plaintext
│ Data Link (2)                   │
│ Physical (1)                    │
└─────────────────────────────────┘
```

**Practical selection criteria:**

| Requirement                | IPsec VPN            | SSL/TLS VPN          |
|----------------------------|----------------------|----------------------|
| Site-to-Site connection    | ✅ Best              | ❌ Not recommended   |
| Remote users (BYOD)        | ❌ Complex           | ✅ Best              |
| All-protocol support       | ✅ Supported         | ⚠️ Limited           |
| NAT/Firewall traversal     | ⚠️ Needs NAT-T       | ✅ Easy (443)        |
| Performance (Throughput)   | ✅ High              | ⚠️ Medium            |
| Configuration complexity   | ⚠️ High              | ✅ Low               |
| Access control granularity | ⚠️ IP-based          | ✅ App-level         |
| Cost                       | ⚠️ Requires hardware | ✅ Software          |

**Hybrid approach:**
```
IPsec VPN: HQ ↔ AWS (Site-to-Site)
SSL VPN:   remote workers → AWS (Remote Access)

AWS Client VPN (Managed SSL VPN):
- Based on OpenVPN
- Active Directory integration
- Auto scaling
- CloudWatch monitoring
```

**AWS Direct Connect + VPN:**
```
Primary:   Direct Connect (dedicated line, not encrypted)
Secondary: IPsec VPN over Internet (backup, encrypted)

→ High performance + high availability + security
```

> **💡 Term Explanation**: 
> - For detailed explanations of the terms used in the DNS and security questions (Q13-Q18) — DNS Recursive/Iterative Query, DNSSEC, GeoDNS, Reverse Proxy Caching, Circuit Breaker, IPsec/SSL VPN, etc. —
> - refer to the **[Consolidated Key Terms > DNS](EN_Network#dns-domain-name-system)**, **[Proxy & Load Balancing](EN_Network#proxy--load-balancing)**, and **[Packet Analysis & Security](EN_Network#packet-analysis--security)** sections.

<br/>


## References

- [← Back to EN_Network](EN_Network)
