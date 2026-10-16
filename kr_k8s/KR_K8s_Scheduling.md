# Kubernetes 고급 스케줄링 (Q46-Q50)

<br/>

## 고급 스케줄링 (46~50번)

<br/>

### Q46. Pod Priority와 Preemption의 실무 적용 전략은?

Pod Priority는 Pod의 스케줄링 순서와, 리소스가 부족할 때 어떤 Pod를 선점(축출)할지를 결정한다.

#### PriorityClass 정의:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "Critical system pods"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 1000
globalDefault: false
preemptionPolicy: Never   # 선점 비활성화
description: "Batch jobs"
```

#### 우선순위 전략:

| 클래스 | 값 | 용도 |
|---|---|---|
| system-critical | 100,000,000 | kube-system 컴포넌트 |
| production-high | 1,000,000 | 핵심 서비스 |
| production-normal | 100,000 | 일반 서비스 |
| best-effort | 0 | 배치 작업 |

#### Pod 설정:

```yaml
apiVersion: v1
kind: Pod
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: my-app
```

#### Preemption 동작:

- 높은 우선순위 Pod는 낮은 우선순위 Pod를 축출하고 스케줄된다.
- Preemption은 PodDisruptionBudget(PDB)을 가능한 한 존중하지만, 다른 후보가 없으면 PDB를 위반하고 축출할 수 있다.
- `preemptionPolicy: Never`를 사용하면 스케줄링 우선순위는 유지하면서 다른 Pod를 선점하지 않도록 막을 수 있다.

#### 실무 고려사항:

- ResourceQuota와 조합하여 공정성을 높인다
- 축출 이벤트를 모니터링하여 우선순위 오설정을 감지한다
- 배치 작업에는 `preemptionPolicy: Never`를 설정하여 서비스 중단을 방지한다

<br/>

### Q47. Topology Spread Constraints vs Pod Anti-Affinity 선택 기준은?

두 메커니즘 모두 Pod 분산을 제어하지만 접근 방식이 다르다.

#### Pod Anti-Affinity:

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:  # 하드 제약
    - labelSelector:
        matchLabels:
          app: database
      topologyKey: kubernetes.io/hostname
    preferredDuringSchedulingIgnoredDuringExecution:  # 소프트 제약
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchLabels:
            app: web
        topologyKey: topology.kubernetes.io/zone
```

- 이분법적(배치 가능/불가능)
- 특정 Pod 간 엄격한 분리
- 활용 사례: DB Primary/Replica가 같은 노드에 배치되면 안 되는 경우

#### Topology Spread Constraints:

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule   # 또는 ScheduleAnyway
  labelSelector:
    matchLabels:
      app: web
- maxSkew: 2
  topologyKey: kubernetes.io/hostname
  whenUnsatisfiable: ScheduleAnyway
  labelSelector:
    matchLabels:
      app: web
```

- Pod를 토폴로지 도메인(노드/AZ/리전)에 균등하게 분산
- `maxSkew`: 도메인 간 허용되는 최대 불균형
- `whenUnsatisfiable: DoNotSchedule` = 하드 제약, `ScheduleAnyway` = 소프트 제약

#### 선택 가이드:

| 시나리오 | 권장 사항 |
|---|---|
| DB Primary/Replica를 서로 다른 노드에 배치 | Pod Anti-Affinity (required) |
| Stateless 앱을 균등하게 분산 | Topology Spread Constraints |
| 멀티 AZ 고가용성 | Topology Spread with maxSkew=1 |
| 최선 노력(best effort) 분산 | Topology Spread with ScheduleAnyway |

<br/>

### Q48. Node의 Taint Effect(NoSchedule/PreferNoSchedule/NoExecute) 차이와 활용은?

Taint는 노드에 설정하여 특정 Pod만 스케줄되도록 제한한다.

#### Effect 종류:

**NoSchedule:**

```bash
# GPU 노드에 Taint 설정
kubectl taint nodes gpu-node nvidia.com/gpu=true:NoSchedule
```

- Toleration 없는 Pod는 스케줄되지 않음
- 기존 Pod는 영향 없음
- 활용 사례: 특정 하드웨어 노드에 신규 워크로드가 올라오지 않도록 제한

**PreferNoSchedule:**

```bash
kubectl taint nodes node-1 spot-instance=true:PreferNoSchedule
```

- 가능하면 스케줄하지 않지만 리소스 부족 시 허용
- 우선순위가 낮은 워크로드를 위한 소프트 제약

**NoExecute:**

```bash
# 유지보수 모드 — 기존 Pod 축출
kubectl taint nodes node-1 maintenance=true:NoExecute

# 유예 시간 설정
kubectl taint nodes node-1 maintenance=true:NoExecute
```

- Toleration이 없는 기존 Pod를 즉시 축출
- `tolerationSeconds`로 축출 전 유예 시간 부여 가능
- 활용 사례: 노드 유지보수, 노드 장애

#### Toleration 설정:

```yaml
tolerations:
# 정확히 일치
- key: "nvidia.com/gpu"
  operator: "Equal"
  value: "true"
  effect: "NoSchedule"

# 모든 값 허용
- key: "spot-instance"
  operator: "Exists"
  effect: "PreferNoSchedule"

# 유예 시간과 함께 허용
- key: "node.kubernetes.io/not-ready"
  operator: "Exists"
  effect: "NoExecute"
  tolerationSeconds: 300
```

#### 실무 활용:

| 시나리오 | Taint Effect |
|---|---|
| Spot/Preemptible 인스턴스 | NoSchedule |
| 장애/유지보수 노드 | NoExecute |
| 특수 하드웨어 (GPU/ARM) | NoSchedule + Toleration |
| 점진적 마이그레이션 | PreferNoSchedule |

<br/>

### Q49. Scheduler Profile과 Multiple Schedulers 활용 시나리오는?

Kubernetes는 기본 스케줄러 외에 커스텀 스케줄러를 추가할 수 있다.

#### Scheduler Profile:

하나의 스케줄러 인스턴스가 여러 프로파일을 제공할 수 있으며, 각 프로파일은 플러그인 조합으로 다른 스케줄링 로직을 가진다.

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
  plugins:
    score:
      enabled:
      - name: NodeResourcesFit
      - name: PodTopologySpread
- schedulerName: no-scoring-scheduler
  plugins:
    score:
      disabled:
      - name: '*'   # 모든 스코어링 생략 — first-fit 전략
- schedulerName: gpu-scheduler
  plugins:
    filter:
      enabled:
      - name: NodeResourcesFit
    score:
      enabled:
      - name: NodeResourcesFit
  pluginConfig:
  - name: NodeResourcesFit
    args:
      scoringStrategy:
        type: MostAllocated   # GPU 노드용 빈패킹
```

#### Multiple Schedulers:

```yaml
# 커스텀 스케줄러 배포
apiVersion: apps/v1
kind: Deployment
metadata:
  name: custom-scheduler
spec:
  template:
    spec:
      containers:
      - name: custom-scheduler
        image: my-custom-scheduler:v1.0
        command:
        - /usr/local/bin/kube-scheduler
        - --config=/etc/kubernetes/custom-scheduler-config.yaml
```

```yaml
# 커스텀 스케줄러를 사용하는 Pod
apiVersion: v1
kind: Pod
spec:
  schedulerName: custom-scheduler
  containers:
  - name: app
    image: my-app
```

#### 주요 커스텀 스케줄러:

| 스케줄러 | 용도 |
|---|---|
| Volcano | 배치 작업(AI/ML), Gang scheduling |
| Yunikorn | 멀티테넌시, 공정한 리소스 공유 |
| 기본 스케줄러 프로파일 | 워크로드 유형별 다른 전략 |

**권장 사항**: 대부분의 워크로드는 기본 스케줄러로 처리하고, 특수 요구사항이 있을 때만 커스텀 스케줄러를 사용한다.

<br/>

### Q50. Large Scale 클러스터(1000+ 노드)에서의 성능 튜닝 포인트는?

대규모 클러스터는 API Server, etcd, Scheduler에서 병목이 생기기 쉽다.

#### API Server 튜닝:

```yaml
# kube-apiserver flags
--max-requests-inflight=800          # 기본값 400
--max-mutating-requests-inflight=400 # 기본값 200
--request-timeout=60s
--watch-cache-sizes=node#1000,pod#5000
```

```yaml
# API Priority and Fairness (APF)
apiVersion: flowcontrol.apiserver.k8s.io/v1
kind: PriorityLevelConfiguration
metadata:
  name: workload-high
spec:
  type: Limited
  limited:
    nominalConcurrencyShares: 30
    limitResponse:
      type: Queue
      queuing:
        queues: 64
        handSize: 6
        queueLengthLimit: 50
```

#### etcd 튜닝:

```yaml
# etcd startup flags
--quota-backend-bytes=8589934592      # 8GB
--auto-compaction-retention=1         # 1시간마다 Compaction
--auto-compaction-mode=periodic
--snapshot-count=10000
--heartbeat-interval=100              # ms
--election-timeout=1000               # ms
```

- **SSD 필수**: etcd는 I/O 집약적이다
- **전용 서버**: etcd를 다른 컴포넌트와 분리
- **5노드 클러스터**: 3노드보다 높은 가용성

#### Scheduler 튜닝:

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
clientConnection:
  qps: 100      # 기본값 50
  burst: 200    # 기본값 100
percentageOfNodesToScore: 50  # 기본값은 노드 수에 따라 자동 조정(1000노드≈42%)되므로, 낮춰야 스코어링 비용이 준다
```

#### kube-proxy 튜닝:

```yaml
# IPVS 모드 사용
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: ipvs
ipvs:
  scheduler: rr
  syncPeriod: 30s
  minSyncPeriod: 2s
```

#### 추가 최적화:

```yaml
# CoreDNS 캐시 및 replicas 증가
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
      cache 300      # TTL 증가 (기본값 30s)
      # ...
    }
```

```bash
# CoreDNS 스케일링
kubectl scale deployment coredns -n kube-system --replicas=5
```

#### 모니터링할 핵심 메트릭:

```promql
# API Server 지연시간
histogram_quantile(0.99, sum by (le) (rate(apiserver_request_duration_seconds_bucket[5m])))

# etcd 디스크 성능
histogram_quantile(0.99, sum by (le) (rate(etcd_disk_backend_commit_duration_seconds_bucket[5m])))

# Scheduler 지연시간
histogram_quantile(0.99, sum by (le) (rate(scheduler_binding_duration_seconds_bucket[5m])))

# kube-proxy 동기화 지연시간
histogram_quantile(0.99, sum by (le) (rate(kubeproxy_sync_proxy_rules_duration_seconds_bucket[5m])))
```

> **💡 용어 설명**: 
> - 고급 스케줄링 관련 용어들(PriorityClass, Preemption, Topology Spread Constraints, Taint, Toleration, Scheduler Profile 등)에 대한
> - 상세한 설명은 **[주요 용어 통합 정리 > 스케줄링 & 리소스 관리](KR_쿠버네티스#스케줄링--리소스-관리)** 섹션을 참고하세요.

<br/>

---

<br/>

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
