# Kubernetes 트러블슈팅 실전 (Q31-Q35)

<br/>

## 트러블슈팅 실전 (Q31-Q35)

<br/>

### Q31. CPU Throttling 문제와 CFS Quota 최적화는?

CPU Limits를 설정하면 CFS(Completely Fair Scheduler) Quota로 제한되며, 실제 사용률이 낮아도 throttling이 발생할 수 있다.

#### 탐지:

```bash
# 컨테이너별 CPU 사용량 (throttling 자체는 아래 메트릭에서만 보인다)
kubectl top pods --containers

# PromQL 쿼리: throttling된 CFS period의 비율
rate(container_cpu_cfs_throttled_periods_total[5m]) /
rate(container_cpu_cfs_periods_total[5m]) > 0.25
```

컨테이너가 throttling으로 묶여 있던 누적 시간은 `container_cpu_cfs_throttled_seconds_total`로 확인한다.

#### 근본 원인:

CFS는 CPU Limits를 100ms 주기(period) 단위로 적용한다. `cpu: "500m"`인 컨테이너는 100ms마다 CPU를 50ms까지만 쓸 수 있다. 요청이 순간적으로 몰리는 워크로드는 이 Quota를 금방 소진하므로, 평균 사용률이 낮아도 throttling이 걸린다.

#### 해결:

**1. Limits를 제거하거나 충분히 높게 설정(Guaranteed QoS가 필요 없을 때):**

```yaml
resources:
  requests:
    cpu: "500m"
  limits:
    cpu: "2000m"   # requests보다 훨씬 높게 설정
```

**2. Requests만 설정해 스케줄링 보장은 유지(Limits 없음):**

```yaml
resources:
  requests:
    cpu: "500m"
  # Limits 없음 — Burstable QoS 클래스
```

**3. kubelet에서 CFS Quota 비활성화(비권장):**

kubelet에 `--cpu-cfs-quota=false`를 설정하면 그 노드의 모든 Pod에 CFS Quota가 적용되지 않으므로, 해당 노드에서는 CPU Limits가 효력을 잃는다.

**4. Java 애플리케이션의 JVM 튜닝:**

`-XX:ActiveProcessorCount`로 JVM이 인식하는 CPU 개수를 조정한다.

```yaml
env:
- name: JAVA_OPTS
  value: "-XX:ActiveProcessorCount=2 -XX:+UseContainerSupport"
```

#### 권장 사항:

- `requests`는 실제 평균 사용량에 맞춘다
- `limits`는 피크 사용량(spike 허용 범위)에 맞춘다
- `Guaranteed` QoS(requests == limits)는 지연에 민감한 워크로드에만 쓴다

<br/>

### Q32. DNS 해석 지연과 ndots=5 문제 해결은?

Pod의 `/etc/resolv.conf`에 `ndots:5`가 설정되어 있으면 외부 도메인도 search 도메인을 모두 거친 뒤에야 원래 이름으로 조회된다. 그래서 한 번의 조회가 여러 번의 DNS 쿼리로 늘어난다.

#### 동작 방식:

```
# Pod의 /etc/resolv.conf
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

`example.com`을 조회하면 다음 순서로 찾는다.
1. `example.com.default.svc.cluster.local`
2. `example.com.svc.cluster.local`
3. `example.com.cluster.local`
4. `example.com` (마지막 — 여기서야 해석된다)

`example.com` 하나에 쿼리가 네 번 나가고, 노드에 자체 search 도메인이 있으면 그만큼 더 늘어난다.

#### 해결:

**1. FQDN 사용(끝에 점 추가):**

```python
# 코드 예시
requests.get("http://api.example.com./v1/users")
```

**2. Pod 단위로 ndots 낮추기:**

```yaml
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"
    - name: single-request-reopen   # A/AAAA 병렬 조회의 race condition 방지
```

**3. CoreDNS autopath plugin 활성화:**

```yaml
# CoreDNS ConfigMap
data:
  Corefile: |
    .:53 {
      autopath @kubernetes
      kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods verified   # autopath에 필요
        fallthrough in-addr.arpa ip6.arpa
      }
      cache 30
    }
```

**4. NodeLocal DNSCache 배포:**

```bash
# 노드별 DNS 캐시. upstream 질의를 TCP로 보내 conntrack을 피한다
# 샘플 manifest의 placeholder를 채운 뒤 적용한다 (kube-proxy iptables 모드 기준)
curl -LO https://raw.githubusercontent.com/kubernetes/kubernetes/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml
coredns=$(kubectl get svc kube-dns -n kube-system -o jsonpath='{.spec.clusterIP}')
sed -i "s/__PILLAR__LOCAL__DNS__/169.254.20.10/g; s/__PILLAR__DNS__DOMAIN__/cluster.local/g; s/__PILLAR__DNS__SERVER__/$coredns/g" nodelocaldns.yaml
kubectl create -f nodelocaldns.yaml
```

#### 모니터링:

```promql
# CoreDNS 응답 시간
histogram_quantile(0.99, rate(coredns_dns_request_duration_seconds_bucket[5m]))

# DNS 에러 발생률
rate(coredns_dns_responses_total{rcode="SERVFAIL"}[5m])
```

<br/>

### Q33. ImagePullBackOff vs ErrImagePull 차이와 Private Registry 인증 문제는?

- **ErrImagePull**: 방금 시도한 이미지 pull이 실패한 상태
- **ImagePullBackOff**: pull이 실패한 뒤 다음 시도를 기다리는 상태(대기 시간은 10초에서 300초까지 늘어난다)

정확한 에러는 `kubectl describe pod`의 Events에서 확인한다.

#### 원인과 해결:

**1. 이미지가 존재하지 않음:**

```bash
kubectl describe pod <pod-name>
# 확인: Failed to pull image "my-image:v1.0": ... not found
```

**2. Private Registry 인증 실패:**

```bash
# docker-registry Secret 생성
kubectl create secret docker-registry regcred \
  --docker-server=<registry-url> \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>
```

```yaml
# Pod spec에서 참조
spec:
  imagePullSecrets:
  - name: regcred
```

```yaml
# ServiceAccount에 추가해 자동으로 적용
apiVersion: v1
kind: ServiceAccount
metadata:
  name: default
imagePullSecrets:
- name: regcred
```

**3. Docker Hub Rate Limit:**

```bash
# Rate limit 상태 확인
curl --head -H "Authorization: Bearer <token>" \
  https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest
```

- 해결: Docker Hub 계정으로 인증하거나 Harbor 같은 Registry Mirror를 구축한다

**4. 네트워크 문제:**

```bash
# Pod 안에서 DNS 해석 확인
kubectl run debug --image=busybox --rm -it -- nslookup <registry-url>

# 노드 네트워크 연결 확인
kubectl debug node/<node-name> -it --image=ubuntu
```

**5. 로컬 이미지 사용(IfNotPresent):**

```yaml
spec:
  containers:
  - name: app
    image: my-app:v1.0
    imagePullPolicy: IfNotPresent   # 로컬 캐시가 있으면 사용
```

<br/>

### Q34. Node NotReady 상태의 원인 분석과 복구 절차는?

#### 주요 원인:

1. kubelet 중지/crash
2. 네트워크 파티션
3. 디스크/메모리 부족
4. CNI plugin 문제
5. 인증서 만료

#### 진단 절차:

```bash
# 1단계: Node Condition 확인
kubectl describe node <node-name>
# 확인 항목: DiskPressure, MemoryPressure, PIDPressure, NetworkUnavailable

# 2단계: 노드에 SSH 접속 후 kubelet 확인
systemctl status kubelet
journalctl -u kubelet -f --since "10 minutes ago"

# 3단계: 리소스 사용량 확인
df -h        # 디스크 사용량
free -m      # 메모리 사용량
df -i        # inode 사용량 (놓치기 쉽다)

# 4단계: CNI 확인
kubectl get pods -n kube-system | grep -E "calico|flannel|cilium"
systemctl status containerd
```

#### 자주 보이는 에러 패턴과 해결:

**kubelet이 시작되지 않을 때:**

```bash
# 인증서 문제: kubeadm이 관리하는 인증서의 만료일 확인
kubeadm certs check-expiration
# kubelet 클라이언트 인증서 (kubeadm이 갱신하지 않고 kubelet이 직접 rotation)
openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -enddate

# 해결 (모든 control-plane 노드에서 실행): 갱신한 뒤 control-plane static Pod를 재시작
kubeadm certs renew all
for c in kube-apiserver kube-controller-manager kube-scheduler etcd; do
  mv /etc/kubernetes/manifests/$c.yaml /tmp/ && sleep 20   # kubelet이 Pod를 종료 (fileCheckFrequency, 20초)
  mv /tmp/$c.yaml /etc/kubernetes/manifests/ && sleep 20   # kubelet이 새 인증서로 Pod를 다시 생성
done
kubeadm certs check-expiration

# 갱신된 admin.conf로 kubeconfig 교체
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**디스크 압박(Disk pressure):**

```bash
# 컨테이너 이미지 정리
crictl rmi --prune

# 사용하지 않는 Docker 이미지 삭제 (Docker 런타임 노드 전용, containerd 노드는 위의 crictl 사용)
docker system prune -af

# 로그 파일 정리
find /var/log -name "*.log" -mtime +7 -delete
journalctl --vacuum-size=500M
```

**CNI 문제:**

```bash
# 문제 노드의 CNI 설정 확인
ls -l /etc/cni/net.d/
cat /etc/cni/net.d/10-calico.conflist

# 해당 노드의 CNI Pod만 재시작
kubectl -n kube-system delete pod -l k8s-app=calico-node --field-selector spec.nodeName=<node-name>

# 최후 수단(해당 노드에서만): 손상된 conflist를 지우면 재시작된 CNI Pod가 다시 생성한다
rm /etc/cni/net.d/10-calico.conflist
kubectl -n kube-system delete pod -l k8s-app=calico-node --field-selector spec.nodeName=<node-name>
```

#### 복구 절차:

1. `systemctl restart kubelet`으로 재시작을 시도한다
2. 디스크 공간을 정리한다(`crictl rmi --prune`, `journalctl --vacuum-size`, 오래된 로그만 선별 삭제)
3. 해당 노드의 CNI Pod를 재시작한다
4. 그래도 복구되지 않으면 노드를 교체한다

**Pod 재스케줄링**: `node.kubernetes.io/not-ready`·`unreachable` taint의 기본 toleration(`tolerationSeconds: 300`, 5분)이 지나면 Pod가 축출되어 다른 노드로 재스케줄된다.

<br/>

### Q35. Persistent Volume이 Terminating 상태에서 멈춘 경우 해결 방법은?

PV/PVC가 Terminating 상태에서 멈추는 것은 대개 Finalizer 때문이다. Finalizer는 리소스 삭제 전 정리 작업을 보장한다.

#### 진단:

```bash
# PVC finalizer 확인
kubectl get pvc <pvc-name> -o jsonpath='{.metadata.finalizers}'
# 출력: ["kubernetes.io/pvc-protection"]

# PV finalizer 확인
kubectl get pv <pv-name> -o jsonpath='{.metadata.finalizers}'
# 출력: ["kubernetes.io/pv-protection"]
```

#### 해결:

PVC를 사용 중인 Pod가 있으면 먼저 삭제하고, `kubectl describe pvc <pvc-name>`의 `Used By`가 비었는지 확인한다. Pod가 사라지면 `kubernetes.io/pvc-protection` finalizer가 스스로 풀려 대개 삭제가 끝난다. finalizer를 null로 patch하는 것은 정리 작업을 건너뛰는 최후 수단이므로, 실제 볼륨 상태를 확인한 뒤에만 쓴다.

```bash
# 1. PVC를 사용 중인 Pod 확인
kubectl get pods --all-namespaces -o json | \
  jq '.items[] | select(.spec.volumes[]?.persistentVolumeClaim.claimName=="<pvc-name>") | .metadata.name'

# 2. Pod가 있으면 먼저 삭제
kubectl delete pod <pod-name>

# 3. 최후 수단(Pod가 사라진 뒤에도 멈춰 있을 때만): PVC finalizer 제거
kubectl patch pvc <pvc-name> -p '{"metadata":{"finalizers":null}}'

# 4. 최후 수단: PV finalizer 제거
kubectl patch pv <pv-name> -p '{"metadata":{"finalizers":null}}'
```

#### AWS EBS 관련 처리:

AWS EBS는 볼륨이 실제로 detach되지 않아 삭제가 멈출 수 있다. 이때는 AWS Console이나 CLI로 직접 detach한다.

```bash
# 볼륨의 attach 상태 확인
aws ec2 describe-volumes --volume-ids <volume-id>

# 아직 attach되어 있으면 강제 detach
aws ec2 detach-volume --volume-id <volume-id> --force
```

#### Reclaim Policy 고려사항:

| Policy | PVC 삭제 후 동작 |
|---|---|
| Delete | PV와 실제 스토리지가 자동으로 삭제된다 |
| Retain | PV가 Released 상태로 남는다 — 수동 정리 필요 |
| Recycle | (Deprecated) 데이터를 지우고 다시 쓸 수 있게 만든다 |

```bash
# Retain 정책의 PV 재사용
kubectl patch pv <pv-name> -p '{"spec":{"claimRef":null}}'
```

#### WaitForFirstConsumer:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
volumeBindingMode: WaitForFirstConsumer  # Pod가 스케줄될 때까지 PVC는 Pending
```

이 모드에서는 Pod 없이 PVC만 만들면 PVC가 Pending 상태로 남는다(정상 동작).

> **💡 용어 설명**: 
> - 트러블슈팅 관련 용어: CPU Throttling, CFS Quota, ndots, CoreDNS, ImagePullBackOff, Node NotReady, Finalizer 등
> - 상세한 설명은 **[주요 용어 통합 정리 > 문제 해결](KR_쿠버네티스#문제-해결)** 섹션을 참고하세요.

<br/>

---

<br/>

## Pod 장애 상태 종합 정리

<br/>

### Pod 장애 상태(ImagePullBackOff, ErrImagePull, CrashLoopBackOff, CreateContainerConfigError, Pending)의 원인과 해결 방법

**질문**: Kubernetes에서 Pod가 실행되지 않는 주요 장애 상태인 ImagePullBackOff, ErrImagePull, CrashLoopBackOff, CreateContainerConfigError, Pending의 원인과 동작 방식, 그리고 트러블슈팅 방법을 설명하세요.

**답변**:

#### Pod 라이프사이클과 장애 상태

Pod는 생성 후 다음과 같은 단계를 거친다:

```
Pending → ContainerCreating → Running → Succeeded/Failed
   ↓           ↓                  ↓
에러 상태들 발생 가능
```

주요 장애 상태는 kubelet이 컨테이너를 시작하는 과정에서 발생한다.

---

#### 1. ImagePullBackOff / ErrImagePull

**원인**: 컨테이너 이미지를 레지스트리에서 다운로드하지 못할 때 발생

**발생 시나리오**:
- 이미지가 존재하지 않음 (잘못된 이미지 이름/태그)
- Private Registry 인증 실패
- 네트워크 문제로 레지스트리 접근 불가
- 레지스트리 Rate Limit 초과 (DockerHub 무료 계정)

**동작 방식**:
```
1. kubelet이 CRI에 이미지 Pull 요청
2. CRI가 레지스트리에 이미지 요청
3. 실패 시 ErrImagePull 상태
4. kubelet이 재시도 (exponential backoff)
5. 계속 실패 시 ImagePullBackOff 상태로 전환
6. 재시도 간격: 10s → 20s → 40s → 80s → 160s (최대 5분)
```

**트러블슈팅**:

```bash
# 1. Pod 상태 확인
kubectl describe pod my-pod
# Events 섹션에서 에러 메시지 확인:
# "Failed to pull image "nginx:invalidtag": rpc error: code = NotFound"

# 2. 이미지 이름/태그 확인
kubectl get pod my-pod -o jsonpath='{.spec.containers[*].image}'

# 3. ImagePullSecrets 확인 (Private Registry)
kubectl get pod my-pod -o jsonpath='{.spec.imagePullSecrets}'

# 4. Secret 확인
kubectl get secret my-registry-secret -o yaml

# 5. 직접 이미지 Pull 테스트 (노드에서)
# 해당 노드에 SSH 접속 후
sudo crictl pull docker.io/library/nginx:latest
```

**해결 방법**:

```yaml
# 방법 1: 올바른 이미지 태그 지정
spec:
  containers:
  - name: app
    image: nginx:1.21  # 존재하는 태그 사용

---
# 방법 2: Private Registry 인증 (Secret 생성)
kubectl create secret docker-registry my-registry-secret \
  --docker-server=gcr.io \
  --docker-username=_json_key \
  --docker-password="$(cat key.json)" \
  --docker-email=user@example.com

# Pod에 Secret 연결
spec:
  imagePullSecrets:
  - name: my-registry-secret
  containers:
  - name: app
    image: gcr.io/my-project/my-app:v1.0

---
# 방법 3: imagePullPolicy 조정
spec:
  containers:
  - name: app
    image: nginx:latest
    imagePullPolicy: IfNotPresent  # 로컬에 있으면 Pull 안함
    # Always (기본값 for :latest)
    # Never (항상 로컬 이미지 사용)
```

---

#### 2. CrashLoopBackOff

**원인**: 컨테이너가 시작 후 즉시 종료되어 계속 재시작되는 상태

**발생 시나리오**:
- 애플리케이션 코드 에러 (Panic, Segmentation Fault)
- 설정 파일 오류
- 필요한 환경 변수 누락
- Liveness Probe 실패
- 권한 문제 (non-root 사용자로 실행 시)
- 리소스 부족 (OOMKilled)

**동작 방식**:
```
1. kubelet이 컨테이너 시작
2. 컨테이너 프로세스가 Exit Code와 함께 종료
3. kubelet이 재시작 시도 (restartPolicy: Always 기본값)
4. 실패 시 재시작 대기 시간 증가 (exponential backoff)
5. 대기 시간: 10s → 20s → 40s → 80s → 160s (최대 5분)
6. CrashLoopBackOff 상태 표시
```

**트러블슈팅**:

```bash
# 1. Pod 상태 및 재시작 횟수 확인
kubectl get pod my-pod
# NAME      READY   STATUS             RESTARTS   AGE
# my-pod    0/1     CrashLoopBackOff   5          3m

# 2. Pod 이벤트 확인
kubectl describe pod my-pod
# Events:
# Back-off restarting failed container

# 3. 로그 확인 (현재 컨테이너)
kubectl logs my-pod

# 4. 이전 컨테이너 로그 확인 (재시작 전)
kubectl logs my-pod --previous

# 5. 모든 컨테이너 로그 (Multi-container Pod)
kubectl logs my-pod --all-containers=true

# 6. Exit Code 확인
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
# Exit Code 의미:
# 0: 정상 종료
# 1: 일반 에러
# 137: SIGKILL (OOM이면 reason이 OOMKilled. Error이면 유예 시간 초과 등 다른 원인을 먼저 본다)
# 139: Segmentation Fault
# 143: SIGTERM

# 7. 리소스 사용량 확인
kubectl top pod my-pod

# 8. OOMKilled 확인
kubectl describe pod my-pod | grep -i oom
```

**해결 방법**:

```yaml
# 방법 1: 환경 변수 설정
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
# 방법 2: 리소스 제한 조정 (OOMKilled 방지)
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
# 방법 3: Liveness Probe 조정
spec:
  containers:
  - name: app
    image: myapp:v1.0
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 30  # 시작 시간 여유
      periodSeconds: 10
      failureThreshold: 3

---
# 방법 4: 디버깅 모드로 실행 (Command Override)
spec:
  containers:
  - name: app
    image: myapp:v1.0
    command: ["/bin/sh"]
    args: ["-c", "sleep 3600"]  # 1시간 대기 (디버깅용)
```

---

#### 3. CreateContainerConfigError

**원인**: 컨테이너 설정 생성 중 오류 발생

**발생 시나리오**:
- ConfigMap이나 Secret이 존재하지 않음
- Volume Mount의 `subPath`를 준비하지 못함
- 잘못된 환경 변수 참조

**동작 방식**:
```
1. kubelet이 Pod Spec을 읽음
2. ConfigMap/Secret 참조 확인
3. 리소스가 없으면 CreateContainerConfigError
4. kubelet이 주기적으로 재시도 (리소스 생성 대기)
```

**트러블슈팅**:

```bash
# 1. Pod 상태 확인
kubectl describe pod my-pod
# Events:
# Error: configmap "app-config" not found

# 2. ConfigMap 존재 확인
kubectl get configmap app-config

# 3. Secret 존재 확인
kubectl get secret app-secret

# 4. Volume 설정 확인
kubectl get pod my-pod -o yaml | grep -A 10 volumes
```

**해결 방법**:

```yaml
# 방법 1: ConfigMap 먼저 생성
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
# 방법 2: optional 플래그 사용 (없어도 Pod 실행)
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: app-config
        optional: true  # ConfigMap 없어도 시작

---
# 방법 3: 올바른 Volume Mount
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf  # ConfigMap의 특정 키만 마운트
  volumes:
  - name: config-volume
    configMap:
      name: nginx-config
```

---

#### 4. Pending 상태

**원인**: Pod가 스케줄링되지 못하는 상태

**발생 시나리오**:
- 리소스 부족 (노드의 CPU/Memory 부족)
- PVC가 Bound되지 않음
- Node Selector/Affinity 조건 불만족
- Taints/Tolerations 불일치

**트러블슈팅**:

```bash
# 1. 스케줄링 실패 원인 확인
kubectl describe pod my-pod
# Events:
# 0/3 nodes are available: insufficient cpu.

# 2. 노드 리소스 확인
kubectl top nodes
kubectl describe nodes

# 3. PVC 상태 확인
kubectl get pvc
# STATUS가 Pending이면 PV 부족

# 4. Node Selector 확인
kubectl get pod my-pod -o jsonpath='{.spec.nodeSelector}'
```

**해결 방법**:

```yaml
# 방법 1: 리소스 요청 감소
spec:
  containers:
  - name: app
    resources:
      requests:
        cpu: "100m"  # 1000m → 100m 감소
        memory: "128Mi"

---
# 방법 2: 노드 추가 (클러스터 확장)
# EKS Autoscaling 활성화 또는 수동 노드 추가

---
# 방법 3: PV 프로비저닝
# StorageClass의 provisioner 확인 후 PV 자동 생성 대기
kubectl get storageclass
```

---

#### 장애 상태 흐름도

```
Pod 생성 요청
    ↓
[Pending] ← 스케줄링 실패 (리소스 부족, Node Selector)
    ↓
[ContainerCreating]
    ↓
이미지 Pull → [ErrImagePull] → [ImagePullBackOff]
    ↓
Config 생성 → [CreateContainerConfigError]
    ↓
컨테이너 시작 → [CrashLoopBackOff] (Exit Code != 0)
    ↓
[Running]
    ↓
Liveness Probe 실패 → 재시작 → [CrashLoopBackOff]
```

---

#### 일반적인 디버깅 순서

```bash
# 1단계: Pod 상태 확인
kubectl get pod my-pod

# 2단계: 상세 이벤트 확인
kubectl describe pod my-pod

# 3단계: 로그 확인
kubectl logs my-pod --previous

# 4단계: Pod YAML 확인
kubectl get pod my-pod -o yaml

# 5단계: 노드 상태 확인 (Pending 시)
kubectl describe node <node-name>

# 6단계: 리소스 사용량 확인
kubectl top pod my-pod
kubectl top node

# 7단계: 임시 디버깅 Pod 실행
kubectl run debug --image=busybox -it --rm -- /bin/sh
```

#### 요약

| 상태 | 원인 | 주요 해결 방법 |
|------|------|----------------|
| **ImagePullBackOff** | 이미지 다운로드 실패 | 이미지 태그 확인, imagePullSecrets 추가 |
| **CrashLoopBackOff** | 컨테이너 즉시 종료 | 로그 확인, 환경 변수/리소스 조정 |
| **CreateContainerConfigError** | ConfigMap/Secret 없음 | 리소스 먼저 생성, optional 플래그 |
| **Pending** | 스케줄링 실패 | 노드 리소스 확인, Node Selector 조정 |

이러한 장애 상태들을 이해하면 Kubernetes에서 Pod가 실행되지 않는 문제를 빠르게 진단하고 해결할 수 있다.

<br/>

---

<br/>

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
