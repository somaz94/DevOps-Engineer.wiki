# Kubernetes Troubleshooting in Practice

<br/>

## Troubleshooting (Q31-Q35)

<br/>

### Q31. What is CPU Throttling and how do you optimize CFS Quota?

When CPU Limits are set, they are enforced via CFS (Completely Fair Scheduler) Quota. Throttling can occur even when actual CPU utilization is low.

#### Detection:

```bash
# Per-container CPU usage (throttling itself only shows up in the metrics below)
kubectl top pods --containers

# PromQL query: share of CFS periods that were throttled
rate(container_cpu_cfs_throttled_periods_total[5m]) /
rate(container_cpu_cfs_periods_total[5m]) > 0.25
```

`container_cpu_cfs_throttled_seconds_total` gives the cumulative time a container has spent throttled.

#### Root Cause:

CFS enforces CPU Limits in 100ms periods. A container with `cpu: "500m"` can only use 50ms of CPU per 100ms period. Bursty workloads can exhaust the quota quickly, causing throttling even at low average utilization.

#### Solutions:

**1. Remove Limits or set them high enough (when Guaranteed QoS is not needed):**

```yaml
resources:
  requests:
    cpu: "500m"
  limits:
    cpu: "2000m"   # Set much higher than requests
```

**2. Set only Requests (no Limits) to keep the scheduling guarantee:**

```yaml
resources:
  requests:
    cpu: "500m"
  # No limits — Burstable QoS class
```

**3. Disable CFS Quota on the kubelet (not recommended):**

Setting the kubelet flag `--cpu-cfs-quota=false` stops CFS Quota enforcement for every Pod on that node, so CPU Limits no longer take effect there.

**4. Tune JVM for Java applications:**

`-XX:ActiveProcessorCount` sets the number of CPUs the JVM recognizes.

```yaml
env:
- name: JAVA_OPTS
  value: "-XX:ActiveProcessorCount=2 -XX:+UseContainerSupport"
```

#### Recommendation:

- Set `requests` to actual average usage
- Set `limits` to peak usage (spike tolerance)
- Use `Guaranteed` QoS (requests == limits) only for latency-sensitive workloads

<br/>

### Q32. How do you resolve DNS resolution delays caused by ndots=5?

The `ndots:5` setting in a Pod's `/etc/resolv.conf` sends an external name through every search domain before it is queried as-is, so a single lookup turns into several DNS queries.

#### How It Works:

```
# /etc/resolv.conf in a Pod
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

Querying `example.com` triggers this search order:
1. `example.com.default.svc.cluster.local`
2. `example.com.svc.cluster.local`
3. `example.com.cluster.local`
4. `example.com` (final — only resolves here)

That is four queries for `example.com`, and more when the node adds search domains of its own.

#### Solutions:

**1. Use FQDN (add trailing dot):**

```python
# Code example
requests.get("http://api.example.com./v1/users")
```

**2. Lower ndots per Pod:**

```yaml
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"
    - name: single-request-reopen   # Prevent parallel A/AAAA race condition
```

**3. Enable CoreDNS autopath plugin:**

```yaml
# CoreDNS ConfigMap
data:
  Corefile: |
    .:53 {
      autopath @kubernetes
      kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods verified   # Required by autopath
        fallthrough in-addr.arpa ip6.arpa
      }
      cache 30
    }
```

**4. Deploy NodeLocal DNSCache:**

```bash
# Per-node DNS cache; upstream queries go over TCP to avoid conntrack
# Fill in the sample manifest's placeholders before applying (kube-proxy iptables mode shown)
curl -LO https://raw.githubusercontent.com/kubernetes/kubernetes/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml
coredns=$(kubectl get svc kube-dns -n kube-system -o jsonpath='{.spec.clusterIP}')
sed -i "s/__PILLAR__LOCAL__DNS__/169.254.20.10/g; s/__PILLAR__DNS__DOMAIN__/cluster.local/g; s/__PILLAR__DNS__SERVER__/$coredns/g" nodelocaldns.yaml
kubectl create -f nodelocaldns.yaml
```

#### Monitoring:

```promql
# CoreDNS response time
histogram_quantile(0.99, rate(coredns_dns_request_duration_seconds_bucket[5m]))

# DNS error rate
rate(coredns_dns_responses_total{rcode="SERVFAIL"}[5m])
```

<br/>

### Q33. What is the difference between ImagePullBackOff and ErrImagePull, and how do you fix Private Registry authentication issues?

- **ErrImagePull**: The pull just attempted failed
- **ImagePullBackOff**: Waiting for the next attempt after a failed pull (the wait grows from 10s to 300s)

The exact error is in the Events section of `kubectl describe pod`.

#### Causes and Solutions:

**1. Image does not exist:**

```bash
kubectl describe pod <pod-name>
# Check: Failed to pull image "my-image:v1.0": ... not found
```

**2. Private Registry authentication failure:**

```bash
# Create docker-registry Secret
kubectl create secret docker-registry regcred \
  --docker-server=<registry-url> \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>
```

```yaml
# Reference in Pod spec
spec:
  imagePullSecrets:
  - name: regcred
```

```yaml
# Add to ServiceAccount for automatic use
apiVersion: v1
kind: ServiceAccount
metadata:
  name: default
imagePullSecrets:
- name: regcred
```

**3. Docker Hub rate limit:**

```bash
# Check rate limit status
curl --head -H "Authorization: Bearer <token>" \
  https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest
```

- Solution: Authenticate with a Docker Hub account or set up a registry mirror such as Harbor

**4. Network issue:**

```bash
# Check DNS resolution inside Pod
kubectl run debug --image=busybox --rm -it -- nslookup <registry-url>

# Check node network connectivity
kubectl debug node/<node-name> -it --image=ubuntu
```

**5. Use local image (IfNotPresent):**

```yaml
spec:
  containers:
  - name: app
    image: my-app:v1.0
    imagePullPolicy: IfNotPresent   # Use local cache if available
```

<br/>

### Q34. How do you diagnose the cause of a Node NotReady state and recover?

#### Common Causes:

1. kubelet stopped/crashed
2. Network partition
3. Disk/memory resource exhaustion
4. CNI plugin issue
5. Certificate expiry

#### Diagnosis Steps:

```bash
# Step 1: Check Node conditions
kubectl describe node <node-name>
# Look for: DiskPressure, MemoryPressure, PIDPressure, NetworkUnavailable

# Step 2: SSH to node and check kubelet
systemctl status kubelet
journalctl -u kubelet -f --since "10 minutes ago"

# Step 3: Check resource usage
df -h        # Disk usage
free -m      # Memory usage
df -i        # Inode usage (often overlooked)

# Step 4: Check CNI
kubectl get pods -n kube-system | grep -E "calico|flannel|cilium"
systemctl status containerd
```

#### Common Error Patterns and Fixes:

**kubelet cannot start:**

```bash
# Certificate issue: check expiry of the kubeadm-managed certs
kubeadm certs check-expiration
# kubelet client cert (rotated by the kubelet itself, not renewed by kubeadm)
openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -enddate

# Fix (on every control-plane node): renew, then restart the control-plane static Pods
kubeadm certs renew all
for c in kube-apiserver kube-controller-manager kube-scheduler etcd; do
  mv /etc/kubernetes/manifests/$c.yaml /tmp/ && sleep 20   # kubelet stops the Pod (fileCheckFrequency, 20s)
  mv /tmp/$c.yaml /etc/kubernetes/manifests/ && sleep 20   # kubelet recreates it with the new cert
done
kubeadm certs check-expiration

# Refresh kubeconfig from the renewed admin.conf
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**Disk pressure:**

```bash
# Clean up container images
crictl rmi --prune

# Remove unused Docker images (Docker-runtime nodes only; containerd nodes use crictl above)
docker system prune -af

# Clean up log files
find /var/log -name "*.log" -mtime +7 -delete
journalctl --vacuum-size=500M
```

**CNI issue:**

```bash
# Inspect the CNI config on the affected node
ls -l /etc/cni/net.d/
cat /etc/cni/net.d/10-calico.conflist

# Restart only that node's CNI Pod
kubectl -n kube-system delete pod -l k8s-app=calico-node --field-selector spec.nodeName=<node-name>

# Last resort, on that node only: remove the corrupted conflist; the restarted CNI Pod rewrites it
rm /etc/cni/net.d/10-calico.conflist
kubectl -n kube-system delete pod -l k8s-app=calico-node --field-selector spec.nodeName=<node-name>
```

#### Recovery Procedure:

1. `systemctl restart kubelet` — attempt restart
2. Clean up disk space (`crictl rmi --prune`, `journalctl --vacuum-size`, deleting only old logs)
3. Restart the CNI Pod on that node
4. If unrecoverable — replace the node

**Pod rescheduling**: Once the default toleration for the `node.kubernetes.io/not-ready` / `unreachable` taints expires (`tolerationSeconds: 300`, 5 minutes), Pods are evicted and rescheduled to other nodes.

<br/>

### Q35. How do you resolve a Persistent Volume stuck in Terminating state?

A PV/PVC stuck in Terminating state is usually held by a Finalizer. Finalizers ensure cleanup work runs before the resource is deleted.

#### Diagnosis:

```bash
# Check PVC finalizers
kubectl get pvc <pvc-name> -o jsonpath='{.metadata.finalizers}'
# Output: ["kubernetes.io/pvc-protection"]

# Check PV finalizers
kubectl get pv <pv-name> -o jsonpath='{.metadata.finalizers}'
# Output: ["kubernetes.io/pv-protection"]
```

#### Solution:

Delete any Pod still using the PVC first, then confirm that `Used By` in `kubectl describe pvc <pvc-name>` is empty. Once the Pod is gone, the `kubernetes.io/pvc-protection` finalizer is released on its own and the deletion usually completes. Patching the finalizers to null is a last resort that skips the cleanup work, so use it only after checking the actual volume state.

```bash
# 1. Check if Pod is using the PVC
kubectl get pods --all-namespaces -o json | \
  jq '.items[] | select(.spec.volumes[]?.persistentVolumeClaim.claimName=="<pvc-name>") | .metadata.name'

# 2. Delete the Pod first if it exists
kubectl delete pod <pod-name>

# 3. Last resort, only if still stuck after the Pod is gone: remove PVC Finalizer
kubectl patch pvc <pvc-name> -p '{"metadata":{"finalizers":null}}'

# 4. Last resort: remove PV Finalizer
kubectl patch pv <pv-name> -p '{"metadata":{"finalizers":null}}'
```

#### AWS EBS-specific handling:

With AWS EBS, deletion can hang because the volume never actually detaches. Detach it manually in the AWS Console or with the CLI.

```bash
# Check the volume's attachment state
aws ec2 describe-volumes --volume-ids <volume-id>

# If still attached, force detach
aws ec2 detach-volume --volume-id <volume-id> --force
```

#### Reclaim Policy considerations:

| Policy | Behavior after PVC deletion |
|---|---|
| Delete | PV and underlying storage automatically deleted |
| Retain | PV remains in Released state — manual cleanup required |
| Recycle | (Deprecated) Cleans data and makes available again |

```bash
# Reuse a PV with Retain policy
kubectl patch pv <pv-name> -p '{"spec":{"claimRef":null}}'
```

#### WaitForFirstConsumer:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
volumeBindingMode: WaitForFirstConsumer  # PVC stays Pending until Pod is scheduled
```

When using this mode, a PVC without a Pod will remain in Pending state — this is expected behavior.

> **Key Terms**: CPU Throttling, CFS Quota, ndots, CoreDNS, ImagePullBackOff, Node NotReady, Finalizer — refer to the **[Troubleshooting](EN_Kubernetes#troubleshooting)** glossary section for detailed explanations.

<br/>

---

<br/>

## Pod Failure States: A Comprehensive Summary

<br/>

### Causes and Solutions for Pod Failure States (ImagePullBackOff, ErrImagePull, CrashLoopBackOff, CreateContainerConfigError, Pending)

**Question**: Explain the causes, behavior, and troubleshooting of the main failure states that keep a Pod from running in Kubernetes: ImagePullBackOff, ErrImagePull, CrashLoopBackOff, CreateContainerConfigError, and Pending.

**Answer**:

#### Pod Lifecycle and Failure States

After it is created, a Pod goes through the following stages:

```
Pending → ContainerCreating → Running → Succeeded/Failed
   ↓           ↓                  ↓
Error states can occur
```

Most failure states occur while the kubelet is starting containers.

---

#### 1. ImagePullBackOff / ErrImagePull

**Cause**: The container image cannot be downloaded from the registry

**Scenarios**:
- The image does not exist (wrong image name/tag)
- Private Registry authentication failure
- The registry is unreachable because of a network problem
- Registry rate limit exceeded (Docker Hub free account)

**How it works**:
```
1. The kubelet asks the CRI to pull the image
2. The CRI requests the image from the registry
3. On failure, the status becomes ErrImagePull
4. The kubelet retries (exponential backoff)
5. Repeated failures switch the status to ImagePullBackOff
6. Retry interval: 10s → 20s → 40s → 80s → 160s (max 5 minutes)
```

**Troubleshooting**:

```bash
# 1. Check Pod status
kubectl describe pod my-pod
# Look for the error message in the Events section:
# "Failed to pull image "nginx:invalidtag": rpc error: code = NotFound"

# 2. Check the image name/tag
kubectl get pod my-pod -o jsonpath='{.spec.containers[*].image}'

# 3. Check ImagePullSecrets (Private Registry)
kubectl get pod my-pod -o jsonpath='{.spec.imagePullSecrets}'

# 4. Check the Secret
kubectl get secret my-registry-secret -o yaml

# 5. Test pulling the image directly (on the node)
# After SSH-ing into that node
sudo crictl pull docker.io/library/nginx:latest
```

**Solutions**:

```yaml
# Option 1: Specify a valid image tag
spec:
  containers:
  - name: app
    image: nginx:1.21  # Use a tag that exists

---
# Option 2: Private Registry authentication (create a Secret)
kubectl create secret docker-registry my-registry-secret \
  --docker-server=gcr.io \
  --docker-username=_json_key \
  --docker-password="$(cat key.json)" \
  --docker-email=user@example.com

# Attach the Secret to the Pod
spec:
  imagePullSecrets:
  - name: my-registry-secret
  containers:
  - name: app
    image: gcr.io/my-project/my-app:v1.0

---
# Option 3: Adjust imagePullPolicy
spec:
  containers:
  - name: app
    image: nginx:latest
    imagePullPolicy: IfNotPresent  # Skip the pull when the image exists locally
    # Always (default for :latest)
    # Never (always use the local image)
```

---

#### 2. CrashLoopBackOff

**Cause**: The container exits right after starting and keeps being restarted

**Scenarios**:
- Application code errors (panic, segmentation fault)
- Configuration file errors
- Missing required environment variables
- Liveness Probe failures
- Permission issues (when running as a non-root user)
- Insufficient resources (OOMKilled)

**How it works**:
```
1. The kubelet starts the container
2. The container process exits with an exit code
3. The kubelet tries to restart it (restartPolicy: Always by default)
4. On failure, the restart delay grows (exponential backoff)
5. Delay: 10s → 20s → 40s → 80s → 160s (max 5 minutes)
6. The status shows CrashLoopBackOff
```

**Troubleshooting**:

```bash
# 1. Check Pod status and restart count
kubectl get pod my-pod
# NAME      READY   STATUS             RESTARTS   AGE
# my-pod    0/1     CrashLoopBackOff   5          3m

# 2. Check Pod events
kubectl describe pod my-pod
# Events:
# Back-off restarting failed container

# 3. Check logs (current container)
kubectl logs my-pod

# 4. Check logs of the previous container (before the restart)
kubectl logs my-pod --previous

# 5. Logs from all containers (multi-container Pod)
kubectl logs my-pod --all-containers=true

# 6. Check the exit code
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
# Exit code meanings:
# 0: Normal exit
# 1: General error
# 137: SIGKILL (reason OOMKilled means OOM. With Error, check other causes first, such as an expired grace period)
# 139: Segmentation fault
# 143: SIGTERM

# 7. Check resource usage
kubectl top pod my-pod

# 8. Check for OOMKilled
kubectl describe pod my-pod | grep -i oom
```

**Solutions**:

```yaml
# Option 1: Set environment variables
spec:
  containers:
  - name: app
    image: myapp:v1.0
    env:
    - name: DATABASE_URL
      value: "postgresql://db:5432"
    - name: LOG_LEVEL
      value: "debug"

---
# Option 2: Adjust resource limits (prevent OOMKilled)
spec:
  containers:
  - name: app
    image: myapp:v1.0
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "512Mi"
        cpu: "500m"

---
# Option 3: Tune the Liveness Probe
spec:
  containers:
  - name: app
    image: myapp:v1.0
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 30  # Allow time for startup
      periodSeconds: 10
      failureThreshold: 3

---
# Option 4: Run in debug mode (command override)
spec:
  containers:
  - name: app
    image: myapp:v1.0
    command: ["/bin/sh"]
    args: ["-c", "sleep 3600"]  # Wait 1 hour (for debugging)
```

---

#### 3. CreateContainerConfigError

**Cause**: An error occurs while generating the container configuration

**Scenarios**:
- The ConfigMap or Secret does not exist
- Failure to prepare a Volume Mount's `subPath`
- Invalid environment variable reference

**How it works**:
```
1. The kubelet reads the Pod spec
2. It checks the ConfigMap/Secret references
3. If a resource is missing: CreateContainerConfigError
4. The kubelet retries periodically (waiting for the resource to be created)
```

**Troubleshooting**:

```bash
# 1. Check Pod status
kubectl describe pod my-pod
# Events:
# Error: configmap "app-config" not found

# 2. Check that the ConfigMap exists
kubectl get configmap app-config

# 3. Check that the Secret exists
kubectl get secret app-secret

# 4. Check the Volume configuration
kubectl get pod my-pod -o yaml | grep -A 10 volumes
```

**Solutions**:

```yaml
# Option 1: Create the ConfigMap first
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.conf: |
    server {
      listen 80;
    }

---
# Option 2: Use the optional flag (the Pod runs even without it)
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: app-config
        optional: true  # Start even if the ConfigMap is missing

---
# Option 3: Correct Volume Mount
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf  # Mount only one key of the ConfigMap
  volumes:
  - name: config-volume
    configMap:
      name: nginx-config
```

---

#### 4. Pending State

**Cause**: The Pod cannot be scheduled

**Scenarios**:
- Insufficient resources (nodes lack CPU/memory)
- The PVC is not Bound
- Node Selector/Affinity conditions are not met
- Taints/Tolerations mismatch

**Troubleshooting**:

```bash
# 1. Find why scheduling failed
kubectl describe pod my-pod
# Events:
# 0/3 nodes are available: insufficient cpu.

# 2. Check node resources
kubectl top nodes
kubectl describe nodes

# 3. Check PVC status
kubectl get pvc
# A Pending STATUS means no PV is available

# 4. Check the Node Selector
kubectl get pod my-pod -o jsonpath='{.spec.nodeSelector}'
```

**Solutions**:

```yaml
# Option 1: Reduce resource requests
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "100m"  # Reduced from 1000m to 100m
        memory: "128Mi"

---
# Option 2: Add nodes (scale out the cluster)
# Enable EKS autoscaling or add nodes manually

---
# Option 3: Provision a PV
# Check the StorageClass provisioner, then wait for the PV to be created automatically
kubectl get storageclass
```

---

#### Failure State Flowchart

```
Pod creation request
    ↓
[Pending] ← Scheduling failure (insufficient resources, Node Selector)
    ↓
[ContainerCreating]
    ↓
Image pull → [ErrImagePull] → [ImagePullBackOff]
    ↓
Config generation → [CreateContainerConfigError]
    ↓
Container start → [CrashLoopBackOff] (Exit Code != 0)
    ↓
[Running]
    ↓
Liveness Probe failure → restart → [CrashLoopBackOff]
```

---

#### General Debugging Order

```bash
# Step 1: Check Pod status
kubectl get pod my-pod

# Step 2: Check detailed events
kubectl describe pod my-pod

# Step 3: Check logs
kubectl logs my-pod --previous

# Step 4: Check the Pod YAML
kubectl get pod my-pod -o yaml

# Step 5: Check node status (when Pending)
kubectl describe node <node-name>

# Step 6: Check resource usage
kubectl top pod my-pod
kubectl top node

# Step 7: Run a temporary debug Pod
kubectl run debug --image=busybox -it --rm -- /bin/sh
```

#### Summary

| State | Cause | Main fix |
|------|------|----------------|
| **ImagePullBackOff** | Image download failure | Check the image tag, add imagePullSecrets |
| **CrashLoopBackOff** | Container exits immediately | Check logs, adjust env vars/resources |
| **CreateContainerConfigError** | Missing ConfigMap/Secret | Create the resource first, optional flag |
| **Pending** | Scheduling failure | Check node resources, adjust Node Selector |

Understanding these failure states lets you quickly diagnose and fix Pods that will not run in Kubernetes.

<br/>

---

<br/>

## Reference

- [← Back to EN_Kubernetes](EN_Kubernetes)
