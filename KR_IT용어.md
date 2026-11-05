# IT 용어 정리

DevOps 엔지니어를 위한 필수 IT 용어 모음. 상세 내용은 각 링크를 클릭하세요.

<br/>

## 주요 용어 통합 정리

### 웹 & 버전 관리

- **Web 1.0**: 읽기 전용 웹 — 정보 검색 중심 (1990년대)
- **Web 2.0**: 참여형 소셜 웹 — 사용자 콘텐츠 생성·협업 (2000년대~)
- **Web 3.0**: 탈중앙화·블록체인 기반 웹 — 읽고·쓰고·실행하는 웹
- **Git**: 분산 버전 관리 시스템 — 브랜치·병합·스테이징으로 협업 관리
- **Git Flow**: feature → develop → release → main 브랜치 전략
- **Trunk-Based Development**: 단일 main 브랜치에 짧은 주기로 병합하는 전략

### 개발 방법론

- **Agile**: 반복적·점진적 소프트웨어 개발 방법론 (Scrum, Kanban)
- **Scrum**: Sprint 단위의 Agile 프레임워크 (Product Owner, Scrum Master, Dev Team)
- **Sprint**: Scrum의 반복 개발 주기 (보통 1~4주)
- **Kanban**: 작업 흐름을 시각화하는 Agile 방법론

### DevOps 핵심 개념

- **API (Application Programming Interface)**: 소프트웨어 컴포넌트 간 통신 인터페이스
- **REST API**: HTTP 메서드 기반의 무상태 API 설계 원칙
- **SSO (Single Sign-On)**: 한 번 인증으로 여러 시스템에 접근하는 통합 인증
- **JWT (JSON Web Token)**: Header.Payload.Signature 구조의 자가 검증 인증 토큰
- **IaC (Infrastructure as Code)**: 인프라를 코드로 정의·관리 (Terraform, Ansible)
- **CI (Continuous Integration)**: 코드 변경 시 자동 빌드·테스트
- **CD (Continuous Delivery/Deployment)**: 스테이징/운영 환경으로 자동 배포
- **APM (Application Performance Monitoring)**: 앱 성능·가용성을 실시간 모니터링 (Datadog, New Relic)

### SRE & 장애 대응

- **MTTR (Mean Time To Recovery)**: 평균 복구 시간 — 장애 시작부터 복구까지의 평균 시간
- **MTTD (Mean Time To Detect)**: 평균 탐지 시간 — 장애 발생부터 인지까지의 평균 시간
- **MTBF (Mean Time Between Failures)**: 평균 무고장 시간 — 시스템 신뢰성의 지표
- **Postmortem (포스트모텀)**: 장애 사후 분석 문서 — 타임라인·근본 원인·재발 방지 액션 정리
- **RCA (Root Cause Analysis)**: 근본 원인 분석 — 5 Whys, Fishbone, Fault Tree
- **Blameless Postmortem**: 무비난 포스트모텀 — 사람이 아닌 시스템의 결함을 찾는 문화
- **SLI / SLO / SLA**: 서비스 수준 지표 / 목표 / 계약 — 측정값 / 내부 목표 / 외부 약속
- **Error Budget**: 오류 예산 — 100% − SLO의 여유 분량 (허용된 다운타임)
- **Percentile (p50 / p95 / p99)**: 응답 시간 분위수 — p95는 전체 요청의 95%가 그 값보다 빠른 지점
- **Tail Latency (꼬리 지연)**: 상위 분위수에 몰린 느린 응답 — 한 요청이 호출하는 하위 요청이 많을수록 가장 느린 응답이 전체 지연을 좌우
- **SPOF (Single Point of Failure)**: 단일 장애점 — 장애가 나면 전체 시스템이 멈추는 컴포넌트
- **Runbook**: 운영 매뉴얼 — 장애 대응의 단계별 절차서
- **Toil**: 반복 운영 부담 — 자동화 가능한 수동 운영 작업
- **Observability (관측성)**: Logs·Metrics·Traces를 교차 참조해 내부 상태를 추론
- **OpenTelemetry (OTel)**: 관측성 데이터 통합 수집의 CNCF 표준
- **Cardinality**: 메트릭이 레이블 값의 조합만큼 만들어 내는 시계열의 개수

### 보안

- **Zero Trust (제로트러스트)**: "절대 신뢰하지 않고 항상 검증" — 네트워크 위치와 무관하게 모든 요청을 인증·인가
- **DevSecOps**: 파이프라인 전 단계에 보안을 통합하는 shift-left 보안 문화
- **Least Privilege (최소 권한)**: 작업에 필요한 최소한의 권한만 부여
- **RBAC (Role-Based Access Control)**: 역할 기반 접근 제어 — 사용자가 아닌 역할에 권한 부여
- **mTLS (Mutual TLS)**: 클라이언트·서버 양방향 인증서 검증
- **OAuth 2.0 / OIDC**: 위임 인가(OAuth) / 그 위의 인증 레이어(OIDC) — SSO·JWT의 표준 기반
- **Secret Management**: 토큰·키·비밀번호의 안전한 보관·주입 (Vault, Sealed Secrets)
- **SBOM (Software Bill of Materials)**: 소프트웨어 구성요소 목록 — 공급망 취약점 추적
- **Supply Chain Security**: 빌드·서명·검증 무결성 (SLSA, Sigstore/cosign)
- **SAST / DAST**: 정적 코드 분석 / 실행 중 동적 분석
- **CVE / CVSS**: 공개 취약점 식별자 / 심각도 점수 (0~10)

### 배포 전략

- **Blue-Green Deployment**: 두 환경(Blue/Green)을 두고 트래픽을 일괄 전환
- **Canary Deployment**: 소수 트래픽에 먼저 배포 후 점진 확대
- **Rolling Update**: 인스턴스를 몇 개씩 차례로 교체하며 무중단 배포 (Kubernetes Deployment 기본값: maxSurge·maxUnavailable 각 25%)
- **Feature Flag (기능 플래그)**: 배포와 출시를 분리 — 코드 배포 후 런타임 토글로 기능 노출 제어
- **GitOps**: Git을 단일 진실 공급원(SSOT)으로 삼는 선언적 배포 (ArgoCD, Flux)
- **Progressive Delivery**: 메트릭 기반 자동 분석으로 점진 배포·자동 롤백

### 신뢰성 패턴

- **Circuit Breaker (서킷 브레이커)**: 장애 전파 차단 — 실패 임계치 초과 시 호출 차단
- **Rate Limiting (속도 제한)**: 단위 시간당 요청 수 제한 (Token Bucket, Leaky Bucket)
- **Idempotency (멱등성)**: 같은 요청을 여러 번 보내도 결과가 동일
- **Graceful Shutdown**: 진행 중 요청을 마치고 안전하게 종료 (SIGTERM 처리)
- **Retry & Backoff**: 재시도 + 지수 백오프 + 지터로 thundering herd 회피
- **Chaos Engineering**: 의도적 장애 주입으로 약점을 사전 발견
- **Blast Radius**: 장애 영향 범위 — 한 곳의 장애가 번질 수 있는 최대 범위
- **Jitter**: 재시도·주기 작업의 대기 시간에 일부러 섞는 무작위 값

### 아키텍처

- **Monolith vs Microservices**: 단일 배포 단위 vs 독립 배포되는 작은 서비스들
- **Serverless / FaaS**: 서버 관리 없이 이벤트 단위로 실행 (Lambda, Cloud Run functions)
- **12-Factor App**: 클라우드 네이티브 앱의 12가지 설계 원칙
- **API Gateway**: 클라이언트의 단일 진입점 — 라우팅·인증·속도 제한 통합
- **Service Mesh**: 서비스 간 통신 인프라 레이어 (Istio, Linkerd)
- **Event-Driven Architecture**: 이벤트 기반 비동기 통신 (Kafka, RabbitMQ)
- **Appliance**: 특정 목적에 최적화된 하드웨어·소프트웨어 통합 장치

<br/>

## Q&A 목록

### Q1-Q2: Web 발전사 & Git

Web 1.0(읽기 전용) → Web 2.0(참여형) → Web 3.0(탈중앙화)의 발전 과정과 Git의 분산 아키텍처, 주요 명령어(commit·branch·merge·rebase), Git Flow 전략을 정리한다.

→ [상세 보기](KR_IT_Web_Git)

---

### Q3-Q5: 개발 방법론

어플라이언스(Appliance)의 개념, Agile 프레임워크의 핵심 원칙, Scrum의 주요 구성 요소(Sprint·Product Backlog·Retrospective)와 실무 적용 방법을 다룬다.

→ [상세 보기](KR_IT_Dev_Methods)

---

### Q6-Q11: DevOps 핵심 개념

API의 동작 원리·REST 설계 원칙, SSO의 인증 흐름, JWT 토큰 구조와 보안 고려사항, IaC 도구 비교(Terraform·Ansible·Pulumi), CI/CD 파이프라인 구성, APM 모니터링 전략을 정리한다.

→ [상세 보기](KR_IT_DevOps)

---

### Q12-Q16: SRE & 장애 대응

장애 대응 핵심 지표(MTTR·MTTD·MTBF)와 가용성 산출식, 포스트모텀(Postmortem)·RCA·Blameless 문화, SLO/SLI/SLA와 Error Budget, SPOF(단일 장애점) 제거·Runbook·Toil, Observability(관측성)의 세 기둥(Logs·Metrics·Traces)과 OpenTelemetry 표준을 정리한다.

→ [상세 보기](KR_IT_SRE)

---

### Q17-Q22: 보안

제로트러스트(Zero Trust)의 핵심 원칙과 적용, RBAC·최소 권한·IAM, mTLS·PKI 기반 통신 암호화, OAuth 2.0·OIDC 인증/인가 흐름, Secret Management(Vault) 전략, 공급망 보안(SBOM·SLSA·Sigstore)과 SAST/DAST·CVE/CVSS, DevSecOps shift-left 문화를 정리한다.

→ [상세 보기](KR_IT_Security)

---

### Q23-Q26: 배포 전략

Blue-Green·Canary·Rolling Update 배포 방식의 트레이드오프, Feature Flag로 배포와 출시를 분리하는 전략, GitOps(ArgoCD·Flux)의 선언적 배포 모델, Progressive Delivery의 메트릭 기반 자동 분석·롤백을 다룬다.

→ [상세 보기](KR_IT_Deploy)

---

### Q27-Q30: 신뢰성 패턴

Circuit Breaker로 장애 전파를 차단하고 Rate Limiting으로 과부하를 막는 방법, Idempotency(멱등성) 보장과 재시도 안전성, Graceful Shutdown·Retry/Backoff·지터, Chaos Engineering으로 약점을 사전 발견하는 실천법을 정리한다.

→ [상세 보기](KR_IT_Reliability)

---

### Q31-Q35: 아키텍처

Monolith와 Microservices의 트레이드오프, Serverless/FaaS의 실행 모델과 한계, 12-Factor App의 12가지 원칙, API Gateway와 Service Mesh의 역할 분담, Event-Driven Architecture의 비동기 통신 패턴을 다룬다.

→ [상세 보기](KR_IT_Architecture)

<br/>

## 참고 자료

- [Git 공식 문서](https://git-scm.com/doc)
- [Agile Manifesto](https://agilemanifesto.org/)
- [Terraform 공식 문서](https://developer.hashicorp.com/terraform/docs)
- [Google SRE Book (무료 공개)](https://sre.google/sre-book/table-of-contents/)
- [OpenTelemetry 공식 문서](https://opentelemetry.io/docs/)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [The Twelve-Factor App](https://12factor.net/)
- [OpenGitOps Principles](https://opengitops.dev/)
