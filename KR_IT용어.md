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

- **Appliance**: 특정 목적에 최적화된 하드웨어·소프트웨어 통합 장치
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
- **Error Budget**: 오류 예산 — 100% − SLO 의 여유 분량 (허용된 다운타임)
- **SPOF (Single Point of Failure)**: 단일 장애점 — 죽으면 전체 시스템이 죽는 컴포넌트
- **Runbook**: 운영 매뉴얼 — 장애 대응의 단계별 절차서
- **Toil**: 반복 운영 부담 — 자동화 가능한 수동 운영 작업
- **Observability (관측성)**: Logs + Metrics + Traces 의 cross-reference 로 내부 상태 추론
- **OpenTelemetry (OTel)**: 관측성 데이터 통합 수집의 CNCF 표준

<br/>

## Q&A 목록

### Q1-Q2: Web 발전사 & Git

Web 1.0(읽기 전용)→ Web 2.0(참여형) → Web 3.0(탈중앙화)의 발전 과정과 Git의 분산 아키텍처, 주요 명령어(commit·branch·merge·rebase), Git Flow 전략을 정리한다.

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

장애 대응 핵심 지표(MTTR·MTTD·MTBF)와 가용성 산출식, 포스트모텀(Postmortem)·RCA·Blameless 문화, SLO/SLI/SLA 와 Error Budget, SPOF(단일 장애점) 제거·Runbook·Toil, Observability(관측성)의 세 기둥(Logs·Metrics·Traces)과 OpenTelemetry 표준을 정리한다.

→ [상세 보기](KR_IT_SRE)

<br/>

## 참고 자료

- [Git 공식 문서](https://git-scm.com/doc)
- [Agile Manifesto](https://agilemanifesto.org/)
- [Terraform 공식 문서](https://developer.hashicorp.com/terraform/docs)
- [Google SRE Book (무료 공개)](https://sre.google/sre-book/table-of-contents/)
- [OpenTelemetry 공식 문서](https://opentelemetry.io/docs/)
