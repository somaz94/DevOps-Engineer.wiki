# Kubernetes 모니터링 & 관측성 (Q41-Q45)

<br/>

## 모니터링 & 관측성 (41~45번)

<br/>

### Q41. Prometheus의 Service Discovery와 relabel_configs 활용은?

Prometheus는 Kubernetes Service Discovery를 통해 동적으로 타겟을 발견한다.

#### 주요 SD 메커니즘:

- **kubernetes_sd_configs**: Pod, Service, Endpoint, Node, Ingress를 자동으로 발견한다.
- **relabel_configs**: 메트릭 수집 전 레이블을 변환하거나 필터링한다.

#### 실무 패턴:

```yaml
scrape_configs:
- job_name: 'kubernetes-pods'
  kubernetes_sd_configs:
  - role: pod
  relabel_configs:
  # prometheus.io/scrape: "true" annotation이 있는 Pod만 스크래핑
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: true
  # annotation에 지정된 커스텀 메트릭 경로 사용
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
    regex: (.+)
  # annotation에 지정된 커스텀 포트 사용
  - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
    action: replace
    regex: ([^:]+)(?::\d+)?;(\d+)
    replacement: $1:$2
    target_label: __address__
  # namespace 레이블 추가
  - source_labels: [__meta_kubernetes_namespace]
    action: replace
    target_label: kubernetes_namespace
```

**모범 사례:**

- `action: drop`으로 불필요한 메트릭을 제거하여 카디널리티를 감소시킨다
- Pod annotation을 기반으로 자동 스크래핑한다
- 네임스페이스별 필터링으로 멀티 테넌시를 지원한다
- `metric_relabel_configs`로 수집 후 고카디널리티 레이블을 제거한다

<br/>

### Q42. Distributed Tracing에서 OpenTelemetry Collector의 역할과 구성은?

OpenTelemetry Collector는 traces, metrics, logs를 수집/처리/전송하는 벤더 중립 에이전트다.

#### 주요 구성:

- **Receivers**: OTLP, Jaeger, Zipkin 프로토콜을 수신한다
- **Processors**: 배치 처리, 속성(attribute) 보강, 샘플링을 담당한다
- **Exporters**: Jaeger, Tempo, Datadog, Elastic APM으로 전송한다

#### 구성 예제:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
  attributes:
    actions:
    - key: environment
      value: production
      action: insert
  tail_sampling:
    decision_wait: 10s
    policies:
    - name: errors-policy
      type: status_code
      status_code: {status_codes: [ERROR]}
    - name: slow-traces-policy
      type: latency
      latency: {threshold_ms: 500}

exporters:
  otlp/jaeger:
    endpoint: jaeger-collector:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:8889

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, tail_sampling]
      exporters: [otlp/jaeger]
    metrics:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [prometheus]
```

#### 배포 패턴:

- **Agent (DaemonSet)**: 각 노드에 배포 — 애플리케이션 → Agent → Collector
- **Gateway (Deployment)**: 중앙 집중식 배포 — 여러 Agent → Gateway → Backend

#### 샘플링 전략:

- **Head-based sampling**: 트레이스 시작 시점에 결정 (전체 트래픽을 줄이지만 중요한 트레이스를 놓칠 수 있음)
- **Tail-based sampling**: 트레이스 완료 후 결정 (에러/느린 트레이스를 포착하지만 메모리 사용량이 높음)

**Context Propagation**: W3C Trace Context 표준을 사용하여 서비스 간 추적을 연결한다.

<br/>

#### 심화 — Span Metrics & Service Graph (Connectors):

Collector는 트레이스를 전달하는 것을 넘어, connector로 **span 스트림에서 메트릭을 직접 생성**할 수 있다 — 애플리케이션 코드에 카운터를 넣을 필요가 없다:

- **`spanmetrics` connector**: 서비스/오퍼레이션별 RED 메트릭(rate, errors, duration 히스토그램)을 생성해 `prometheusremotewrite`로 Prometheus에 전송한다.
- **`servicegraph` connector**: client/server span 쌍에서 서비스 의존성 토폴로지를 추론한다(엣지별 에러율·지연 포함).
- **`forward` connector**: 전체 span 스트림을 두 번째 파이프라인으로 분기해, 메트릭 생성과 샘플링된 트레이스 저장을 독립적으로 돌린다.

**핵심 순서 — span metrics는 tail sampling *이전*에 100% span에서 계산해야 한다.** 샘플링이 먼저 실행되면 RED 메트릭이 일부 subset(예: 10%)에서만 계산되어 모든 rate/error 수치가 틀어진다.

```yaml
connectors:
  spanmetrics:
    namespace: traces.spanmetrics
    histogram: {unit: s}
  servicegraph: {}
  forward: {}

service:
  pipelines:
    traces:                # 전체 스트림 수신 -> 메트릭 connector + fan-out
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [spanmetrics, servicegraph, forward]
    traces/store:          # 메트릭 계산 후 샘플링, 그다음 저장
      receivers: [forward]
      processors: [tail_sampling, batch]
      exporters: [otlp/tempo]
    metrics:               # 파생 RED + service graph -> Prometheus
      receivers: [spanmetrics, servicegraph]
      processors: [batch]
      exporters: [prometheusremotewrite]
```

- 메트릭명: `traces_spanmetrics_duration_seconds_bucket`(label `service_name`), `traces_service_graph_request_total`.
- **주의**: `spanmetrics` connector는 `service.name` / `span.name` / `span.kind` / `status.code`를 intrinsic dimension으로 이미 포함한다 — `dimensions:`에 다시 선언하면 `duplicate dimension name`으로 Collector가 crash한다.
- **이점 — 보관 기간 분리**: 트레이스는 용량이 크지만(며칠 보관), 파생 메트릭은 작다(수개월 보관). 비용을 위해 트레이스를 공격적으로 샘플링하면서도 정확한 장기 RED 대시보드와 항상 최신인 서비스 맵을 유지할 수 있다.

<br/>

#### 심화 — Trace 백엔드로서의 Grafana Tempo:

- Tempo는 트레이스 블록을 **오브젝트 스토리지**(S3/GCS)에 저장한다 — 저렴하고 확장성이 좋다. 토폴로지: 소규모·소프트 런칭 단계의 트래픽에는 **monolithic(single-binary)**, 확장 시엔 **distributed(microservices)**.
- EKS에서는 **Pod Identity / IRSA**로 Tempo ServiceAccount에 오브젝트 스토리지 접근 권한을 부여한다 — 클러스터에 static key를 두지 않는다.
- **Retention**: compactor의 `block_retention`이 트레이스 TTL을 결정한다(예: `168h` = 7일). 오브젝트 스토리지 lifecycle 규칙을 조금 더 길게 두면 compactor가 놓친 고아(orphan) 블록까지 정리하는 안전망이 된다.
- Grafana에서 **Tempo datasource + TraceQL**로 조회하고, 한 화면에서 metric → trace → log를 상관 조회한다.

<br/>

#### 심화 — OTel Operator로 코드 수정 없이 계측:

- **OpenTelemetry Operator**는 `Instrumentation` CR과 Pod 어노테이션으로 언어별 SDK를 주입한다 — 이미지 재빌드가 없다. init-container가 기동 시 SDK를 추가한다:

```yaml
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-nodejs: "app-instrumentation"  # "true"가 아니라 CR 이름
    resource.opentelemetry.io/service.name: "checkout"                     # 서비스명 고정
```

- Operator의 mutating webhook은 TLS가 필요하므로 **cert-manager가 선행 조건**이다(빈 `issuerRef` → self-signed issuer).
- 공유 네임스페이스에 CR이 여럿 있으면 어노테이션 값을 `"true"` 대신 **CR 이름으로** 지정한다.
- **Argo Rollouts 주의**: Operator는 Rollouts를 인식하지 못해 배포할 때마다 바뀌는 `<name>-<replicaset-hash>`를 서비스명으로 쓴다 — `resource.opentelemetry.io/service.name`으로 명시 고정한다.
- **주입 레이스**: `Instrumentation` CR과 워크로드가 같은 GitOps sync에 적용되면, 첫 Pod가 admission webhook 준비 전에 기동해 주입이 조용히 skip될 수 있다(fail-open) — CR을 먼저 적용한 뒤 Pod를 재생성한다.

<br/>

### Q43. Kubernetes Events를 장기 보관하고 분석하는 방법은?

Kubernetes Events는 기본적으로 1시간만 보관되므로 장기 보관 전략이 필요하다.

#### 옵션 비교:

**Event Exporter + Elasticsearch/Loki:**

```yaml
# Bitnami Event Exporter 배포
apiVersion: apps/v1
kind: Deployment
metadata:
  name: event-exporter
spec:
  template:
    spec:
      containers:
      - name: event-exporter
        image: bitnami/kubernetes-event-exporter:latest
        args:
        - -conf=/data/config.yaml
```

- Event Exporter가 Events를 감시하여 로그 시스템으로 전송한다
- Elasticsearch로 인덱싱한 뒤 Kibana로 시각화한다
- 또는 Grafana Loki + LogQL로 쿼리한다

**Fluentd/Fluent Bit → S3:**

- Fluentd/Fluent Bit로 Events를 JSON 형태로 S3에 저장한다
- Athena로 쿼리하여 비용 효율적으로 분석한다

**Prometheus Metrics로 변환:**

- kube-state-metrics는 Events를 노출하지 않으므로, event exporter로 Events를 메트릭으로 변환한다
- AlertManager로 중요 이벤트에 알림을 발생시킨다

#### 실무 접근법:

- Warning 타입 Event만 별도로 수집한다
- Pod `OOMKilled`, `ImagePullBackOff`, `NodeNotReady` 등 패턴을 분석한다
- 중요 이벤트 알림을 설정하여 PagerDuty/Slack 알림을 트리거한다

#### 유용한 쿼리:

```bash
# 최근 Warning 이벤트 조회
kubectl get events --field-selector type=Warning --sort-by='.lastTimestamp'

# 특정 Pod의 이벤트 조회
kubectl get events --field-selector involvedObject.name=<pod-name>

# 이벤트 실시간 모니터링
kubectl get events -w
```

<br/>

### Q44. Metrics Server vs Prometheus vs Custom Metrics API 차이는?

Kubernetes에는 3가지 메트릭 시스템이 있으며, 각각 용도가 다르다.

#### Metrics Server:

| 항목 | 상세 |
|---|---|
| 용도 | 경량 리소스 메트릭 수집 |
| 소스 | kubelet (CPU/메모리만) |
| 명령어 | `kubectl top nodes/pods` |
| HPA 활용 | Resource Metrics 소스 |
| 보관 | 히스토리 없음 (15초 간격) |

```bash
# Metrics Server 설치
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 리소스 사용량 확인
kubectl top nodes
kubectl top pods --all-namespaces
```

#### Prometheus:

| 항목 | 상세 |
|---|---|
| 용도 | 풀스택 모니터링 |
| 소스 | 스크래핑으로 수집하는 모든 메트릭 |
| 쿼리 | PromQL로 복잡한 쿼리 |
| 보관 | 장기 보관 가능 |
| HPA 활용 | Custom Metrics 소스 (Prometheus Adapter 경유) |

```yaml
# HPA용 Prometheus Adapter 구성
rules:
- seriesQuery: 'http_requests_total{namespace!="",pod!=""}'
  resources:
    overrides:
      namespace: {resource: "namespace"}
      pod: {resource: "pod"}
  name:
    matches: "^(.*)_total"
    as: "${1}_per_second"
  metricsQuery: 'rate(<<.Series>>{<<.LabelMatchers>>}[2m])'
```

#### Custom Metrics API:

- HPA가 커스텀 메트릭을 사용하도록 표준 인터페이스를 제공한다
- 구현체: Prometheus Adapter, Datadog Cluster Agent
- 애플리케이션 메트릭(RPS, Queue Length)을 기반으로 스케일링할 수 있다

```yaml
# Custom Metrics를 사용하는 HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

**권장 사항**: 기본 모니터링은 Metrics Server, 프로덕션은 Prometheus, 비즈니스 메트릭 기반 스케일링은 Custom Metrics API를 사용한다.

<br/>

### Q45. Grafana의 Dashboard as Code와 Jsonnet 활용 전략은?

Grafana Dashboard를 코드로 관리하여 버전 관리와 자동화를 구현한다.

#### 방법 1 — JSON Export/Import:

```bash
# 기존 대시보드 export
curl -H "Authorization: Bearer <token>" \
  http://grafana/api/dashboards/uid/<uid> | jq '.dashboard' > dashboard.json

# ConfigMap으로 자동 프로비저닝
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboards
  labels:
    grafana_dashboard: "1"
data:
  my-dashboard.json: |
    { ... dashboard JSON ... }
```

간단하지만 대시보드가 많아지면 반복 작업이 늘어난다.

#### 방법 2 — Jsonnet + Grafonnet:

```jsonnet
// dashboard.jsonnet
local grafana = import 'grafonnet/grafana.libsonnet';
local dashboard = grafana.dashboard;
local row = grafana.row;
local prometheus = grafana.prometheus;
local graphPanel = grafana.graphPanel;

dashboard.new(
  'Kubernetes Pod Metrics',
  tags=['kubernetes', 'pods'],
  refresh='30s',
)
.addPanel(
  graphPanel.new(
    'CPU Usage',
    datasource='Prometheus',
  )
  .addTarget(
    prometheus.target(
      'sum(rate(container_cpu_usage_seconds_total{pod=~"$pod"}[5m])) by (pod)',
      legendFormat='{{pod}}',
    )
  ),
  gridPos={ x: 0, y: 0, w: 12, h: 8 }
)
```

```bash
# Jsonnet을 JSON으로 컴파일
jsonnet -J vendor dashboard.jsonnet -o dashboard.json
```

- 환경 간 템플릿을 재사용한다
- Grafonnet 라이브러리로 타입 안전성을 확보한다
- 100개 이상의 대시보드도 쉽게 관리한다

#### 방법 3 — Terraform Grafana Provider:

```hcl
resource "grafana_dashboard" "kubernetes" {
  config_json = file("${path.module}/dashboards/kubernetes.json")
  folder      = grafana_folder.kubernetes.id
}

resource "grafana_alert_rule" "high_cpu" {
  name      = "High CPU Usage"
  folder_uid = grafana_folder.kubernetes.uid
  # ...
}
```

대시보드, 데이터소스, 알림을 인프라와 함께 통합 관리한다.

#### 실무 패턴:

1. 템플릿 대시보드(Node, Pod, Ingress)를 Jsonnet으로 작성한다
2. 환경별 변수(dev/staging/prod)를 주입한다
3. CI/CD 파이프라인으로 자동 배포한다
4. 팀별로 폴더를 분리한다

> **💡 용어 설명**:
> - 모니터링 관련 용어들(Liveness Probe, Readiness Probe, Startup Probe, Prometheus, Metrics Server, Custom Metrics API, OpenTelemetry, Distributed Tracing 등)에 대한
> - 상세한 설명은 **[주요 용어 통합 정리 > 모니터링 & 관측성](KR_쿠버네티스#모니터링--관측성)** 섹션을 참고하세요.

<br/>

---

<br/>

## 참고

- [← KR_쿠버네티스.md로 돌아가기](KR_쿠버네티스)
