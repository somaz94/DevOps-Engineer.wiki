# Network: OSI 7 Layers & Routing (Q6-Q12)

<br/>

### Q6. Explain the encapsulation process across the OSI 7 layers and the TCP/IP 4 layers.

**Encapsulation when sending data:**
```
Application Layer (L7):  "Hello" 
                         ↓
Presentation Layer (L6): [Encoding] "Hello"
                         ↓
Session Layer (L5):      [Session ID] + Data
                         ↓
Transport Layer (L4):    [TCP Header (Port)] + Segment
                         ↓
Network Layer (L3):      [IP Header (Src/Dst IP)] + Packet
                         ↓
Data Link Layer (L2):    [Ethernet Header + MAC] + Frame + [FCS]
                         ↓
Physical Layer (L1):     Bits (electrical signal)
```

**PDU (Protocol Data Unit) per layer:**
- **L7-L5 (Application/Presentation/Session)**: Data
- **L4 (Transport)**: Segment (TCP) / Datagram (UDP)
- **L3 (Network)**: Packet
- **L2 (Data Link)**: Frame
- **L1 (Physical)**: Bits

**Mapping to the TCP/IP 4 layers:**
```
OSI 7 Layers               TCP/IP 4 Layers
─────────────────────────────────────────
Application (7)    ┐
Presentation (6)   ├──→  Application Layer
Session (5)        ┘
                   
Transport (4)      ───→  Transport Layer (TCP/UDP)
                   
Network (3)        ───→  Internet Layer (IP, ICMP, ARP)
                   
Data Link (2)      ┐
Physical (1)       ┘──→  Network Interface Layer
```

**Example: a real HTTP request:**
```
1. Application: HTTP GET /index.html
2. Transport: TCP Header (Src Port: 54321, Dst Port: 80, SEQ, ACK)
3. Network: IP Header (Src: 192.168.1.10, Dst: 93.184.216.34)
4. Data Link: Ethernet Header (Src MAC: aa:bb:cc:dd:ee:ff, Dst MAC: Gateway MAC)
5. Physical: transmitted as electrical signals
```

**Decapsulation:**
- The receiver strips each layer's header in reverse order to extract the data

<br/>

### Q7. How do the TCP 3-Way Handshake and 4-Way Handshake work, and how do the states change?

**TCP 3-Way Handshake (connection setup):**
```
Client (CLOSED)                         Server (LISTEN)
    |                                       |
    | (SYN_SENT)                            |
    |--------- SYN (SEQ=100) -------------->|
    |                                       | (SYN_RECEIVED)
    |<-- SYN-ACK (SEQ=200, ACK=101) --------|
    | (ESTABLISHED)                         |
    |--------- ACK (ACK=201) -------------->| (ESTABLISHED)
    |                                       |
    |========= Data Transfer ===============|
```

**State transitions:**
- Client: `CLOSED → SYN_SENT → ESTABLISHED`
- Server: `LISTEN → SYN_RECEIVED → ESTABLISHED`

**TCP 4-Way Handshake (connection teardown):**
```
Client                                  Server
    |                                       |
    | (FIN_WAIT_1)                          |
    |--------- FIN (SEQ=300) -------------->|
    |                                       | (CLOSE_WAIT)
    |<-------- ACK (ACK=301) ---------------|
    | (FIN_WAIT_2)                          |
    |                                       |
    |<-------- FIN (SEQ=400) ---------------| (LAST_ACK)
    | (TIME_WAIT)                           |
    |--------- ACK (ACK=401) -------------->| (CLOSED)
    |                                       |
    | (CLOSED after waiting 2*MSL)          |
```

**TIME_WAIT state (2MSL):**
- **Purpose**: absorb delayed packets and allow the final ACK to be retransmitted
- **MSL (Maximum Segment Lifetime)**: typically 30 seconds to 2 minutes
- **Problem**: socket exhaustion when many connections are opened and closed
- **Fix**: `SO_REUSEADDR`, connection pooling

**Half-Close:**
```
Client: shutdown(SHUT_WR) → sending closed, receiving still possible
Server: can keep sending data
→ each direction can be closed independently
```

**Abnormal termination (RST):**
```
RST flag: closes the connection immediately (no 4-Way)
Used when:
- connecting to a port that does not exist
- timeout
- the application is force-killed
```

<br/>

### Q8. Explain the BGP path selection algorithm and the AS-PATH attribute.

**BGP Path Selection Process (12 steps):**
```
1. Weight (Cisco-only, higher wins)
2. Local Preference (within the AS, higher wins)
3. Locally Originated (self-originated routes win)
4. AS-PATH Length (shorter wins)
5. Origin Type (IGP > EGP > Incomplete)
6. MED (Multi-Exit Discriminator, lower wins)
7. eBGP > iBGP
8. IGP Metric (lower wins)
9. Oldest Route (the oldest route)
10. Router ID (lower wins)
11. Cluster List Length (shorter wins)
12. Neighbor IP (lower wins)
```

**AS-PATH attribute:**
```
AS-PATH: 65001 65002 65003
→ list of AS numbers the route advertisement has traversed (most recent AS first)

Purpose:
1. Loop prevention (reject the route if it contains your own AS number)
2. Path length calculation
3. Routing policy enforcement (avoid transiting specific ASes)
```

**AS-PATH Prepending (traffic engineering):**
```
Normal:     AS-PATH: 65001
Prepended:  AS-PATH: 65001 65001 65001 (artificially lengthened)
→ steers peers toward a different path
```

**BGP Communities:**
```
- NO_EXPORT (65535:65281): do not advertise to other ASes
- NO_ADVERTISE (65535:65282): do not advertise to any other BGP peer
- Custom: e.g. 100:10 (backup path)
```

**Real-world example (AWS Direct Connect):**
```
Control Primary/Secondary links with AS-PATH Prepending
Primary:   AS-PATH 64512
Secondary: AS-PATH 64512 64512 64512
→ automatic failover to Secondary when Primary fails
```

**Preventing BGP hijacking:**
- **RPKI (Resource Public Key Infrastructure)**: validates the mapping between an IP prefix and its origin AS with a certificate (ROA)
- **Route Origin Validation (ROV)**: the receiving side rejects routes whose origin AS does not match the ROA

<br/>

### Q9. What is the OSPF Area concept, and what role does each LSA type play?

**OSPF Area hierarchy:**
```
                    Area 0 (Backbone)
                   [ABR]─────[ABR]
                    /           \
                   /             \
              Area 1           Area 2
           (Regular)         (Stub/NSSA)
```

**Area types:**
- **Backbone Area (Area 0)**: the hub every other Area connects to
- **Regular Area**: allows all LSA types
- **Stub Area**: blocks Type 4 and 5 LSAs (replaced by a default route)
- **Totally Stub Area**: blocks Type 3, 4 and 5 LSAs
- **NSSA (Not-So-Stubby Area)**: uses Type 7 instead of Type 5 (allows redistribution)

**LSA (Link State Advertisement) types:**

**Type 1 (Router LSA):**
- Each router advertises the state of its own links
- Flooded only within the same Area

**Type 2 (Network LSA):**
- The DR (Designated Router) advertises the multi-access network
- Ethernet, Frame Relay, etc.

**Type 3 (Summary LSA):**
- The ABR summarizes and advertises networks from other Areas
- Inter-Area routing

**Type 4 (ASBR Summary LSA):**
- The ABR advertises the location of the ASBR (AS Boundary Router)
- The path to reach Type 5 LSAs

**Type 5 (External LSA):**
- The ASBR advertises routes from external ASes (redistribution)
- Flooded across the whole OSPF domain

**Type 7 (NSSA External LSA):**
- The External LSA used inside an NSSA
- The ABR translates it to Type 5 and propagates it into the Backbone

**OSPF operation flow:**
```
1. Exchange Hello packets → discover Neighbors
2. Elect DR/BDR (multi-access networks)
3. Exchange DBD (Database Description) → synchronize the LSDB
4. Exchange LSR/LSU → request/send missing LSAs
5. Run the SPF (Dijkstra) algorithm → compute shortest paths
6. Update the routing table
```

**Area design best practices:**
- Keep each Area to 50 routers or fewer
- Connect an ABR to at most 3 Areas
- Use Stub Areas to reduce the number of LSAs

<br/>

### Q10. How do NAT/PAT work, and what NAT Traversal techniques exist?

**NAT (Network Address Translation) types:**

**Static NAT (1:1):**
```
Private IP      Public IP
192.168.1.10 ←→ 203.0.113.5 (fixed mapping)
→ used for hosting servers (web server, mail server)
```

**Dynamic NAT (N:M):**
```
Private Pool: 192.168.1.10~192.168.1.20
Public Pool:  203.0.113.5~203.0.113.10
→ allocated dynamically on demand
```

**PAT (Port Address Translation, NAPT):**
```
Private                    Public
192.168.1.10:54321  ←→  203.0.113.5:10001
192.168.1.11:54322  ←→  203.0.113.5:10002
192.168.1.12:54323  ←→  203.0.113.5:10003
→ thousands of internal hosts behind a single Public IP
```

**NAT Translation Table:**
```
| Inside Local   | Inside Global  | Outside Global | Outside Local  |
|----------------|----------------|----------------|----------------|
| 192.168.1.10:54321 | 203.0.113.5:10001 | 8.8.8.8:53 | 8.8.8.8:53 |
```

**The NAT Traversal problem:**
- P2P applications (VoIP, games, video conferencing) fail to connect
- Inside → outside works, but outside → inside connections are impossible

**NAT Traversal techniques:**

**1. STUN (Session Traversal Utilities for NAT):**
```
Client → STUN Server
STUN Server: "Your Public IP is 203.0.113.5:10001"
→ fails behind Symmetric NAT
```

**2. TURN (Traversal Using Relays around NAT):**
```
Client A ← → TURN Server ← → Client B
→ all traffic goes through the relay server (consumes bandwidth)
```

**3. ICE (Interactive Connectivity Establishment):**
```
1. Try to obtain the Public IP via STUN
2. Fall back to TURN on failure
3. Pick the best path among multiple Candidates
→ used by WebRTC
```

**4. UPnP (Universal Plug and Play):**
```
The application asks the router to set up port forwarding automatically
→ security risk (can be abused by malware)
```

**5. Port Forwarding (Static):**
```
Router: external 80 → 192.168.1.10:80
       external 443 → 192.168.1.10:443
→ configured manually when hosting a server
```

**NAT limitations:**
- Breaks the end-to-end principle
- IPsec ESP cannot traverse NAT (solved by NAT-T)
- FTP Active mode fails (solved by ALG)

<br/>

### Q11. How does an ARP Spoofing attack work, and how do you defend against it?

**How ARP (Address Resolution Protocol) works:**
```
1. Host A: "What is the MAC address of 192.168.1.1?" (Broadcast)
2. Gateway: "192.168.1.1 is at 00:11:22:33:44:55" (Unicast)
3. Host A: stores it in the ARP Cache
```

**ARP Cache Table:**
```
$ arp -a
192.168.1.1      00:11:22:33:44:55   dynamic
192.168.1.10     aa:bb:cc:dd:ee:ff   dynamic
```

**ARP Spoofing attack (man-in-the-middle):**
```
Normal:
Client ← → Gateway ← → Internet

Attack:
Client ← → Attacker ← → Gateway ← → Internet
           (intercepts traffic)

The attacker sends a forged ARP Reply:
"The MAC of 192.168.1.1 (Gateway) is [Attacker MAC]"
→ the Client's ARP Cache is poisoned
→ all traffic passes through the attacker
```

**Defenses:**

**1. Static ARP Entry:**
```bash
# Linux
arp -s 192.168.1.1 00:11:22:33:44:55

# Windows
arp -s 192.168.1.1 00-11-22-33-44-55
```
- Pro: blocks ARP Spoofing for the pinned entries
- Con: manual management, must be updated when a MAC changes

**2. DAI (Dynamic ARP Inspection):**
```
The switch validates ARP packets:
- compares against the DHCP Snooping Database
- forwards only valid ARP
- skips validation on trusted ports
```

**3. ARP monitoring tools:**
```bash
# arpwatch (Linux)
arpwatch -i eth0
→ alerts when an ARP change is detected

# XArp (Windows)
→ GUI-based ARP monitoring
```

**4. Network segmentation:**
```
Split broadcast domains with VLANs
→ shrinks the blast radius of ARP Spoofing
```

**5. Port Security (MAC address limits):**
```cisco
switchport port-security maximum 2
switchport port-security violation restrict
switchport port-security mac-address sticky
```

**6. IPsec/VPN:**
- Does not stop ARP Spoofing itself, but limits the damage from eavesdropping
- Even if the attacker intercepts traffic, it cannot be decrypted

<br/>

### Q12. How do a Hub & Spoke network and a Transit Gateway architecture compare?

**Traditional Hub & Spoke (VPN):**
```
        ┌─────────┐
        │  Hub DC │ (Central VPN Gateway)
        └────┬────┘
      ┌──────┼──────┐
      │      │      │
   ┌──▼──┐┌──▼──┐┌──▼──┐
   │Spoke││Spoke││Spoke│
   │  1  ││  2  ││  3  │
   └─────┘└─────┘└─────┘
```

**Pros:**
- Centralized security policy
- Simpler management

**Cons:**
- A Hub failure takes down all communication (SPOF)
- The Hub becomes a bottleneck
- Spoke-to-spoke traffic goes through the Hub (double the hops)

**AWS Transit Gateway architecture:**
```
         ┌─────────────────┐
         │ Transit Gateway │ (Managed Service)
         └────────┬────────┘
      ┌───────────┼───────────┐
      │           │           │
   ┌──▼──┐     ┌──▼──┐     ┌──▼──┐
   │ VPC │     │ VPC │     │ VPC │
   │  A  │     │  B  │     │  C  │
   └─────┘     └─────┘     └─────┘
      │           │           │
   ┌──▼──┐     ┌──▼──┐     ┌──▼──┐
   │ DX  │     │ VPN │     │ VPC │
   └─────┘     └─────┘     │  D  │
                           └─────┘
```

**Transit Gateway advantages:**

**1. High availability:**
- Automatic Multi-AZ deployment
- 99.95% SLA within a region

**2. Scalability:**
- Up to 5,000 attachments per VPC
- 50 Gbps throughput

**3. Separate route tables:**
```
Route Table 1 (Production):
  VPC-Prod-A ↔ VPC-Prod-B

Route Table 2 (Development):
  VPC-Dev-A ↔ VPC-Dev-B

→ Isolation between environments
```

**4. Transit Gateway Peering:**
```
Region A TGW ← → Region B TGW
→ Cross-Region VPC communication
```

**5. Centralized Egress:**
```
All VPCs → Transit Gateway → Egress VPC (NAT Gateway, Firewall)
→ centralized internet egress
```

**Cost comparison:**
```
Hub & Spoke (VPN):
- $0.05/hour per VPN connection * N
- data transfer charges

Transit Gateway:
- $0.05/hour per attachment * N
- data processing $0.02/GB
→ the hourly rate is the same, so weigh the number of VPNs against data processing volume
```

**Migration strategy:**
```
1. Create the Transit Gateway
2. Add VPC Attachments (keep the existing VPNs)
3. Shift route tables over gradually
4. Remove the old VPNs after validation
```

> **💡 Term Explanation**: 
> - For detailed explanations of the terms used in the OSI 7 layers and routing questions (Q6-Q12) — TCP Handshake, BGP AS-PATH, OSPF LSA, NAT/PAT, ARP Spoofing, Transit Gateway, etc. —
> - refer to the **[Consolidated Key Terms > OSI 7 Layers & TCP/IP 4 Layers](EN_Network#osi-7-layers--tcpip-4-layers)** and **[Routing & Network Architecture](EN_Network#routing--network-architecture)** sections.

<br/>


## Reference

- [← Back to EN_Network](EN_Network)
