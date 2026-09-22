# Q3: How DNS Works

**Question**: Explain the entire process by which DNS translates a domain name into an IP address, distinguishing the Recursive Query and Iterative Query methods. Also cover practical use cases for the main DNS record types.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **DNS** | Distributed hierarchical system that translates domain names into IP addresses |
| **Root DNS** | Top-level DNS servers (13 root server identifiers A–M, distributed worldwide via Anycast) |
| **TLD DNS** | Servers managing top-level domains such as .com, .net, .kr |
| **Authoritative DNS** | Authoritative server holding the domain's actual IP address |
| **Recursive DNS** | Server that performs the full lookup on behalf of the client and holds a cache |
| **TTL** | Time To Live — cache validity period (seconds) |

<br/>

## DNS Hierarchy

```
Root DNS (.)
├── .com (TLD)
│   ├── google.com (Authoritative)
│   └── example.com (Authoritative)
├── .net (TLD)
└── .kr (TLD)
```

<br/>

## DNS Lookup Process

### Recursive Query — The Standard in Practice

The client sends a single request to the Recursive DNS, and the Recursive DNS performs the full lookup on its behalf.

```
Client ──① www.example.com?──→ Recursive DNS
                                    ├──② .com NS?──→ Root DNS
                                    ├──③ example.com NS?──→ TLD DNS
                                    └──④ www.example.com A?──→ Authoritative DNS
Client ←──⑤ 93.184.216.34──────── Recursive DNS
```

### Iterative Query

The querier asks Root → TLD → Authoritative DNS directly, one after another. Clients rarely do this themselves, but it is the method the Recursive DNS uses on every cache miss, as in steps ②–④ of the diagram above.

<br/>

## DNS Caching

| Layer | Location | TTL |
|-------|----------|-----|
| Browser cache | Client | 60s (Chrome default) |
| OS cache | Client | Follows TTL |
| Recursive DNS | ISP / Enterprise | Follows TTL (usually minutes to hours) |

On a cache hit, the IP is returned in just 1 RTT.

<br/>

## Main DNS Record Types

| Record | Description | Example |
|--------|-------------|---------|
| **A** | Domain → IPv4 address | `www.example.com → 93.184.216.34` |
| **AAAA** | Domain → IPv6 address | `www.example.com → 2606:2800::1` |
| **CNAME** | Domain → another domain (alias) | `blog.example.com → example.com` |
| **MX** | Designates the mail server (with priority) | `example.com MX 10 mail.example.com` |
| **TXT** | Arbitrary text (SPF, DKIM, domain verification) | `v=spf1 include:_spf.google.com ~all` |
| **NS** | Designates the authoritative nameserver | `example.com NS ns1.example.com` |
| **SOA** | Zone file metadata (Serial, Refresh, etc.) | - |

### CNAME Caveats

- CNAME cannot be used on the apex domain (`example.com`) (conflicts with other records)
- Usable only on subdomains (`www.example.com`)

<br/>

## Advanced DNS Features

| Feature | Description |
|---------|-------------|
| **GeoDNS** | Returns different IPs based on user location (AWS Route 53 Geolocation) |
| **Weighted Routing** | Weight-based traffic distribution (Canary deployments) |
| **Failover Routing** | Automatically switches to Secondary on Health Check failure |
| **DNSSEC** | Attaches digital signatures to DNS responses to prevent spoofing |

<br/>

## Troubleshooting Commands

```bash
dig www.example.com              # Basic lookup
dig @8.8.8.8 www.example.com     # Query a specific DNS server
dig +trace www.example.com       # Trace the full lookup path
dig -x 93.184.216.34             # Reverse lookup (IP → domain)

# Flush DNS cache
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder  # Mac
sudo systemd-resolve --flush-caches                               # Linux
```

<br/>

→ [Back to List](EN_CS_Knowledge)
