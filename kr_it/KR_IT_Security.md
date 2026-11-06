# IT 용어: 보안

### 17. Zero Trust(제로트러스트)란?

> 한 줄 답: **"절대 신뢰하지 말고 항상 검증하라"는 보안 모델로, 네트워크 위치와 무관하게 모든 요청을 인증·인가·암호화하고 최소 권한을 강제한다.**

**Zero Trust(제로트러스트)** 는 "절대 신뢰하지 말고, 항상 검증하라(never trust, always verify)"를 핵심 철학으로 삼는 보안 모델이다. 네트워크 내부에 있다는 사실만으로 그 어떤 사용자·디바이스·워크로드도 자동으로 신뢰하지 않으며, 모든 접근 요청을 매번 명시적으로 검증한다. 미국 NIST가 발표한 **NIST SP 800-207 (Zero Trust Architecture)** 가 사실상의 표준 정의 문서이다.

전통적인 보안은 방화벽으로 둘러싼 경계(perimeter) 안쪽을 "신뢰 구역"으로 간주하는 **castle-and-moat(성과 해자)** 모델이었다. 그러나 클라우드·원격 근무·마이크로서비스의 확산으로 "내부/외부" 경계가 모호해지면서, 경계를 한 번 뚫은 공격자가 내부를 자유롭게 횡적 이동(lateral movement)하는 문제가 커졌다. 제로트러스트는 이 경계 자체를 신뢰하지 않는 방식으로 이 문제에 대응한다.

#### 핵심 원칙

아래 세 원칙은 Microsoft가 Zero Trust를 설명할 때 쓰는 표현이다. NIST SP 800-207은 이 셋 대신 일곱 가지 tenet으로 원칙을 적는다.

- **명시적 검증 (Verify Explicitly)**: 사용자 신원, 디바이스 상태, 위치, 요청 컨텍스트 등 가능한 모든 신호를 근거로 매 요청을 인증·인가한다.
- **최소 권한 접근 (Least-Privilege Access)**: 필요한 만큼만, 필요한 시간 동안만(JIT/JEA) 접근을 허용한다.
- **침해 가정 (Assume Breach)**: 이미 침해당했다고 가정하고 영향 범위(blast radius)를 최소화한다 — 마이크로세그멘테이션, 암호화, 지속 모니터링.

#### 경계 보안 vs 제로트러스트

| 항목 | 경계 보안 (Perimeter) | 제로트러스트 (Zero Trust) |
|---|---|---|
| 신뢰 전제 | 내부는 신뢰, 외부는 불신 | 내부/외부 무관하게 불신 |
| 검증 시점 | 경계 진입 시 1회 | 모든 요청마다 지속 검증 |
| 횡적 이동 | 경계 돌파 시 내부 자유 이동 | 세그먼트 단위로 차단 |
| 권한 모델 | 광범위한 네트워크 접근 | 최소 권한, 리소스 단위 |
| 적합 환경 | 온프레미스·고정 경계 | 클라우드·원격·하이브리드 |

#### 제로트러스트의 기둥 (Pillars)

- **Identity(신원)**: 사용자·서비스 계정의 강력한 인증(MFA), 신원 기반 정책
- **Device(디바이스)**: 디바이스 등록·상태 점검(패치·EDR), 비준수 단말 차단
- **Network/Segmentation(네트워크/분할)**: 마이크로세그멘테이션으로 트래픽을 세분화
- **Application(애플리케이션)**: 애플리케이션 단위 접근 제어, 인라인 인가
- **Data(데이터)**: 데이터 분류·암호화·접근 제어

#### 마이크로세그멘테이션 (Microsegmentation)

네트워크를 워크로드·애플리케이션 단위의 작은 구역으로 잘게 나누고, 구역 간 통신을 기본 차단(default-deny)한 뒤 명시적으로 허용된 트래픽만 통과시키는 기법이다. 한 워크로드가 침해되어도 인접 워크로드로의 횡적 이동을 막아 영향 범위를 줄인다.

#### ZTNA (Zero Trust Network Access)

전통적 VPN을 대체하는 접근 방식으로, "네트워크에 접속" 시키는 대신 "특정 애플리케이션에만" 접근을 중개한다. 사용자는 네트워크 전체가 아닌 인가된 애플리케이션만 볼 수 있어, VPN의 광범위한 내부 노출 문제를 해소한다.

#### 실제 사례: Google BeyondCorp

Google의 **BeyondCorp**는 제로트러스트를 대규모로 적용한 대표 사례다. 사내 네트워크(VPN)에 있다는 사실을 신뢰 근거에서 제거하고, 모든 접근을 사용자 신원 + 디바이스 신뢰도 기반으로 인가한다. 직원은 회사 네트워크 안이든 카페든 동일한 검증 절차를 거치며, 신뢰는 네트워크 위치가 아니라 신원과 디바이스 상태에서 나온다.

---

### 18. RBAC, 최소 권한 & IAM이란?

> 한 줄 답: **RBAC은 역할에 권한을 묶어 주체에 부여하고, 최소 권한(Least Privilege)은 딱 필요한 권한만 주는 원칙이며, IAM은 이 신원·권한을 관리하는 체계다.**

#### RBAC (Role-Based Access Control, 역할 기반 접근 제어)

권한(permission)을 사용자에게 직접 부여하는 대신, **역할(role)** 에 권한을 묶고 사용자에게는 역할을 할당하는 방식이다. "개발자", "운영자", "읽기 전용" 같은 역할에 권한 집합을 정의해 두면, 신규 인원에게 역할만 부여하면 되므로 권한 관리가 단순하고 일관된다. 사용자별로 권한을 일일이 관리하면 규모가 커질수록 권한이 흩어지고 회수 누락이 생긴다.

#### RBAC vs ABAC

| 항목 | RBAC | ABAC (Attribute-Based) |
|---|---|---|
| 결정 기준 | 역할(role) | 속성(attribute) — 사용자·리소스·환경 |
| 정책 예시 | "운영자 역할은 배포 가능" | "부서=재무 AND 시간=업무시간 AND 위치=사내" |
| 유연성 | 낮음, 단순 | 높음, 세밀 |
| 관리 복잡도 | 낮음 | 높음 |
| 적합 환경 | 역할이 명확한 조직 | 동적·컨텍스트 기반 인가 |

#### 최소 권한 원칙 (Principle of Least Privilege, PoLP)

각 주체(사용자·서비스·프로세스)에게 업무 수행에 필요한 **최소한의 권한만** 부여하는 원칙이다. 과도한 권한은 곧 공격 표면이다 — 계정이 탈취되거나 오용될 때 피해 범위가 권한 범위만큼 커진다. "혹시 몰라서" 부여한 광범위한 권한(over-privileged access)은 가장 흔한 보안 결함 중 하나다.

#### 직무 분리 (Separation of Duties, SoD)

한 사람이 민감한 작업의 전 과정을 단독으로 수행하지 못하도록 권한을 나누는 원칙이다. 예: 배포를 요청하는 사람과 승인하는 사람을 분리, 코드 작성자와 프로덕션 머지 승인자를 분리. 내부자 위협과 단일 실수의 영향을 줄인다.

#### IAM (Identity and Access Management, 신원·접근 관리)

"누가(Identity) 무엇에(Resource) 어떤 권한으로(Permission) 접근하는가"를 중앙에서 정의·집행·감사하는 체계다. 인증(Authentication, 신원 확인)과 인가(Authorization, 권한 부여)를 포괄하며, AWS IAM·GCP IAM·Azure AD 같은 클라우드 IAM이 대표적이다. RBAC·최소 권한·직무 분리는 모두 IAM 안에서 구현되는 정책이다.

#### Kubernetes RBAC 예시

Kubernetes는 `Role`(네임스페이스 범위) / `ClusterRole`(클러스터 범위)에 권한을 정의하고, `RoleBinding` / `ClusterRoleBinding`으로 주체에 연결한다. 아래는 `default` 네임스페이스에서 Pod를 읽기만 할 수 있는 최소 권한 예시다.

```yaml
# Role: default 네임스페이스의 Pod 에 대한 읽기 권한만 정의
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
  - apiGroups: [""]            # "" 는 core API 그룹
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
---
# RoleBinding: 위 Role 을 특정 사용자에게 연결
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: jane             # 실제 사용자 식별자 (예시 값)
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

#### 과도한 권한의 위험 (Over-Privileged Access Risk)

`cluster-admin` 같은 광범위한 역할을 서비스 계정에 무심코 부여하면, 그 워크로드가 침해됐을 때 클러스터 전체가 노출된다. 권한은 "필요할 때 추가" 하는 방향(deny-by-default)으로 설계하고, 정기적으로 미사용 권한을 회수(권한 검토, access review)해야 한다.

---

### 19. mTLS & PKI란?

> 한 줄 답: **mTLS는 클라이언트·서버가 인증서로 서로를 인증하는 양방향 TLS이고, PKI는 인증서 발급·검증·폐기를 관리하는 신뢰 체계(CA)다.**

#### TLS vs mTLS

**TLS(Transport Layer Security)** 는 클라이언트–서버 간 통신을 암호화하고 서버의 신원을 인증하는 표준 프로토콜이다. 일반적인 HTTPS는 **단방향(one-way)** TLS로, 클라이언트는 서버 인증서를 검증하지만 서버는 클라이언트의 신원을 인증서로 확인하지 않는다.

**mTLS(mutual TLS, 상호 TLS)** 는 양쪽 모두 인증서를 제시하고 **상호(mutual)** 검증하는 방식이다. 서버가 클라이언트를, 클라이언트가 서버를 인증서로 검증하므로, 신뢰된 인증서를 가진 워크로드만 서로 통신할 수 있다.

| 항목 | TLS (단방향) | mTLS (상호) |
|---|---|---|
| 서버 인증 | O | O |
| 클라이언트 인증 | X (별도 방식) | O (인증서로) |
| 주 사용처 | 웹/브라우저 HTTPS | 서비스 간 통신, 제로트러스트 |

#### X.509 인증서

인증서의 표준 포맷으로, 공개키와 그 소유자(subject) 정보, 발급자(issuer), 유효기간, 서명을 담는다. 통신 상대는 인증서의 서명을 검증해 "이 공개키가 정말 이 주체의 것" 임을 신뢰한다.

#### CA & 신뢰 체인 (Chain of Trust)

- **CA(Certificate Authority, 인증 기관)**: 인증서를 발급·서명하는 신뢰 기관
- **Root CA**: 신뢰의 최상위 앵커. 자체 서명(self-signed)되며 OS·브라우저에 사전 탑재
- **Intermediate CA(중간 CA)**: Root가 서명한 CA로, 실제 발급은 보통 중간 CA가 담당
- **신뢰 체인**: `End-entity 인증서 → Intermediate CA → Root CA`로 이어지는 서명 사슬. 검증자는 이 체인을 따라 올라가 신뢰된 Root에 도달하면 인증서를 신뢰한다.

#### PKI (Public Key Infrastructure, 공개키 기반구조) 구성요소

- **CA**: 인증서 발급·서명
- **RA(Registration Authority)**: 발급 요청자의 신원 확인
- **인증서 저장소/배포**: 발급된 인증서 보관·배포
- **CRL / OCSP**: 폐기된 인증서 목록(Certificate Revocation List) 및 실시간 폐기 상태 확인(OCSP)

#### 인증서 교체 & 만료 (Rotation / Expiry)

인증서에는 유효기간이 있어 만료 전에 교체(rotation)해야 한다. 만료된 인증서를 방치하면 통신 전체가 끊기는 대형 장애로 이어진다. 짧은 수명(short-lived) 인증서 + 자동 교체가 모범 사례이며, cert-manager 같은 도구가 Kubernetes에서 발급·갱신을 자동화한다.

#### 서비스 메시에서의 mTLS

Istio·Linkerd 같은 서비스 메시는 각 Pod에 사이드카 프록시를 주입해 서비스 간 트래픽을 **자동으로 mTLS**로 암호화·인증한다. 애플리케이션 코드 수정 없이 메시가 인증서 발급·교체·검증을 대신 처리하므로, 클러스터 내부(east-west) 트래픽 전체에 상호 인증을 손쉽게 적용할 수 있다.

#### 제로트러스트와 east-west 트래픽

제로트러스트는 "내부 네트워크라도 신뢰하지 않는다" 고 보므로, 서비스 간(east-west) 통신도 반드시 인증·암호화되어야 한다. mTLS는 각 워크로드에 검증 가능한 신원(인증서)을 부여하고 모든 내부 통신을 암호화하여, 제로트러스트의 "명시적 검증" 원칙을 네트워크 레이어에서 실현하는 핵심 수단이다.

---

### 20. OAuth 2.0 & OIDC란?

> 한 줄 답: **OAuth 2.0은 권한 위임(인가) 프로토콜로 액세스 토큰을 발급하고, OIDC는 그 위에 신원 계층(ID 토큰)을 더해 인증까지 제공한다.**

#### 인가(OAuth) vs 인증(OIDC)

- **OAuth 2.0**은 **인가(Authorization)** 프레임워크다. "이 애플리케이션이 사용자를 대신해 특정 리소스에 접근해도 되는가"를 위임하는 데 초점이 있다. 사용자의 비밀번호를 제3자 앱에 노출하지 않고, 제한된 권한의 토큰을 발급한다.
- **OIDC(OpenID Connect)** 는 OAuth 2.0 위에 얹은 얇은 **인증(Authentication)** 계층이다. "이 사용자가 누구인가"를 검증하고, 신원 정보를 담은 **ID Token**을 추가로 발급한다.

| 항목 | OAuth 2.0 | OIDC |
|---|---|---|
| 주 목적 | 인가 (Authorization) | 인증 (Authentication) |
| 답하는 질문 | "무엇에 접근 가능한가" | "이 사용자가 누구인가" |
| 발급 토큰 | Access Token, Refresh Token | + ID Token (JWT) |
| 기반 | 독립 표준 | OAuth 2.0의 확장 |
| 대표 용도 | API 접근 위임 | SSO 로그인, 신원 확인 |

#### 주요 Grant Type (인가 방식)

- **Authorization Code + PKCE**: 가장 권장되는 방식. 사용자가 인가 서버에서 로그인 후 임시 코드(authorization code)를 받고, 이를 다시 토큰으로 교환한다. **PKCE(Proof Key for Code Exchange)** 는 코드 가로채기를 막는 확장으로, SPA·모바일 등 공개 클라이언트에서 필수다.
- **Client Credentials**: 사용자 없이 **서버 간(machine-to-machine)** 통신에 쓴다. 클라이언트 ID/시크릿으로 직접 토큰을 받는다.

> 참고: Implicit / Resource Owner Password Credentials grant는 보안상 권장되지 않아 사실상 폐기(deprecated) 수순이다.

#### 토큰 종류

- **Access Token**: 리소스 접근에 사용하는 수명이 짧은 토큰이다.
- **Refresh Token**: Access Token이 만료되면 재발급받기 위한 수명이 긴 토큰. 안전하게 보관해야 한다.
- **ID Token**: OIDC가 추가하는 토큰으로 사용자 신원 정보(claims)를 담으며, 형식은 **JWT(JSON Web Token)** 다.

#### Scope (스코프)

토큰이 허용하는 권한의 범위다. 예: `openid profile email`, `read:repo`. 최소 권한 원칙을 OAuth 레이어에서 구현하는 수단으로, 앱은 필요한 최소 스코프만 요청해야 한다.

#### SSO·JWT 와의 관계

OIDC의 ID Token은 다른 항목에서 다룬 **JWT** 형식 그 자체로, `header.payload.signature` 구조에 사용자 claims(`sub`, `email`, `exp` 등)를 담는다. 또한 OIDC는 다른 항목에서 다룬 **SSO**를 구현하는 현대 표준으로, 하나의 신원 제공자(IdP) 로그인으로 여러 애플리케이션에 인증을 전파한다.

---

### 21. Secret Management(시크릿 관리)란?

> 한 줄 답: **비밀번호·API 키·인증서 같은 시크릿을 코드에서 분리해 안전하게 저장·교체·접근 제어하는 것으로, Vault·AWS Secrets Manager 등을 쓴다.**

#### 하드코딩 시크릿 안티 패턴

API 키·DB 비밀번호·토큰 같은 시크릿을 소스 코드·설정 파일·컨테이너 이미지에 그대로 박아 넣는 것은 가장 흔하고 위험한 안티 패턴이다. 한 번 git에 커밋되면 히스토리에 영구히 남아, 나중에 파일을 지워도 노출된다. **시크릿은 절대 git에 커밋하지 않는다**가 첫 번째 규칙이다.

#### HashiCorp Vault

시크릿을 중앙에서 저장·발급·감사하는 대표 도구다.

- **Static Secrets(정적 시크릿)**: 미리 저장해 둔 값(예: API 키)을 인가된 주체에게 제공
- **Dynamic Secrets(동적 시크릿)**: 요청 시점에 **즉석으로 생성**하는 단명 시크릿. 예를 들어 DB 접근 요청 시 그 자리에서 임시 DB 계정을 만들고, 일정 시간 뒤 자동 폐기한다.
- **Lease & Rotation(임대/교체)**: 모든 시크릿에 임대 기간(lease)을 부여하고, 만료 시 자동 교체·폐기한다. 시크릿이 노출돼도 수명이 짧아 피해가 제한된다.

#### Kubernetes Sealed Secrets

Kubernetes 기본 `Secret`은 etcd에 base64(평문 수준)로 저장되므로 git에 그대로 올릴 수 없다. **Sealed Secrets(Bitnami)** 는 시크릿을 클러스터 컨트롤러의 공개키로 암호화해 `SealedSecret` 리소스로 만든다 — 이 암호문은 **git에 안전하게 커밋** 할 수 있고, 클러스터 안의 컨트롤러만 복호화해 실제 `Secret`으로 변환한다. GitOps와 잘 어울린다.

#### External Secrets Operator (ESO)

Kubernetes 외부의 시크릿 저장소(Vault, AWS Secrets Manager, GCP Secret Manager 등)를 **단일 진실 공급원(SSOT)** 로 두고, 그 값을 Kubernetes `Secret`으로 자동 동기화하는 오퍼레이터다. 시크릿 원본은 클러스터 밖에 두고, Kubernetes는 참조만 한다.

#### 저장 시 암호화 & KMS (Encryption at Rest)

저장된 데이터를 암호화하여 디스크·백업이 탈취돼도 평문이 노출되지 않게 한다. **KMS(Key Management Service)** 는 암호화 키 자체를 안전하게 생성·보관·교체하는 서비스(AWS KMS, GCP Cloud KMS 등)로, 데이터는 데이터 키로 암호화하고 그 데이터 키는 다시 KMS의 마스터 키로 암호화하는 **봉투 암호화(envelope encryption)** 가 일반적이다.

#### 교체 정책 (Rotation Policy)

시크릿을 주기적으로(또는 노출 의심 시 즉시) 교체하는 정책이다. 자동 교체를 기본으로 하고, 짧은 수명 + 동적 시크릿을 결합하면 "탈취된 시크릿의 유효 시간"을 최소화할 수 있다.

> 핵심 원칙: **시크릿은 절대 git에 커밋하지 않는다.** 실수로 커밋했다면 즉시 해당 시크릿을 폐기·교체하고, 히스토리에서 제거하더라도 이미 노출된 것으로 간주한다.

---

### 22. Supply Chain Security & DevSecOps란?

> 한 줄 답: **코드·의존성·빌드·배포 전 과정의 무결성을 검증(SBOM·서명·스캔)하고 보안을 파이프라인 앞단으로 당기는(Shift-Left) DevSecOps로 공급망 공격을 막는다.**

#### DevSecOps & Shift-Left

**DevSecOps**는 보안(Security)을 DevOps 파이프라인의 별도 마지막 관문이 아니라 개발 전 과정에 통합하는 문화·실천이다. 핵심은 **shift-left** — 보안 검증을 배포 직전이 아닌 개발 초기(코딩·빌드 단계)로 앞당겨, 결함을 더 싸고 빠르게 잡는 것이다. 보안을 "모두의 책임"으로 두고 자동화로 파이프라인에 녹인다.

#### SBOM (Software Bill of Materials, 소프트웨어 자재 명세서)

소프트웨어가 포함한 모든 구성요소·의존성·버전을 나열한 "성분표"다. 어떤 라이브러리가 어느 버전으로 들어갔는지 알아야, 신규 취약점(CVE)이 공개됐을 때 영향 범위를 즉시 파악할 수 있다. 표준 포맷으로 **CycloneDX**와 **SPDX**가 널리 쓰인다.

#### SLSA (Supply-chain Levels for Software Artifacts)

공급망 무결성을 단계로 정의한 프레임워크다. 빌드가 변조되지 않았음을 점점 강하게 보증하는 레벨(SLSA v1.0 Build 트랙 기준 L0 → L3)로 구성된다.

- **L1**: 빌드 과정 문서화, provenance(출처 증명) 생성
- **L2**: 호스팅된 빌드 서비스 + 서명된 provenance
- **L3**: 위변조 방지(hardened) 빌드 플랫폼, 출처 위조 차단
- (참고) 2인 검토·재현 가능 빌드를 요구하던 L4는 v0.1에만 있었고 v1.0에서 제거되었다

#### Sigstore / cosign — 서명 & Provenance

**Sigstore**는 소프트웨어 아티팩트(컨테이너 이미지 등)에 서명하고 검증하는 오픈소스 생태계다. `cosign`으로 이미지에 서명하면 "이 이미지가 정말 우리 파이프라인에서 나왔다"는 **provenance(출처 증명)** 를 검증할 수 있어, 변조·위조 이미지의 배포를 막는다. 키 없는(keyless) 서명도 지원한다.

#### 보안 스캐닝 종류

| 종류 | 풀네임 | 검사 시점/대상 | 한 줄 설명 |
|---|---|---|---|
| **SAST** | Static Application Security Testing | 소스 코드 (실행 X) | 코드를 정적 분석해 취약 패턴 탐지 |
| **DAST** | Dynamic Application Security Testing | 실행 중인 앱 (블랙박스) | 외부에서 실제 공격을 모사해 취약점 탐지 |
| **SCA** | Software Composition Analysis | 오픈소스 의존성 | 사용 중인 라이브러리의 알려진 CVE 점검 |
| **IAST** | Interactive Application Security Testing | 실행 중인 앱 내부 계측 | SAST+DAST 혼합, 런타임에 코드 흐름까지 관찰 |

#### CVE & CVSS

- **CVE(Common Vulnerabilities and Exposures)**: 공개된 취약점에 부여하는 **고유 식별자**다. 형식은 `CVE-YYYY-NNNN…` (일련번호 4자리 이상) (예: `CVE-2021-44228`). 전 세계가 같은 ID로 같은 취약점을 가리킬 수 있게 한다.
- **CVSS(Common Vulnerability Scoring System)**: 취약점의 심각도를 **0.0 ~ 10.0** 점수로 정량화한다. 점수대별 등급:

| CVSS 점수 | 심각도 (Severity) |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

#### OWASP Top 10

**OWASP(Open Worldwide Application Security Project)** 가 정기적으로 발표하는, 웹 애플리케이션에서 가장 위험하고 흔한 10대 보안 위험 목록이다(예: Broken Access Control, Injection, Cryptographic Failures 등). 웹 보안의 사실상 체크리스트로, DevSecOps 파이프라인의 스캐닝·코드 리뷰 기준으로 널리 활용된다.

---

<br/>

## 참고 자료

- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Microsoft: What is Zero Trust?](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [SLSA Framework](https://slsa.dev/)
- [HashiCorp Vault 공식 문서](https://developer.hashicorp.com/vault/docs)
- [← KR_IT용어.md로 돌아가기](KR_IT용어)
