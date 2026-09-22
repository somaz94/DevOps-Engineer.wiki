# Kubernetes 트러블슈팅 실전 (Q31-Q35)

## 트러블슈팅 실전 (Q31-Q35)

<br/>

### Q31. CPU Throttling 문제와 CFS Quota 최적화는?
- CPU Limits 설정 시 CFS(Completely Fair Scheduler) Quota로 제한되며, 실제 사용률이 낮아도 throttling이 발생할 수 있다. 
- `container_cpu_cfs_throttled_seconds_total` 메트릭으로 감지한다. 

#### 해결: 
- ① Limits를 제거하거나 충분히 높게 설정(Guaranteed QoS 필요 없으면)
- ② CPU Requests만 설정하여 스케줄링 보장
- ③ `--cpu-cfs-quota=false`로 Quota 비활성화(비권장). 
- Java 애플리케이션은 `-XX:ActiveProcessorCount`로 JVM이 인식하는 CPU 개수를 조정한다. Requests는 실제 평균 사용량, Limits는 spike 허용 범위로 설정한다.

<br/>

### Q32. DNS 해석 지연과 ndots=5 문제 해결은?
- Pod의 /etc/resolv.conf에 ndots:5 설정으로 인해 최대 6번의 DNS 쿼리가 발생한다. 
- example.com 조회 시 example.com.ns.svc.cluster.local → example.com.svc.cluster.local → example.com.cluster.local → example.com 순서로 조회한다(노드의 search 도메인이 있으면 그만큼 더 늘어난다). 

#### 해결: 
- ① FQDN 사용(예: api.example.com.)
- ② dnsConfig로 ndots:2 설정
- ③ CoreDNS autopath plugin 활성화
- ④ NodeLocal DNSCache 사용(노드별 DNS 캐시, upstream 질의를 TCP로 전환해 conntrack 회피). 
- `coredns_dns_request_duration_seconds` 메트릭으로 응답 시간을 모니터링한다.

<br/>

### Q33. ImagePullBackOff vs ErrImagePull 차이와 Private Registry 인증 문제는?
ErrImagePull은 첫 번째 이미지 pull 실패, ImagePullBackOff는 재시도 중 백오프 상태다. 

#### 원인: 
- ① 이미지 존재 안 함
- ② Private Registry 인증 실패
- ③ Rate Limit(Docker Hub)
- ④ 네트워크 문제. 

#### 해결: 
- ① imagePullSecrets로 Registry 인증(docker-registry Secret 생성)
- ② ServiceAccount에 imagePullSecrets 추가하여 자동 적용
- ③ imagePullPolicy를 IfNotPresent로 변경하여 로컬 이미지 우선 사용
- ④ Registry Mirror 또는 Harbor 구축. 
- kubectl describe pod로 정확한 에러를 확인한다.

<br/>

### Q34. Node NotReady 상태의 원인 분석과 복구 절차는?

#### Node NotReady 원인: 
- ① kubelet 중지/crash
- ② 네트워크 파티션
- ③ 디스크/메모리 부족
- ④ CNI 문제. 

#### 진단: 
- ① kubectl describe node로 Condition 확인(DiskPressure, MemoryPressure, PIDPressure) → 
- ② 노드 SSH 접속 후 systemctl status kubelet → 
- ③ journalctl -u kubelet로 로그 확인 → 
- ④ df -h, free -m로 리소스 확인. 

#### 복구: 
- ① systemctl restart kubelet
- ② 디스크 정리(`crictl rmi --prune`, `journalctl --vacuum-size`, 오래된 로그만 선별 삭제)
- ③ CNI Pod 재시작
- ④ 복구 안 되면 노드 교체. 
- Pod는 `node.kubernetes.io/not-ready`·`unreachable` taint의 기본 toleration(`tolerationSeconds: 300`, 5분)이 지나면 축출되어 다른 노드로 재스케줄된다.

<br/>

### Q35. Persistent Volume이 Terminating 상태에서 멈춘 경우 해결 방법은?
PV/PVC가 Terminating 상태에서 멈추는 것은 대개 Finalizer 때문이다. Finalizer는 리소스 삭제 전 정리 작업을 보장한다. 

#### 해결: 
- ① 사용 중인 Pod가 있으면 먼저 삭제하고, `kubectl describe pvc <pvc-name>`의 `Used By`가 비었는지 확인한다. Pod가 사라지면 `kubernetes.io/pvc-protection` finalizer가 스스로 풀려 대개 삭제가 끝난다.
- ② 그래도 남으면 최후 수단으로 finalizer를 null로 patch한다. 정리 작업을 건너뛰는 것이므로 실제 볼륨 상태를 확인한 뒤에만 쓴다.
  - `kubectl patch pvc <pvc-name> -p '{"metadata":{"finalizers":null}}'`
  - `kubectl patch pv <pv-name> -p '{"metadata":{"finalizers":null}}'`

AWS EBS의 경우 Volume이 실제로 detach되지 않아 멈출 수 있으므로, AWS Console에서 수동 detach한다. 

Reclaim Policy가 Retain이면 PVC 삭제 후 PV가 Released 상태로 남으므로 수동 정리가 필요하다. 

`volumeBindingMode: WaitForFirstConsumer`에서는 Pod 없이 PVC만 만들면 PVC가 Pending 상태로 남는다(정상 동작).

> **💡 용어 설명**: 
> - 트러블슈팅 관련 용어: CPU Throttling, CFS Quota, ndots, CoreDNS, ImagePullBackOff, Node NotReady, Finalizer 등
> - 상세한 설명은 **[주요 용어 통합 정리 > 문제 해결](KR_쿠버네티스#문제-해결)** 섹션을 참고하세요.
---

## Pod 장애 상태 종합 정리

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
# 137: SIGKILL (OOMKilled)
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
- Volume Mount 경로 오류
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

---

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
