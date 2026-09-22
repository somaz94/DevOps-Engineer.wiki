# Kubernetes Networking

## Service Types & Advanced Networking (Q6, Q11-Q21)

<br/>

### Q6. Kubernetes Service Type & ExternalTrafficPolicy

#### Kubernetes Service Type

In Kubernetes, a Service is an abstraction that defines a logical set of Pods and a policy by which to access them. The Service Type specifies how the Service is exposed to the network.

The main Service Types include:

- **ClusterIP**: This default service type provides a service only accessible within the cluster.
- **NodePort**: Exposes the service on each Node's IP at a static port. You can contact the NodePort service from outside the cluster by requesting `<NodeIP>:<NodePort>`.
- **LoadBalancer**: Creates an external load balancer in the current cloud (if supported) and assigns a fixed, external IP to the service.
- **ExternalName**: Maps the service to the contents of the `externalName` field (e.g., `foo.bar.example.com`), by returning a CNAME record with its value.

#### ExternalTrafficPolicy

`externalTrafficPolicy` is an option of a Service of type `LoadBalancer` or `NodePort` that controls how the incoming traffic is routed. It can have two values: `Cluster` or `Local`.

- **Cluster**: The traffic is routed to any node, and if that node doesn't have a pod for the service, the traffic is forwarded to a node that does. This can cause an extra hop, and the client source IP is replaced by the node IP (SNAT).
- **Local**: The traffic is only routed to the nodes that have the pod for the service. If the traffic hits a node without a pod, it's dropped, not forwarded. This preserves the original source IP address but can lead to uneven distribution of traffic across the pods.

---

<br/>

### Q11. How does ARP Proxy work in same-node Pod communication?

- A Pod's veth pair connects to the host's `caliXXX` interface. The `caliXXX` interface has no IP — only a MAC address.
- When a Pod sends an ARP request to learn the destination Pod's MAC address, the host kernel's ARP Proxy responds with its own MAC address.
- The Pod sends the packet to the host MAC, and the host routing table forwards it to the destination Pod's veth interface.
- This enables efficient inter-Pod communication without an L2 bridge.

<br/>

### Q12. What is the VXLAN encapsulation process in Overlay Networks and its performance impact?

VXLAN operates as L2-over-L3 tunneling:

1. Pod's original packet (Inner Ethernet + IP)
2. VXLAN header added (includes VNID)
3. Outer UDP header added (port 4789)
4. Outer IP header added (node IP)
5. Outer Ethernet header

MTU decreases from 1500 to 1450 bytes (50-byte overhead), introducing CPU overhead (encapsulation/decapsulation) and ~3% bandwidth overhead. AWS VPC CNI solves this by having Pods use VPC IPs directly.

<br/>

### Q13. What are the performance differences between iptables and IPVS modes, and how do you choose?

- **iptables**: Sequential search with O(n) complexity. Performance degrades with 1000+ Services. Requires full rewrite on rule update.
- **IPVS**: Hash table with O(1) complexity, suitable for large clusters. Supports multiple load balancing algorithms: `rr` (round-robin), `lc` (least connections), `sh` (source hashing).
- **Recommendation**: Use iptables for fewer than 100 Services; IPVS for larger clusters. IPVS allows real-time connection state inspection via `ipvsadm`.

<br/>

### Q14. Explain the kube-proxy iptables chain structure and DNAT/SNAT process.

When a Service is created, kube-proxy generates iptables rules:

- `PREROUTING` → `KUBE-SERVICES` → `KUBE-SVC-XXX` → `KUBE-SEP-XXX` (each Pod endpoint)
- **ClusterIP traffic**: DNAT converts to Pod IP
- **NodePort traffic**: `KUBE-MARK-MASQ` marks the packet, then SNAT converts to node IP (`externalTrafficPolicy: Cluster`). With `Local`, SNAT is skipped.
- `conntrack` tracks connections to ensure correct routing of response packets.

Use `iptables-save` to inspect all rules and trace from the `KUBE-SERVICES` chain.

<br/>

### Q15. How does CoreDNS caching work and what is the impact of the ndots setting?

- The Pod's resolver appends search domains based on the `ndots` setting (default: 5) in `/etc/resolv.conf` before querying CoreDNS.
- For non-FQDN queries, search domains are appended sequentially — a lookup for `my-service` can trigger up to 6 queries.
- Reduce query count by lowering `ndots` or using FQDNs like `my-service.namespace.svc.cluster.local`.
- CoreDNS uses the `cache` plugin for TTL-based caching, reducing response time to milliseconds. The `autopath` plugin optimizes search order.

<br/>

### Q16. How does Calico's BGP routing work, and what is the role of Route Reflectors?

- Calico uses BGP to advertise Pod CIDR information between nodes.
- **Full-mesh mode**: All nodes peer with each other, creating N(N-1)/2 connections — scalability issues beyond 100 nodes.
- **Route Reflector mode**: A central RR node manages routing information, requiring only N connections.
- RR nodes should be redundant to avoid SPOF. Use Kubernetes Nodes as RR or deploy dedicated RR instances.
- Check BGP peer status with `calicoctl node status`.

<br/>

### Q17. How can you implement Pod-to-Pod mTLS without a Service Mesh?

1. Generate CA certificates with Cert-Manager
2. Mount TLS Secrets to each Pod
3. Implement TLS handshake in the application

Use NetworkPolicy to allow only specific labeled Pods to communicate, and restrict privileges with PSA (Pod Security Admission).

Service Meshes like Linkerd/Istio automate this without application code changes, providing traffic encryption, authentication, authorization, and Observability in one place.

<br/>

### Q18. How do Ingress Controllers work, and how do NGINX vs Traefik vs Istio Gateway compare?

- Ingress Controllers watch Ingress resources and auto-generate reverse proxy configurations.
- **NGINX Ingress**: Most mature and stable; annotation-based configuration; global settings via ConfigMap.
- **Traefik**: Dynamic configuration; automatic SSL (Let's Encrypt); middleware chaining; Kubernetes CRD support.
- **Istio Gateway**: Integrated with Service Mesh; L7 routing; traffic splitting (Canary); built-in mTLS and Observability.

**Selection guide**: NGINX for simple L7 routing, Traefik for dynamic environments, Istio for advanced microservice features.

<br/>

### Q19. What is the difference between AWS LoadBalancer Controller and the legacy Cloud Provider?

| | Legacy (in-tree) | AWS LoadBalancer Controller (out-of-tree) |
|---|---|---|
| Update cycle | Slow (tied to K8s core) | Independent, fast |
| LB support | Classic LB only | ALB + NLB native |
| Features | Basic | IP mode, TargetGroupBinding, WAF integration, Subnet Discovery, NLB client IP preservation |

When creating an ALB via Ingress, fine-grained control is possible through annotations. When creating an NLB via Service, you can choose Instance/IP type. IP type registers Pod IPs directly, eliminating node hops.

<br/>

### Q20. How do you verify external client source IP, and what is the difference between X-Forwarded-For and Proxy Protocol?

- **AWS**: `externalTrafficPolicy: Local` + NLB (Proxy Protocol v2) to preserve client IP. ALB uses `X-Forwarded-For` header.
- **On-Premise**: `externalTrafficPolicy: Local` + MetalLB (Layer2/BGP mode).

| | X-Forwarded-For | Proxy Protocol |
|---|---|---|
| Layer | L7 (HTTP header) | L4 (TCP connection) |
| Operation | Application must parse | Binary header at connection start |
| Support | All HTTP proxies | NGINX, HAProxy, NLB |
| Performance | Slightly more overhead | Better performance |

When using `externalTrafficPolicy: Local`, configure Anti-Affinity to distribute Pods evenly across all nodes to avoid traffic imbalance.

> **Key Terms**: ARP Proxy, Overlay Network, VXLAN, IPIP, iptables, IPVS, CNI, Calico, BGP, CoreDNS, Ingress Controller, X-Forwarded-For, Proxy Protocol — refer to the **[Networking](EN_Kubernetes#networking)** glossary section for detailed explanations.

<br/>

### Q21. Explain the full packet flow from external client to Pod step-by-step.

1. **External Traffic** → Ingress Controller / LoadBalancer (AWS ELB, NLB, ALB)
2. **Service ClusterIP** (Virtual IP, Endpoints management)
3. **kube-proxy** (iptables `KUBE-SERVICES` chain, DNAT to Pod IP; IPVS mode uses hash table)
4. **CNI Network** (Calico/Flannel routing; same-node uses veth pair + ARP Proxy)
5. **Overlay Network** (different node uses VXLAN/IPIP encapsulation, tunneling interface)
6. **Pod Container Port** reached

**Debugging**: `kubectl logs`, `tcpdump`, `iptables-save`, check Endpoints, validate NetworkPolicy.

> **Key Terms**: ClusterIP, Endpoints, DNAT, IPVS, CNI, veth pair, ARP Proxy, Overlay Network, VXLAN, IPIP, encapsulation, NetworkPolicy — refer to the **[Networking](EN_Kubernetes#networking)** glossary section for detailed explanations.

<br/>

### Q21-1. What is the full process of CNI Plugin setting up Pod networking, and what is the role of IPAM?

CNI (Container Network Interface) is the standard interface between kubelet and network plugins.

#### Pod Network Setup Flow:

1. kubelet requests container creation via CRI (Container Runtime Interface)
2. CRI creates a network namespace
3. kubelet calls CNI Plugin (ADD command)
4. **IPAM (IP Address Management)** Plugin assigns an available IP address
5. CNI Plugin creates a veth pair (one end in Pod namespace, the other on the host)
6. Sets IP on the Pod-side interface and adds default route
7. Connects host-side interface to bridge or routing table
8. CNI returns result (IP, Gateway, DNS) to kubelet

#### IPAM Types:

- **host-local**: Stores IP allocation in local files; simple but no cross-node synchronization.
- **Calico IPAM**: Distributed IP management via etcd; efficient allocation using IP Pool concept.
- **Whereabouts**: Multi-network IP management via etcd/Kubernetes API.

#### Debugging:

```bash
# CNI logs
ls /var/log/pods/
ls /opt/cni/bin/

# IP allocation status (Calico)
calicoctl ipam show

# Network namespace inspection
ip netns list
nsenter -t <pid> -n ip addr
```

<br/>

### Q21-2. How does the Sidecar Proxy in Service Mesh intercept traffic using iptables rules?

Service Meshes like Istio/Linkerd inject Envoy/linkerd-proxy as a sidecar to intercept all traffic.

#### Sidecar Injection Process:

1. Mutating Admission Webhook modifies Pod Spec
2. Init Container (`istio-init`) configures iptables rules
3. Sidecar Proxy container is added
4. Runs alongside the application container

#### iptables Rule Structure:

```bash
# Outbound traffic interception
-A OUTPUT -p tcp -j ISTIO_OUTPUT
-A ISTIO_OUTPUT ! -d 127.0.0.1/32 -j ISTIO_REDIRECT
-A ISTIO_REDIRECT -p tcp -j REDIRECT --to-ports 15001

# Inbound traffic interception
-A PREROUTING -p tcp -j ISTIO_INBOUND
-A ISTIO_INBOUND -p tcp --dport 80 -j REDIRECT --to-ports 15006
```

#### How It Works:

- **Outbound**: Redirects application's outbound traffic to Envoy's port 15001
- **Inbound**: Redirects incoming traffic to Envoy's port 15006
- Envoy applies mTLS, routing, load balancing, Retry, Circuit Breaker, then forwards to actual destination

#### Exclusions:

- Envoy's own traffic is excluded to prevent infinite loops
- Prometheus metrics port (15090) excluded
- Use `traffic.sidecar.istio.io/excludeOutboundPorts` annotation to exclude specific ports

<br/>

### Q21-3. What causes MTU mismatch-induced packet fragmentation in Kubernetes, and how do you fix it?

MTU (Maximum Transmission Unit) is the maximum packet size that can be transmitted at once.

#### The Problem:

- Standard Ethernet MTU: 1500 bytes
- VXLAN Overlay overhead: 50 bytes (VXLAN header 8 + Outer IP 20 + Outer UDP 8 + Outer Ethernet 14)
- Effective Pod MTU: 1450 bytes
- Sending 1500-byte packets causes fragmentation

#### Symptoms:

- Performance degradation during large data transfers
- TCP connections dropping mid-session
- Communication failure when PMTUD (Path MTU Discovery) fails

#### Solutions:

**1. Auto-set Pod MTU:**

```yaml
# Calico CNI configuration
apiVersion: projectcalico.org/v3
kind: FelixConfiguration
metadata:
  name: default
spec:
  mtuIfacePattern: "^((en|wl|ww|sl|ib)[opsx].*|(eth|wlan|wwan).*)"
  vxlanMTU: 1450
```

**2. CNI auto-detection:**

- Calico: `FELIX_IPINIPMTU`, `FELIX_VXLANMTU` environment variables
- Cilium: Auto-calculated based on `tunnel-protocol` setting
- AWS VPC CNI: Auto-set based on ENI MTU (Jumbo Frame up to 9001)

**3. TCP MSS Clamping:**

```bash
iptables -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

**4. Enable Jumbo Frames on physical interface:**

```bash
ip link set dev eth0 mtu 9000
```

#### Verification:

```bash
# Check MTU inside Pod
kubectl exec -it <pod> -- ip link show eth0

# PMTUD test (ping with Don't Fragment flag)
ping -M do -s 1472 <destination>   # OK if MTU 1500
ping -M do -s 1422 <destination>   # For VXLAN environments
```

<br/>

### Q21-4. Explain NodePort Service SNAT behavior and the Session Affinity problem.

NodePort Service allows external access via a specific port on all nodes.

#### Default Behavior (externalTrafficPolicy: Cluster):

1. External client requests `Node1:30080`
2. Node1's kube-proxy randomly selects Pod B on Node2
3. **SNAT** occurs: client IP → Node1 IP
4. Pod B perceives Node1 as the client (original IP lost)
5. Response also returns through Node1 (extra hop)

#### Why SNAT Occurs:

- If Pod B responds directly to the client IP, the client sent the request to Node1 but receives a response from Node2, breaking the connection (asymmetric routing).
- SNAT maintains Node1 IP to guarantee the response path.

#### Session Affinity Problem:

```yaml
apiVersion: v1
kind: Service
spec:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800
```

**Issue**: Due to SNAT, all requests appear to come from the node IP. Multiple clients through the same node are all routed to the same Pod (imbalance).

#### Solutions:

**1. Use externalTrafficPolicy: Local:**

```yaml
spec:
  type: NodePort
  externalTrafficPolicy: Local
```

- Pros: Preserves client IP, Session Affinity works correctly, fewer hops
- Cons: Requests to nodes without Pods fail; possible imbalance

**2. LoadBalancer + Proxy Protocol:**

```yaml
service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
service.beta.kubernetes.io/aws-load-balancer-proxy-protocol: "*"
```

**3. Use Ingress Controller:**

- Forward original IP via `X-Forwarded-For` header at L7
- Ingress manages Session Affinity (cookie-based)

#### Debugging:

```bash
# Check conntrack table
conntrack -L | grep <service-ip>

# Check iptables SNAT rules
iptables -t nat -L KUBE-POSTROUTING -n -v

# Watch endpoint changes
kubectl get endpoints <service> --watch
```

<br/>

### Q21-5. How do you configure a Dual-Stack (IPv4/IPv6) Kubernetes cluster, and what should you consider?

Dual-Stack supports both IPv4 and IPv6 simultaneously (GA in K8s 1.23+).

#### Cluster Configuration:

```yaml
# kube-apiserver flags
--service-cluster-ip-range=10.96.0.0/12,fd00:1234::/112

# kube-controller-manager flags
--cluster-cidr=10.244.0.0/16,fd00:5678::/104
--service-cluster-ip-range=10.96.0.0/12,fd00:1234::/112
--node-cidr-mask-size-ipv4=24
--node-cidr-mask-size-ipv6=120
```

#### Pod Network:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dual-stack-pod
spec:
  containers:
  - name: app
    image: nginx
status:
  podIPs:
  - ip: 10.244.1.5      # IPv4
  - ip: fd00:5678::5    # IPv6
```

#### Service Configuration:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  ipFamilyPolicy: PreferDualStack  # SingleStack | PreferDualStack | RequireDualStack
  ipFamilies:
  - IPv4
  - IPv6
  clusterIPs:
  - 10.96.100.200       # Primary (IPv4)
  - fd00:1234::200      # Secondary (IPv6)
```

#### CNI Support:

- **Calico**: Full Dual-Stack support, IPv6 BGP peering
- **Cilium**: Native IPv6 support, high performance with eBPF
- **Flannel**: Limited support (VXLAN mode only)

#### Key Considerations:

**1. DNS Resolution:**

```yaml
# CoreDNS auto-generates AAAA records
my-service.default.svc.cluster.local.  # Returns A + AAAA
```

**2. Application Compatibility:**

- `0.0.0.0:8080` → `[::]:8080` (IPv6 binding)
- Go: `net.Listen("tcp", ":8080")` supports Dual-Stack automatically
- Python: `socket.AF_INET6` + `IPV6_V6ONLY=0`

**3. NetworkPolicy:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
spec:
  ingress:
  - from:
    - ipBlock:
        cidr: 10.0.0.0/8      # IPv4
    - ipBlock:
        cidr: fd00::/8        # IPv6
```

**4. Cloud Provider Constraints:**

- AWS: Requires VPC IPv6 CIDR; both ALB and NLB support dualstack
- GCP: GKE supports Dual-Stack; IPv6 must be configured on the cluster and subnet
- Azure: AKS supports Dual-Stack

#### Migration Strategy:

1. Configure IPv4 Single-Stack cluster
2. Gradually add IPv6 with `ipFamilyPolicy: PreferDualStack`
3. Validate IPv6 compatibility per application
4. Enforce with `ipFamilyPolicy: RequireDualStack`
5. Switch primary IP Family to IPv6 (change `ipFamilies` order)

#### Debugging:

```bash
# Check Pod IPv6 address
kubectl get pod <pod> -o jsonpath='{.status.podIPs}'

# Test IPv6 connectivity
kubectl exec -it <pod> -- curl -6 http://[fd00:1234::200]:80

# Check CNI IPv6 routing
ip -6 route show
```

<br/>

---

## Network Packet Flow (External → Cluster)

### 19. Kubernetes Network Packet Flow (External → Cluster)

Understanding how external traffic reaches a Kubernetes cluster lets you debug networking issues effectively. Let's walk through the full flow of a packet from the outside to a Pod, step by step.

#### Packet Flow Stages

```mermaid
graph LR
    A[External Traffic] --> B[Ingress Controller / LoadBalancer]
    B --> C[Service ClusterIP]
    C --> D[kube-proxy iptables/IPVS]
    D --> E[CNI Network]
    E --> F[Pod Container Port]
    
    D -.DNAT.-> E
    E -.Overlay Network.-> F
```

#### 1. External Traffic Entry Point

External traffic first enters the cluster through an **Ingress Controller** or a **LoadBalancer**.

- **Ingress Controller**: Handles HTTP/HTTPS traffic and provides domain-based routing.
  - e.g., NGINX Ingress, Traefik, HAProxy
- **LoadBalancer**: An external load balancer provided by the cloud environment.
  - e.g., AWS ELB, GCP Load Balancer, Azure Load Balancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 8080
  selector:
    app: my-app
```

#### 2. Forwarding to the Service Object

Traffic is forwarded to the **ClusterIP** of the **Service** object.

- A **ClusterIP** is a **Virtual IP**, not an actual physical IP.
- This virtual IP is only valid inside the cluster and is not assigned to a real network interface.
- The Service finds matching Pods via its Selector and manages their IPs in an **Endpoints** object.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

#### 3. Packet Routing by kube-proxy

**kube-proxy** manages iptables or IPVS rules on each node, translating packets destined for the Service IP into the actual Pod IP.

##### kube-proxy operating modes

- **iptables mode** (default):
  - **DNAT (Destination NAT)** from Service IP to Pod IP
  - Selects a Pod randomly
  - Potential performance degradation in large clusters

- **IPVS mode**:
  - Leverages the Linux kernel's IPVS (IP Virtual Server)
  - Provides more efficient load-balancing algorithms
  - Suitable for large clusters

```bash
# Check the kube-proxy mode
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode

# Check iptables rules (run on the node)
sudo iptables -t nat -L -n | grep my-service
```

#### 4. Delivery to the Pod Network via CNI

The packet is delivered to the target Pod's container port through the network configured by the **CNI (Container Network Interface)**.

##### CNI roles

- Assigns IP addresses to Pods
- Configures Pod-to-Pod network connectivity
- Applies network policies (NetworkPolicy)

##### Major CNI plugins

- **Calico**: NetworkPolicy support, excellent scalability
- **Flannel**: Simple overlay network
- **Weave Net**: Encryption support
- **Cilium**: eBPF-based, high performance

```yaml
# NetworkPolicy example
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

#### 5. Inter-Node Communication (Overlay Network)

When a Pod is on a different node, inter-node communication happens through an **Overlay network**.

##### Overlay Network technologies

- **VXLAN**: The most commonly used overlay protocol
- **IPIP**: IP-in-IP tunneling
- **WireGuard**: Encrypted tunneling

```bash
# Check the VXLAN interface
ip -d link show type vxlan

# Check the CNI configuration
cat /etc/cni/net.d/10-calico.conflist
```

#### Common Networking Problems and Debugging

##### 1. Service Endpoints problem

If a Service has no Pods matching its Selector, no Endpoints are created, causing a **503 error**.

```bash
# Check Endpoints
kubectl get endpoints my-service

# Check Service and Pod Selector matching
kubectl get pods -l app=my-app
```

##### 2. Communication blocked by NetworkPolicy

A NetworkPolicy configuration can block Pod-to-Pod traffic.

```bash
# Check NetworkPolicies
kubectl get networkpolicies

# Inspect a NetworkPolicy in detail
kubectl describe networkpolicy allow-from-frontend
```

##### 3. CNI problem

If the CNI fails, inter-node communication becomes impossible.

```bash
# Check CNI Pod status (Calico example)
kubectl get pods -n kube-system | grep calico

# Check CNI logs
kubectl logs -n kube-system calico-node-xxxxx
```

##### 4. kube-proxy failure

If kube-proxy fails, Service routing becomes impossible.

```bash
# Check kube-proxy Pod status
kubectl get pods -n kube-system | grep kube-proxy

# Check kube-proxy logs
kubectl logs -n kube-system kube-proxy-xxxxx
```

#### Packet Flow Debugging Tools

```bash
# 1. Test Pod connectivity
kubectl exec -it my-pod -- curl http://my-service:80

# 2. Check DNS
kubectl exec -it my-pod -- nslookup my-service

# 3. Trace the network (tcpdump)
kubectl exec -it my-pod -- tcpdump -i any -n port 8080

# 4. Service details
kubectl describe service my-service

# 5. Check Pod network interfaces
kubectl exec -it my-pod -- ip addr show
```

#### Full Packet Flow Summary

1. **External Traffic** → enters via Ingress/LoadBalancer
2. **Ingress/LoadBalancer** → routes to the Service ClusterIP
3. **Service (Virtual IP)** → recognized by kube-proxy
4. **kube-proxy** → DNAT to the Pod IP via iptables/IPVS rules
5. **CNI Network** → delivers the packet to the node hosting the Pod (via the Overlay Network if needed)
6. **Pod Container Port** → arrives at the final destination

Understanding this flow lets you systematically debug Kubernetes networking issues and quickly identify problems that can occur at each stage.

#### Reference

- [Kubernetes Network Deep Dive](https://kubernetes.io/docs/concepts/services-networking/)
- [CNI Plugin Overview](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)

---

## Reference

- [← Back to EN_Kubernetes](EN_Kubernetes)
