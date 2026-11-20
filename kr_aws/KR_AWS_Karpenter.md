# AWS Karpenter on EKS (Terraform + Helm 2계층)

> 프로덕션 EKS에서 Cluster Autoscaler를 Karpenter로 교체한 실전 구성. 면접에서 풀어 말하기 좋은 Q&A 형식으로 정리.

---

### Q1. Cluster Autoscaler 대신 Karpenter를 쓰는 이유는?

> 한 줄 답: **CA는 ASG(노드 그룹) 단위로 desired count만 올리는 방식이라 노드 그룹을 잘게 쪼개 운영해야 하지만, Karpenter는 펜딩 파드를 직접 보고 EC2 Fleet으로 딱 맞는 노드를 띄워 노드 그룹 자체가 필요 없다.**

- **CA**: 인스턴스 타입을 고정한 ASG를 미리 만들고, 파드가 펜딩이면 ASG desired를 올림 → 인스턴스 형태·taint·AZ별로 노드 그룹이 잘게 쪼개지고 균형 유지 부담.
- **Karpenter**: 펜딩 파드의 request·affinity·toleration을 보고 EC2 Fleet API로 수초 만에 최적 노드 프로비저닝. bin-packing으로 노드 수를 줄이고, consolidation으로 놀고 있는 노드를 회수하며, 스팟 중단 경고를 받아 미리 드레인.

---

### Q2. 구성을 어떻게 분리했나? (소유권 분리)

> 두 계층을 잇는 **계약은 문자열 2개**가 전부 — 노드 IAM 역할 이름, 중단 큐 이름.

| 계층 | 도구 | 담당 |
|------|------|------|
| Layer 1 (AWS 인프라) | Terraform | 컨트롤러/노드 IAM 역할, SQS 중단 큐, EventBridge 규칙, 디스커버리 태그, EKS access entry |
| Layer 2 (클러스터 내부) | Helm/helmfile | Karpenter 컨트롤러 차트 + EC2NodeClass·NodePool 커스텀 리소스 |

- 인터페이스가 작아 AWS 변경과 클러스터 내부 변경을 **별도 PR로 분리 리뷰** 가능.
- always-on 워크로드(Karpenter 컨트롤러 자신, 핵심 애드온, 모니터링)는 **매니지드 노드 그룹**에 그대로 둔다 — 컨트롤러가 자기가 올라간 노드를 스스로 드레인하는 상황 방지. 잠깐 떴다 사라지는 워크로드(CI, 게임 세션)만 Karpenter에 맡김.

---

### Q3. Karpenter 인증은 IRSA vs Pod Identity 중 무엇을 골랐나?

> **Pod Identity**. 구성을 가장 크게 단순화하는 선택.

- **IRSA**: OIDC 프로바이더 + issuer/sub를 고정하는 trust policy JSON + SA의 `role-arn` 어노테이션 필요.
- **Pod Identity**: `aws_eks_pod_identity_association` 하나면 끝. trust policy는 정적 principal `pods.eks.amazonaws.com` 하나라 **OIDC issuer가 안 박혀 같은 역할을 여러 클러스터에서 재사용** 가능. 컨트롤러 SA에는 어노테이션도 불필요.
- 모듈 플래그: `create_pod_identity_association = true`, `node_iam_role_use_name_prefix = false`(역할명 뒤 random suffix 제거 → `Karpenter-<cluster_name>`).
- `enable_inline_policy = true` — 컨트롤러 권한 세트가 managed policy 한계(6,144자)를 넘어, 인라인 정책(10,240자)으로 붙임.

---

### Q4. 스팟 인스턴스 중단에 어떻게 대응하나?

> AWS가 스팟 회수 약 2분 전 보내는 경고를 **SQS + EventBridge**로 받아 미리 graceful drain.

- `aws_sqs_queue "Karpenter-<cluster>"`를 컨트롤러가 폴링. 큐 정책은 `events/sqs.amazonaws.com`에 SendMessage 허용, non-TLS(`aws:SecureTransport=false`) 거부.
- EventBridge 규칙 5종 → 큐: Spot Interruption Warning / Rebalance Recommendation / Instance State-change / AWS Health Event / Capacity Reservation Interruption.
- 이벤트 발생 시 컨트롤러가 곧 사라질 노드를 cordon + drain → 파드를 멀쩡한 노드로 이전. CI를 스팟에서 안심하고 돌릴 수 있는 근거.

---

### Q5. NodePool 전략을 워크로드별로 어떻게 다르게 잡았나?

> 핵심: **장애를 얼마나 견딜 수 있는지에 맞춰 용량 타입을 고른다.**

| | build (CI) | game (라이브 세션) |
|---|---|---|
| capacity-type | SPOT | ON_DEMAND |
| instance-family | c7g/c6g/m7g/m6g (멀티 패밀리) | c7g |
| consolidationPolicy | WhenEmptyOrUnderutilized(기본) | WhenEmpty |
| 보호 | taint `dedicated=build` 전용 | 파드에 `karpenter.sh/do-not-disrupt: "true"` |
| limit | cpu 24 | cpu 12 |

- **build**: 일회성·재시작 안전 → 100% 스팟. 멀티 패밀리로 한 스팟 풀 고갈 시 다른 ARM 풀로 폴백 → 빌드 안 밀림. 끝나면 0으로 축소.
- **game**: 세션 중 스팟 회수=유저 강제 끊김이라 온디맨드. `WhenEmpty`로 세션 있는 노드 절대 evict 안 함 + `do-not-disrupt`로 자발적 중단 제외. 대가는 0→1 콜드 스타트 1~2분.
- 풀 추가는 템플릿 안 건드리고 `nodePools` 리스트에 항목 하나만 더하면 됨(데이터 드리븐).

---

### Q6. consolidation 정책 `WhenEmpty` vs `WhenEmptyOrUnderutilized` 차이는?

| | WhenEmpty | WhenEmptyOrUnderutilized |
|---|---|---|
| 회수 대상 | 파드 0개 노드만 | 빈 노드 + 저활용 노드 |
| 동작 | 빈 노드 삭제만 | 빈 노드 삭제 + 다중 노드 통합 + 큰 노드→작은 노드 교체 |
| 돌던 파드 | 절대 안 건드림 | 가끔 재배치(중단 이벤트) |
| 잉여 노드 | 영구 잔존 가능 | 적극 회수 |

- `WhenEmpty`는 소극적(우연히 빈 노드만 치움), `WhenEmptyOrUnderutilized`는 적극적(불필요 노드를 합쳐 없앰) → "최적 노드 유지"에 권장되는 선택.
- 단점인 "가끔 재배치"는 `consolidateAfter: 5m`(노드에 Pod가 추가·제거되지 않은 채 5분이 지나야 통합 후보가 됨)으로 churn 억제. 라이브 워크로드는 `replica 2 + PDB minAvailable:1` 조합으로 중단을 최소화.

---

### Q7. EC2NodeClass/NodePool CRD 부트스트랩 문제와 운영은?

- **닭-달걀 문제**: CR 릴리스가 EC2NodeClass·NodePool을 배포하는데, `helmfile diff`가 그 kind를 API 서버에 물어봄 → CRD 미설치면 diff 실패.
- **해법**: helmfile `prepare` 훅에서 `karpenter-crd` OCI 차트를 server-side-apply로 먼저 깔아 둠. CI lint는 `HELMFILE_SKIP_CLUSTER_HOOKS=1`로 훅 스킵, CR 릴리스는 `needs: [karpenter]`로 컨트롤러 후순위 보장. CRD는 apply마다 컨트롤러 버전과 동기화돼 별도 업그레이드 단계 불필요.
- **디버깅 핵심은 `nodeclaim`**: "이 요구사항으로 EC2 노드 하나 요청했다"는 Karpenter 기록. NodeClaim이 없으면 파드가 어느 NodePool에도 매칭 안 된 것, NodeClaim은 있는데 Ready로 안 가면 AWS launch 문제(용량/서브넷/IAM).
- 평소 워크플로: `helmfile -e prod {lint,diff,apply}` + `kubectl get nodepool/ec2nodeclass/nodeclaim`.

---

<br/>

→ [목록으로 돌아가기](KR_AWS)
