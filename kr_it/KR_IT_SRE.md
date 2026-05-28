# IT 용어: SRE & 장애 대응

### 12. MTTR(Mean Time To Recovery)이란?

**MTTR(평균 복구 시간)** 은 장애가 발생한 시점부터 정상 서비스로 복구되기까지의 평균 시간이다. Mean Time To Recovery 또는 Mean Time To Repair 의 약자이며, 서비스 가용성(Availability)을 직접적으로 결정하는 핵심 지표 중 하나이다. 일정 기간 동안 발생한 N개 장애의 (복구 완료 시각 − 장애 시작 시각) 평균으로 측정한다. 예를 들어, 한 달에 4건의 장애가 각각 30분, 60분, 15분, 45분의 복구 시간을 가졌다면 MTTR 은 37.5분이다.

MTTR 을 줄이는 것이 보통 MTBF 를 늘리는 것보다 현실적인 가용성 향상 레버이다. 모든 장애를 사전에 막을 수는 없지만, 발생한 장애를 빨리 복구할 수는 있다.

#### MTTR 개선 방향

- **자동화된 헬스체크 및 자동 롤백**: 배포 직후 이상 감지 시 자동으로 이전 버전으로 복구
- **사전 작성된 Runbook**: 자주 발생하는 장애 시나리오의 단계별 절차서를 미리 준비
- **충분한 On-call 인력과 에스컬레이션 경로**: 한 명에게 부담이 몰리지 않도록 분산
- **자주 발생하는 장애 시나리오의 사전 자동화**: Runbook → Runbook Automation → Self-healing

#### MTTD (Mean Time To Detect, 평균 탐지 시간)

장애가 실제로 발생한 시점부터 운영자가 인지할 때까지의 평균 시간이다. MTTR 의 일부이며, (알림 발생 시각 − 실제 장애 시작 시각) 평균으로 측정한다. MTTD 를 줄이는 것이 MTTR 단축의 첫 단계이다.

- **모니터링 알림 규칙 정교화**: false positive(가짜 알림)와 false negative(놓친 알림) 모두 감소
- **합성 모니터링(Synthetic Monitoring)**: 실제 사용자 시나리오를 미리 점검
- **사용자 영향 지표(Customer-Impact Metric) 우선 알림**: 단순 리소스 알림보다 우선
- **Observability 강화**: Logs / Metrics / Traces 의 cross-reference

#### MTBF (Mean Time Between Failures, 평균 무고장 시간)

한 장애가 끝난 후 다음 장애가 발생하기까지의 평균 시간이다. 시스템 신뢰성의 지표이며, (총 가동 시간 − 총 다운 시간) / 장애 횟수로 측정한다.

- **근본 원인 분석(RCA) 기반 재발 방지**: 같은 장애의 반복을 시스템적으로 차단
- **장애 유발 패턴 자동 차단**: 헬스체크 실패 시 자동 배포 중단 등
- **카오스 엔지니어링**: 약점을 사전에 발견하여 보완

#### 가용성 산출

가용성(Availability) = MTBF / (MTBF + MTTR)

| 가용성 | 연 다운타임 | 월 다운타임 |
|---|---|---|
| 99% (2-nine) | ~3.65일 | ~7.2시간 |
| 99.9% (3-nine) | ~8.77시간 | ~43.2분 |
| 99.95% | ~4.38시간 | ~21.6분 |
| 99.99% (4-nine) | ~52.6분 | ~4.32분 |
| 99.999% (5-nine) | ~5.26분 | ~25.9초 |

---

### 13. 포스트모텀(Postmortem)이란?

**포스트모텀(Postmortem)** 은 장애가 종결된 후 무엇이 일어났고 왜 일어났고 어떻게 재발을 막을지를 정리하는 문서이자 프로세스이다. 라틴어 "post mortem(사후, 死後)" 에서 유래했으며, SRE 문화의 핵심 자산이다. 단순히 장애 보고서를 작성하는 것이 아니라, 같은 종류의 장애가 다시 발생하지 않도록 조직의 학습 자산으로 축적하는 활동이다.

좋은 포스트모텀은 사람을 비난하지 않고(Blameless), 표면적 증상이 아닌 근본 원인을 찾고(RCA), 명확한 액션 아이템으로 마무리된다. 포스트모텀이 단순한 보고서가 되면 같은 장애가 반복되고, 시스템 자산으로 축적되면 신뢰성 곡선이 우상향한다.

#### 포스트모텀 구성 요소

| 섹션 | 내용 |
|---|---|
| **타임라인 (Timeline)** | 사건의 시간순 흐름 (탐지 → 진단 → 완화 → 복구). UTC 또는 한 타임존 기준으로 분 단위 기록 |
| **임팩트 (Impact)** | 영향 받은 사용자 수, 다운타임, 비즈니스 손실 (매출·SLA 위반 등) |
| **근본 원인 (Root Cause)** | 표면적 트리거가 아닌 실제 원인 |
| **트리거 (Trigger)** | 사건을 표면적으로 촉발한 변경 또는 이벤트 |
| **검출 (Detection)** | 어떻게 알게 되었는가, 더 빨리 알 수 있었는가 |
| **대응 (Response)** | 무엇을 했고 효과적이었는가, 무엇이 비효율적이었는가 |
| **재발 방지 액션 (Action Items)** | 담당자와 마감일이 명시된 후속 작업 |
| **잘된 점 / 배운 점** | 강화할 패턴과 새로 알게 된 사실 |

#### RCA (Root Cause Analysis, 근본 원인 분석)

표면적 증상이 아닌 근본 원인을 찾는 분석 기법이다. 대표 기법:

- **5 Whys**: "왜?" 를 5번 반복하여 근본까지 추적
  - 예: 서비스 다운 → 왜? DB 연결 실패 → 왜? 커넥션 풀 고갈 → 왜? 한 쿼리가 락 점유 → 왜? 인덱스 미사용 풀스캔 → 왜? 새 컬럼 추가 시 인덱스 누락
- **Fishbone Diagram (어골도, Ishikawa Diagram)**: 원인을 카테고리별로 시각화 (사람·프로세스·기술·환경)
- **Fault Tree Analysis**: 장애를 트리 구조로 분해 (AND/OR 게이트로 인과 표현)

#### Blameless Postmortem (무비난 포스트모텀)

개인의 실수가 아닌 시스템의 결함을 찾는 문화로, Google SRE Book 의 핵심 원칙이다.

- **전제**: "사람은 실수한다 — 시스템이 실수를 흡수해야 한다"
- **효과**: 솔직한 보고 유도, 재발 방지 액션이 systemic 개선으로 이어짐, 신뢰 문화 정착
- **안티 패턴**: "누가 잘못했나" 추궁 → 보고 누락 → 동일 장애 반복

---

### 14. SLO / SLI / SLA란?

**SLO / SLI / SLA** 는 서비스 품질을 정량적으로 정의하고 측정하고 약속하는 세 단계의 개념이다. SLI 가 현재의 측정값이라면 SLO 는 내부 목표이고 SLA 는 외부 계약이다. 보통 SLA(외부 약속) < SLO(내부 목표) < SLI(실제 측정값) 의 안전 마진 구조로 설계한다.

#### SLI (Service Level Indicator, 서비스 수준 지표)

서비스 품질을 정량적으로 측정하는 값이다. "지금 우리 서비스는 어느 수준인가?" 에 답한다.

- **일반적 SLI**: 가용성(Availability), 지연시간(Latency, p50/p95/p99), 처리량(Throughput), 오류율(Error Rate), 데이터 신선도(Freshness)
- **예시**: "지난 1시간 동안 99.95% 의 HTTP 요청이 500ms 이내 응답"

#### SLO (Service Level Objective, 서비스 수준 목표)

SLI 에 대한 목표값으로, "이만큼은 달성하겠다" 는 내부 약속이다. **시간 윈도우**가 핵심이다 — "30일 rolling window 99.9%" 와 같이 측정 기간을 명시해야 의미가 있다.

- **예시**: "월 99.9% 가용성", "p99 지연시간 < 200ms", "에러율 < 0.1%"

#### SLA (Service Level Agreement, 서비스 수준 계약)

고객·외부와 맺는 SLO 의 계약화이다. 위반 시 패널티(서비스 크레딧 등)가 동반된다. 보통 SLA 의 목표는 내부 SLO 보다 낮게 설정한다(안전 마진).

- **예시**: 내부 SLO 99.9% → 외부 SLA 99.5%
- AWS·GCP 같은 클라우드 제공자의 SLA 는 보통 99.9% ~ 99.99%

#### Error Budget (오류 예산)

100% − SLO 의 여유 분량으로 "허용된 다운타임" 이다. 99.9% SLO → 0.1% 의 다운타임 → 30일 기준 약 43.2분이 허용된다. Google SRE 에서 강조하는 원칙은:

- Error Budget 이 남아있으면 → 새 기능 배포 OK, 위험한 변경 허용
- Error Budget 을 다 쓰면 → 안정성 작업(테스트·자동화·기술부채 청산)에만 집중
- **효과**: 개발 속도와 안정성의 균형을 데이터 기반으로 의사결정

#### 매트릭스 예시

| 지표 | SLI (현재 측정값) | SLO (내부 목표) | SLA (외부 계약) |
|---|---|---|---|
| 가용성 | 99.95% | 99.9% | 99.5% (위반 시 크레딧) |
| 지연시간 | p99 = 180ms | p99 < 200ms | p99 < 500ms |
| 에러율 | 0.03% | < 0.1% | < 1% |

---

### 15. SPOF(Single Point of Failure)란?

**SPOF(단일 장애점)** 는 그 부분이 죽으면 전체 시스템이 죽는 컴포넌트이다. 가용성의 최대 적이며, SRE 의 첫 번째 점검 대상이다. SPOF 는 보통 물리적 컴포넌트뿐만 아니라 인적 자원(한 명만 아는 시스템)에서도 발생한다.

#### 물리적 SPOF

- 단일 DB 마스터 (read replica 만으로는 부족 — write 경로가 SPOF)
- 단일 로드밸런서
- 단일 인증 서버 / SSO 시스템
- 단일 네트워크 스위치 / 인터넷 회선
- 단일 AZ / 리전

#### SPOF 제거 방법

- **이중화 (Active-Standby)**: 평소 1대만 사용, 장애 시 자동 전환
- **클러스터링 (Active-Active)**: 여러 대가 동시 트래픽 처리, 한 대가 죽어도 즉시 흡수
- **자동 페일오버**: 사람 개입 없이 백업으로 전환
- **멀티 AZ / 멀티 리전**: 데이터센터·지역 단위의 장애 분산

#### 인적 SPOF

한 명만 아는 시스템·운영 절차도 SPOF 다. 그 사람이 휴가·이직·병가 시 시스템 운영이 마비된다.

- **해소법**: 문서화 + 지식 공유(brown-bag 세션) + 페어 온콜(2명 동시 대응 학습) + 휴가 시 핸드오프 시뮬레이션

#### Runbook (런북, 운영 매뉴얼)

특정 운영 작업이나 장애 대응을 위한 단계별 절차서이다. SPOF(특히 인적 SPOF) 의 가장 직접적인 해소책이다.

- **구성**: 사전 조건, 단계별 명령어(복사-붙여넣기 가능 수준), 검증 절차, 롤백 절차, 에스컬레이션 경로
- **효과**: On-call 인원의 인지 부담 감소, 신입의 빠른 합류, 야간/주말 대응의 일관성
- **진화 단계**:
  1. 수동 Runbook (사람이 읽고 명령어 복붙)
  2. 반자동 Runbook (각 단계가 스크립트화, 사람이 트리거)
  3. Runbook Automation (조건 충족 시 자동 실행)
  4. Self-healing System (사람 없이 자가 복구)

#### Toil (반복 운영 부담)

자동화 가능한 수동 운영 작업으로, Google SRE 는 Toil 을 운영 시간의 50% 이내로 유지할 것을 권장한다.

- **Toil 의 특징**: 수동, 반복적, 자동화 가능, 전술적, 영구 가치 없음, 서비스 성장에 비례 증가
- **감소 방법**: Runbook → 자동화, 알림 노이즈 제거, 셀프 서비스 도구 제공

---

### 16. Observability(관측성)란?

**Observability(관측성)** 는 시스템 외부에서 관찰 가능한 출력을 통해 시스템의 내부 상태를 추론할 수 있는 능력이다. 단순한 Monitoring 과는 차이가 있다.

- **Monitoring**: 정의된 문제(known unknowns)를 감시 — 미리 알람을 설정한 지표만 관찰
- **Observability**: 정의되지 않은 문제(unknown unknowns)까지 진단 — 사후에 임의의 질문을 던질 수 있음

분산 시스템(특히 마이크로서비스 아키텍처)에서 단순 모니터링만으로는 한계가 있어 Observability 가 필수가 되었다. Logs / Metrics / Traces 의 세 데이터 종류를 cross-reference 하여 5분 안에 root cause 를 추정할 수 있을 때 좋은 Observability 라고 한다.

#### Three Pillars of Observability (관측성의 세 기둥)

##### Logs (로그)

시간순 이벤트 기록이다.

- **종류**: 구조화 로그(Structured Log, JSON — 기계 파싱 용이), 비구조화 로그(Free-form Text — 사람이 읽기 좋지만 집계 어려움)
- **도구**: Elasticsearch / OpenSearch / Loki / Splunk, 수집기로 Fluent Bit · Fluentd · Filebeat
- **스택**: ELK Stack(Elasticsearch + Logstash + Kibana), EFK Stack(Logstash 대신 Fluentd/Fluent Bit), PLG Stack(Promtail + Loki + Grafana)
- **강점**: 자세한 컨텍스트, 디버깅에 유리
- **약점**: 저장 비용 큼, 실시간 집계 한계

##### Metrics (메트릭)

시간에 따른 수치 지표이다.

- **종류**:
  - **Counter**: 증가만 하는 값 (요청 수, 에러 수)
  - **Gauge**: 임의로 변동 가능한 값 (CPU 사용률, 큐 길이)
  - **Histogram**: 분포 (응답 시간의 p50 / p95 / p99)
  - **Summary**: Histogram 과 유사하나 클라이언트 측 계산
- **도구**: Prometheus(사실상 표준), Thanos(장기 보관), VictoriaMetrics, Datadog, New Relic
- **강점**: 빠른 집계, 알림 규칙 작성 용이, 시계열 시각화
- **약점**: 카디널리티 폭발 위험 (라벨 조합이 너무 많으면 메모리/저장 폭증)

##### Traces (분산 추적)

요청이 여러 서비스를 거치는 경로를 추적한다.

- **개념**:
  - **Trace**: 사용자 요청 하나의 전체 여정
  - **Span**: Trace 안의 한 단위 작업 (한 서비스 호출, 한 DB 쿼리 등)
  - **Trace Context (W3C)**: 서비스 간 trace ID 를 전파하는 표준
- **도구**: Jaeger, Tempo, Zipkin, AWS X-Ray, Datadog APM
- **강점**: 마이크로서비스 간 호출 흐름 시각화, 병목 위치 정확히 식별
- **약점**: 모든 요청을 저장하면 비용 폭증 → 샘플링 필요 (보통 1% ~ 10%)

#### OpenTelemetry (OTel)

위 3종 데이터(Logs/Metrics/Traces)를 통합 수집하는 CNCF 표준이다.

- **목적**: 벤더 락인(Vendor lock-in) 회피 — 어디서든 OTel 로 수집해두면 백엔드는 자유롭게 교체 가능
- **구성**:
  - SDK: 애플리케이션 코드에 임베드되어 데이터 생성
  - Collector: 수집 → 처리 → 백엔드 전송 (필터링 / 샘플링 / 변환)
  - Auto-instrumentation: 코드 수정 없이 자동 계측

---

## 참고 자료

- [Google SRE Book (무료 공개)](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [OpenTelemetry 공식 문서](https://opentelemetry.io/docs/)
- [Atlassian Incident Management Handbook](https://www.atlassian.com/incident-management)
- [← KR_IT용어.md로 돌아가기](KR_IT용어)
