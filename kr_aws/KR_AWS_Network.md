# AWS Network ACL vs Security Group

> Stateful Security Group과 Stateless Network ACL의 동작 차이와 VPC 트래픽 흐름을 면접 Q&A로 정리.

---

### Q6. Network ACL과 Security Group의 차이는?

> 한 줄 답: **Security Group은 인스턴스 단위 Stateful 방화벽(허용 규칙만·아웃바운드 응답 자동 허용·모든 규칙 평가), Network ACL은 서브넷 단위 Stateless 방화벽(허용·거부 모두 지원·번호순 평가·응답 규칙 별도 정의)이다.**

| Security Group(Stateful)                   | AWS Network ACL(Stateless)                    |
|--------------------------------------------|-----------------------------------------------|
| 인스턴스 기준 적용(1차 보안 계층)                | 서브넷 기준 적용(2차 보안 계층)               |
| 룰에 대한 허용 규칙만 지원                     | 룰에 대한 허용 및 거부 규칙 지원               |
| 아웃바운드 요청에 대한 응답 자동 허용            | 아웃바운드 요청에 대한 응답 규칙 정의 필요    |
| 등록된 모든 규칙을 평가하여 트래픽 허용           | 등록된 규칙의 번호순으로 트래픽 허용 및 거부   |
| 특정 그룹을 지정시에만 Instance에 적용됨        | 설정된 서브넷 하단의 모든 Instance에 자동 적용됨 |

```mermaid
flowchart TB
    subgraph Region
        subgraph VPC ["VPC (10.0.0.0/16)"]

            IGW((("Internet Gateway")))

            Router[("Router")]

            IGW <--> Router

            subgraph Subnet1 ["Subnet"]
                SG1["Security Group"]
                EC2_1A(["EC2"])
                EC2_1B(["EC2"])
                SG1 <--> EC2_1A
                SG1 <--> EC2_1B
            end

            subgraph Subnet2 ["Subnet"]
                SG2["Security Group"]
                EC2_2A(["EC2"])
                EC2_2B(["EC2"])
                SG2 <--> EC2_2A
                SG2 <--> EC2_2B
            end

            RouteTable1["Route Table"]
            RouteTable2["Route Table"]

            ACL1[("Network ACL")]
            ACL2[("Network ACL")]

            Router <--> RouteTable1 <--> ACL1 <--> Subnet1
            Router <--> RouteTable2 <--> ACL2 <--> Subnet2
        end
    end
```

#### 제한 사항

- Network ACL
  - 1개의 VPC에 Network ACL은 최대 200개 까지 생성 가능
  - 1개의 Network ACL에 등록 가능한 규칙은 기본 거부 규칙을 포함하여 인바운드 최대 20개, 아웃바운드 최대 20개 등록 가능. 한도는 최대 40개까지 늘릴 수 있으나 추가 규칙을 처리하기 위해 워크로드가 증가되어 네트워크 성능에 영향을 줄 수 있음

- Security Group
  - 1개의 VPC에 Security Group은 최대 2500개 까지 생성 가능
  - Security Group별 인바운드 규칙은 최대 60개, 아웃바운드 규칙은 최대 60개 등록 가능
  - 1개의 Instance Network Interface에 설정할 수 있는 SG는 최대 5개 설정 가능

<br/>

→ [목록으로 돌아가기](KR_AWS)
