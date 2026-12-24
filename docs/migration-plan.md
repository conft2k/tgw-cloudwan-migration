# 마이그레이션 계획

이 문서는 서울의 Transit Gateway(TGW) 네트워크를 AWS Cloud WAN으로 옮기는 단계적 계획이다. 이전과 함께 오레곤 리전을 추가하고, DEV↔PROD 검사와 인터넷 출구를 리전마다 공유 VPC(Inspection·Egress)로 모은다. 작업은 단계 00부터 60까지 10단계이고, 단계마다 바꾸는 것, 확인 방법, 되돌리는 방법을 정해 둔다. 사전 구축 단계(10\~32)는 서울 기존 서비스에 영향이 없다. 서비스 영향은 인터넷 출구 전환(35)에서 기존 인터넷 연결이 끊기는 것과, VPC 전환(40)에서 수 초\~최대 약 1분 30초 끊기는 것이다.

실제 AWS 랩에서 이 절차를 처음부터 끝까지 세 번 실행해 확인했다(2026-12-17, 2026-12-18 두 번). 결과 상세는 [검증 결과](results.md)에 있다.

## 이 문서를 읽는 방법

- 리소스 이름과 IP는 랩 설계 규칙을 따른다. 표에서는 `cwlab-` 접두어를 뺀다. 예를 들어 `apne2-insp-fw`는 `cwlab-apne2-insp-fw`다.
- 근거 수준은 세 가지로 표시한다.
    - **확인됨**: 공식 문서에 근거가 있다.
    - **추정**: 구조상 추론했거나 2차 자료에서 왔다.
    - **예상**: 랩에서 재서 확정할 값이다.
- **B 집합**은 서울 기존 서비스를 대표하는 흐름 E1, E2, N1, N2, N3(5.1절)이다. 모든 단계에서 B 집합 프로브를 계속 돌린다. "서울 영향"은 B 집합이 끊긴 시간으로 판단한다.
- "확인 항목 N"은 랩에서 직접 확인할 사항이다. 목록은 부록 A에 있다.

## 1. 현재 구성(AS-IS)

![단계 00: 서울 현재 환경(AS-IS)](diagrams/stage00.png)

서울에는 PROD VPC 2개(prod1·prod2)와 DEV VPC 2개(dev1·dev2)가 있다. 환경마다 TGW가 하나씩 있고, VPC마다 자기 ANFW와 NAT로 인터넷에 나간다. 각 VPC의 라우트는 다음과 같다.

| 위치 | 목적지 | 대상 |
|---|---|---|
| workload-rt-a/c | `10.0.0.0/8` | 환경별 TGW |
| workload-rt-a/c | `0.0.0.0/0` | 같은 AZ의 VPC ANFW 엔드포인트 |
| firewall-rt-a/c | `0.0.0.0/0` | 같은 AZ의 NAT |
| public-rt-a/c | `0.0.0.0/0` | IGW |
| public-rt-a/c | 같은 AZ workload 서브넷(예: `10.11.11.0/24`) | 같은 AZ의 ANFW 엔드포인트 |
| attach-rt(1개) | `10.0.0.0/8` | 환경별 TGW |

- TGW는 기본 연결과 전파를 끄고 쓴다. `prod-tgwrt`에는 prod1·prod2를, `dev-tgwrt`에는 dev1·dev2를 연결하고 전파한다. 정적 라우트는 없다. ASN은 65111(prod), 65112(dev)다.
- VPC ANFW 정책은 모든 흐름을 alert로 남기고 차단하지 않는다. 즉 인터넷 egress는 "전부 허용, 로그만 남김"이다.
- 같은 환경 VPC 간 통신은 TGW로 바로 가고 검사하지 않는다. DEV↔PROD는 경로가 없다.

!!! warning "고객 구성이 다르면 절차가 달라진다"
    이 계획은 위 라우팅을 전제로 한다. 특히 VPC 라우트의 `0.0.0.0/0`이 TGW를 가리키거나 TGW에 정적 라우트가 있으면 전환 절차가 달라진다. 작업 전에 고객 구성을 확인한다.

## 2. 목표 구성

### 2.1 구성도

목표 구성은 권장안인 **분리안**(Inspection VPC와 Egress VPC를 나눔, single-hop, 검사 리전 `us-west-2`)이다. 근거는 4.4절에 있다.

![목표 구성(분리안): 서울](diagrams/separated-seoul.png)

![오레곤 구성(단계 20에서 만든 뒤 바뀌지 않는다)](diagrams/oregon.png)

- 서울·오레곤 워크로드 VPC는 Cloud WAN VPC 어태치먼트(cwatt)로 코어 네트워크에 붙는다. 세그먼트는 `prod`와 `dev`다.
- DEV↔PROD 흐름은 네트워크 기능 그룹(NFG) `inspection`의 Inspection VPC를 지난다(send-via).
- 인터넷 흐름은 NFG `egress`의 Egress VPC를 지난다(send-to). Egress VPC는 Regional NAT Gateway를 쓴다.
- 기존 TGW와 VPC별 ANFW·NAT·IGW는 단계 50에서 지운다.

!!! note "send-via, send-to, single-hop, dual-hop"
    - **send-via**: 세그먼트 사이 흐름(여기서는 DEV↔PROD)을 NFG를 거쳐 보낸다. 양방향이므로 동작 하나로 dev→prod와 prod→dev를 모두 덮는다.
    - **send-to**: 세그먼트에서 다른 세그먼트에 없는 목적지(인터넷)로 가는 흐름을 NFG로 보낸다. 세그먼트 라우트 테이블에 NFG를 가리키는 `0.0.0.0/0`이 생긴다.
    - **dual-hop**: 리전 간 흐름을 출발 리전과 도착 리전의 NFG에서 각각 검사한다.
    - **single-hop**: 리전 간 흐름을 한 리전의 NFG에서만 검사한다. `with-edge-overrides`로 어느 리전에서 검사할지 정한다.

### 2.2 Cloud WAN 정책

코어 네트워크 정책은 기본 정책(`base`)에 `segment-actions`만 더한 프로필 여섯 개로 관리한다. 어태치먼트는 `segment` 태그로 세그먼트나 NFG에 들어간다. 그래서 정책 프로필을 바꿔도 어태치먼트와 태그는 그대로다.

`base`(단계 10):
```json
{
  "version": "2026.10",
  "core-network-configuration": {
    "asn-ranges": ["64600-64609"],
    "edge-locations": [
      { "location": "ap-northeast-2", "asn": 64601 },
      { "location": "us-west-2", "asn": 64602 }
    ]
  },
  "segments": [
    { "name": "prod", "require-attachment-acceptance": false, "isolate-attachments": false },
    { "name": "dev",  "require-attachment-acceptance": false, "isolate-attachments": false }
  ],
  "network-function-groups": [
    { "name": "inspection", "require-attachment-acceptance": false },
    { "name": "egress",     "require-attachment-acceptance": false }
  ],
  "attachment-policies": [
    { "rule-number": 100, "condition-logic": "and",
      "conditions": [{ "type": "tag-value", "operator": "equals", "key": "segment", "value": "inspection" }],
      "action": { "add-to-network-function-group": "inspection" } },
    { "rule-number": 110, "condition-logic": "and",
      "conditions": [{ "type": "tag-value", "operator": "equals", "key": "segment", "value": "egress" }],
      "action": { "add-to-network-function-group": "egress" } },
    { "rule-number": 200,
      "conditions": [{ "type": "tag-exists", "key": "segment" }],
      "action": { "association-method": "tag", "tag-value-of-key": "segment" } }
  ]
}
```

| 프로필 | send-via(dev↔prod) | send-to(prod, dev 각각) |
|---|---|---|
| `dual` | `mode: dual-hop`, via `inspection`, override 없음 | via `egress` |
| `single-usw2` | `mode: single-hop`, via `inspection`, override `[["ap-northeast-2","us-west-2"]]` → `us-west-2` | via `egress` |
| `single-apne2` | 위와 같고 `use-edge-location`만 `ap-northeast-2` | via `egress` |
| `integrated-usw2` | `single-usw2`와 같음 | via `inspection` |
| `integrated-apne2` | `single-apne2`와 같음 | via `inspection` |

예를 들어 `single-usw2`의 send-via는 다음과 같다.
```json
{ "action": "send-via", "segment": "dev", "mode": "single-hop",
  "when-sent-to": { "segments": ["prod"] },
  "via": { "network-function-groups": ["inspection"],
           "with-edge-overrides": [{ "edge-sets": [["ap-northeast-2", "us-west-2"]],
                                     "use-edge-location": "us-west-2" }] } }
```
send-to는 `{ "action": "send-to", "segment": "prod", "via": { "network-function-groups": ["egress"] } }` 형태로 두고, dev에도 하나 더 둔다.

??? note "정책을 쓸 때 확인한 사항(확인됨)"
    - **`with-edge-overrides` 문법.** `edge-sets`와 `use-edge-location`으로 쓴다. NFG가 짝을 이룬 두 edge 모두에 어태치먼트를 가지고 있을 때 지정한 edge로 보낸다.
    - **NFG 어태치먼트 규칙.** `condition-logic`은 `and`로 쓴다.
    - **2026.10의 MED 동률 처리.** 리전 간 동률 경로를 기본 MED로 정하는데, NFG에서는 이 값을 보거나 바꿀 수 없다. 기존 core network를 2026.10으로 올리면 경로가 한 번 옮겨질 수 있다. 새로 만드는 core network는 해당하지 않는다.
    - **자동 수락의 부작용.** `require-attachment-acceptance: false`면 태그가 바뀔 때 어태치먼트가 다른 세그먼트나 NFG로 자동으로 옮겨진다. 그래서 고객 운영에서는 수동 수락을 권장한다(D7).
    - **정책 JSON 작성(추정에 따른 대비).** provider data source의 버전 검증이 2026.10을 받지 못할 수 있다. 그래서 `jsonencode`로 정책을 만들어 `aws_networkmanager_core_network_policy_attachment`에 넘긴다.
    - **networkmanager API.** 홈 리전 us-west-2의 API를 쓴다. provider 리전 설정은 구축 전에 확인한다.

## 3. 단계별 절차

### 3.1 전환 원리: 경로 우선순위

이 계획은 "새 경로를 먼저 만들고, 우선순위가 낮아 쓰이지 않다가, 기존 경로를 빼는 순간 넘어가게" 하는 방식이다. 이것이 가능한 이유는 두 서비스의 경로 우선순위다(확인됨).

- **TGW.** Cloud WAN에서 받은 경로(TGW 피어링 전파)가 가장 낮다. 그래서 단계 30에서 TGW가 Cloud WAN 경로를 받아도 기존 VPC 전파 경로가 이긴다. 단계 40에서 VPC 전파를 끄는 순간 Cloud WAN 경로로 바뀐다.
- **Cloud WAN.** 같은 리전 VPC 전파가 TGW 피어링보다 높다. 그래서 서울 VPC에 cwatt를 만들면, Cloud WAN에서 그 VPC로 들어오는 방향은 즉시 새 어태치먼트로 옮겨진다. B 집합은 TGW 안에서만 오가므로 영향이 없다.

??? note "우선순위 전체 순서"
    - **TGW**(CIDR이 같을 때): 정적 > 시스템 > prefix list > VPC 전파 > … > TGW 피어링 전파(Cloud WAN). TGW 라우트 테이블에는 우선 경로만 보이고, 예비 경로는 앞선 경로가 빠진 뒤에야 보인다.
    - **Cloud WAN**: 정적 > 시스템 > 같은 리전 VPC 전파 > 동적(local preference → AS path → MED) > … > TGW 피어링·원격 edge.
    - 사전 조사에서는 "어태치먼트 생성은 영향 없음"으로 보았다. 위 순서 때문에 Cloud WAN 쪽에서 들어오는 방향은 생성 즉시 바뀐다. 단계 40-a의 끊김(최대 약 1분 30초)이 이 구간이다.

### 3.2 단계 한눈에 보기

| 단계 | 형태 | 핵심 변경 | B 집합 영향 | 롤백 |
|---|---|---|---|---|
| 00-seoul-asis | 디렉터리 | AS-IS 구축, 기준선 | 기준 | destroy |
| 10-core | 디렉터리 | 글로벌 네트워크, core network, 기본 정책 | 없음 | destroy |
| 20-oregon | 디렉터리 | 오레곤 VPC 6개와 어태치먼트, 리전 내 모드 시험 | 없음 | 정책 되돌림, destroy |
| 25-seoul-shared | 디렉터리 | 서울 insp·egress VPC | 없음 | destroy |
| 30-seoul-peering | 디렉터리 | TGW 피어링 2개, TGW rt 어태치먼트 2개 | 없음(예상, 측정) | destroy 30 |
| 32-mode-trials | 정책과 임시 변경만 | 리전 간 모드 비교, 장애 시험, 결정 | 없음 | 정책 되돌림 |
| 35-seoul-egress | 00 변수 | VPC 0/0: 로컬 ANFW → TGW | 있음: VPC별 인터넷 연결 재설정 | 라우트 되돌림(수 초) |
| 40-seoul-cutover | 디렉터리 + 00 변수 | VPC별 cwatt 생성, 라우트 교체, TGW 전파 해제 | 있음: 40-a에서 전환 VPC로 들어오는 Cloud WAN 경유 흐름 최대 약 1분 30초(랩 실측 4회), 40-b·c는 수 초 | 역순으로 되돌림 |
| 50-seoul-cleanup | 00 변수 + destroy 30 | TGW, VPC ANFW·NAT·IGW 제거 | 없음(트래픽 0 확인 후) | 재구축(되돌리기 어려움) |
| 60-ops-drill | 정책만 | 최종 구성에서 모드·장애 전환 훈련 | 있음(측정이 목적) | 정책 되돌림 |

단계를 이렇게 나눈 이유는 다섯 가지다.

1. 서울 insp·egress VPC를 30 전에 만든다(25). 그래야 서울 DEV↔PROD가 처음부터 서울에서 검사된다.
2. egress 중앙화(35)와 어태치먼트 이전(40)을 나눈다. 한 번에 하면 끊김 원인을 가를 수 없다. 확인 항목 1이 실패하면 35는 40-d로 옮긴다.
3. VPC별 ANFW 제거는 되돌릴 수 없으므로 50으로 미룬다. 40의 롤백 수단(로컬 ANFW·NAT, TGW 어태치먼트)을 남겨 두기 위해서다.
4. 통합안·분리안과 single/dual-hop 비교(32)는 30\~35 사이에 한다. 서울 기존 흐름이 아직 Cloud WAN을 쓰지 않아 서울 영향 없이 리전 간까지 시험할 수 있다.
5. 35 이후 모드를 바꾸면 서울 egress의 공인 IP가 바뀐다(4.4절). 그래서 모드는 32에서 확정하고, 운영 중 전환은 60에서 측정만 한다.

??? note "Terraform 구성과 상태 소유권"
    - **절차 단계와 상태 경계는 다르다.** 35, 50, 60은 디렉터리가 없다. 기존 상태의 변수나 정책 프로필을 바꾸는 단계다. "단계 번호 = 마이그레이션 순서"는 절차 단계에 대한 규칙이다.
    - **정책.** `10-core` 하나가 core network 정책을 가진다. 정책 JSON은 `terraform/policies/` 템플릿으로 두고 변수 `policy_profile`로 고른다. 다른 단계는 정책을 바꾸지 않는다. 어태치먼트 소속은 태그 규칙이 처리하므로 정책이 뒤 단계의 ID에 의존하지 않는다.
    - **서울 VPC 라우트와 TGW 전파.** 00이 계속 가진다(3.3절의 상태판). core network ARN은 `cwan` 값이 하나라도 있을 때만 `count`로 켠 `terraform_remote_state`(10-core)에서 읽는다. 이 구조는 모듈 수정이 필요하다.
    - **remote state 읽기 관계.** 00 → 10은 조건부다(ARN만 읽음). 20과 25는 10을 읽는다. 30과 40은 00과 10을 읽는다. 순환은 없다.

### 3.3 전환 상태판(`seoul_vpc_state`)

서울 VPC의 라우트와 TGW 전파는 VPC별 상태 맵 변수 하나로 바꾼다. 이 변수가 곧 전환 상태판이다. 아래는 dev2만 전환을 끝낸 상태다.

```hcl
seoul_vpc_state = {
  dev2  = { private = "cwan", internet = "cwan", tgw_propagation = false }
  dev1  = { private = "tgw",  internet = "tgw",  tgw_propagation = true }
  prod2 = { private = "tgw",  internet = "local", tgw_propagation = true }
  prod1 = { private = "tgw",  internet = "local", tgw_propagation = true }
}
```

- `private`는 `10.0.0.0/8`의 대상이고 `tgw` 또는 `cwan`이다.
- `internet`은 `0.0.0.0/0`의 대상이고 `local`(VPC ANFW), `tgw`, `cwan` 중 하나다.
- `tgw_propagation`은 그 VPC 어태치먼트의 TGW 라우트 테이블 전파 여부다.

### 단계 00: 기준선 구축(00-seoul-asis)

구성도는 1절의 그림과 같다.

- **바꾸는 것.** 1절의 구성을 만든다. 정책 변경은 없다. 추가로 다음을 만든다.
    - 테스트 EC2의 측정용 `/stream` 경로
    - (권장) 카나리 EC2 `cwlab-apne2-dev2-ec2-c`(`10.14.12.10`, workload-c 서브넷). dev2의 EICE를 같이 쓴다.
    - (선택) TGW Flow Logs. 확인 항목 2에 쓴다.
- **서비스 영향.** 해당 없음(기준선을 잡는 단계).
- **확인 방법.**
    - E1, E2, N1\~N3가 허용된다.
    - I1은 경로가 없어 시간 초과가 나야 한다.
    - 기준 RTT를 기록한다.
    - 측정 도구 자체를 검증한다. 카나리 workload-rt-c의 0/0을 30초 지웠다가 되돌리고, 분석 스크립트가 약 30초 끊김으로 계산하는지 본다.
- **완료 기준.** 위 결과가 나오고 프로브가 1시간 이상 손실 없이 돈다.
- **되돌리는 방법.** destroy.

### 단계 10: Cloud WAN 기본 골격(10-core)

![단계 10: Cloud WAN 기본 골격](diagrams/stage10.png)

- **사전 조건.** core network ASN은 만든 뒤 바꿀 수 없다. 결정 D2를 끝낸 뒤 시작한다.
- **바꾸는 것.** `cwlab-global`과 `cwlab-core`를 만들고 `policy_profile = "base"`로 둔다. 정책에는 세그먼트 prod·dev, NFG inspection·egress, 어태치먼트 규칙만 있고 `segment-actions`는 없다.
- **서비스 영향.** 없음. 서울 리소스와 연결이 없다.
- **확인 방법.**
    - edge 두 곳의 ASN이 64601/64602인지 본다.
    - `get-core-network-policy --alias LIVE`로 적용된 정책을 확인한다.
    - 정책을 적용하는 데 걸린 시간을 잰다(확인 항목 12).
    - 할당량과 정책 버전을 확인한다(확인 항목 9, 10).
    - 어태치먼트 없는 NFG가 들어간 정책이 통과하는지 확인한다.
- **완료 기준.** core network가 AVAILABLE이고, LIVE 정책이 `base`이며, 할당량 값을 기록했다.
- **되돌리는 방법.** destroy 10.

!!! info "비용"
    Cloud WAN edge 고정비 $1.00/시간이 이 단계에서 시작된다.

### 단계 20: 오레곤 구성(20-oregon)

![단계 20: 오레곤 구성(이후 바뀌지 않는다)](diagrams/oregon.png)

- **바꾸는 것.**
    - 오레곤 prod1·prod2·dev1·dev2(`10.21`\~`10.24`)를 만든다. workload와 attach 서브넷만 두고, 테스트 EC2와 EICE를 둔다.
    - insp(`10.28`)와 egress(`10.29`) VPC를 만든다. 구성은 4.2절을 따른다.
    - cwatt를 만들고 `segment` 태그를 prod, dev, inspection, egress로 붙인다. insp 어태치먼트는 appliance mode를 켜고, egress 어태치먼트는 끈다(D15, 확인 항목 16).
    - workload 라우트는 `10.0.0.0/8`과 `0.0.0.0/0`을 모두 core network로 보낸다.
    - 정책은 `single-usw2` → `dual` → `integrated-usw2` → `single-usw2`(끝 상태) 순으로 바꿔 본다. 서울 insp가 아직 없으므로 리전 내 동작만 본다.
- **서비스 영향.** 없음.
- **확인 방법.**
    - 각 프로필에서 E3, E4, I4, I5, N4, N5를 확인한다.
    - R1, R2를 확인한다.
    - dual에서 리전 내 흐름이 한 번만 검사되는지 본다.
    - 확인 항목 4를 시험한다. insp VPC에 cwatt를 하나 더 만들어 보고 성공·실패와 오류를 기록한다. 이 두 번째 어태치먼트에는 `segment` 태그를 붙이지 않는다. NFG의 "리전당 어태치먼트 1개" 제한과 부딪히지 않게 하기 위해서다.
- **완료 기준.** 세 프로필 모두 기대 결과가 나왔고, 프로필마다 전환 시간(적용 시작부터 데이터 경로가 바뀔 때까지)을 기록했다.
- **되돌리는 방법.** 이전 프로필로 되돌리거나 destroy 20.

### 단계 25: 서울 공유 VPC 준비(25-seoul-shared)

![단계 25: 서울 공유 VPC 준비](diagrams/stage25.png)

- **바꾸는 것.** 서울 insp(`10.18`)와 egress(`10.19`) VPC를 4.2절과 같은 구성으로 만든다. ANFW, NAT, IGW, cwatt를 둔다. appliance mode는 insp만 켠다(D15). 정책 변경은 없다. 태그 규칙으로 NFG에 들어간다.
- **서비스 영향.** 없음. 서울 워크로드 VPC와 TGW는 아직 Cloud WAN에 연결되지 않았다.
- **확인 방법.**
    - R2: 서울 NFG에 어태치먼트가 들어갔는지 본다(표시 지연 최대 30분).
    - 오레곤 행 회귀(E3, I4, N4)를 확인한다.
- **완료 기준.** 어태치먼트가 AVAILABLE이고 맞는 NFG에 들어갔으며, 오레곤 회귀가 통과한다.
- **되돌리는 방법.** destroy 25.

### 단계 30: 서울 TGW를 Cloud WAN에 연결(30-seoul-peering)

![단계 30: 서울 TGW를 Cloud WAN에 연결](diagrams/stage30.png)

- **사전 조건.** `apne2-insp-fw` 정책이 기본 차단인지 확인한다. 이 단계부터 서울 DEV↔PROD 경로가 처음 생긴다. 보안 상태가 바뀌므로 검사 정책이 먼저 준비되어 있어야 한다.
- **바꾸는 것.** 정책 변경은 없다.
    - `cwlab-apne2-prod-peer`, `cwlab-apne2-dev-peer`를 만든다.
    - TGW rt 어태치먼트 2개를 만든다. `prod-tgwrt`는 `segment=prod`, `dev-tgwrt`는 `segment=dev` 태그다.
- **서비스 영향.** 없음(예상, 측정으로 확인).
    - TGW 라우트 테이블에 오레곤 대역, 다른 환경 대역(NFG 경유), 0/0(send-to)이 새로 들어온다.
    - 같은 접두사는 VPC 전파가 이긴다(3.1절). VPC의 0/0은 로컬 ANFW를 가리킨다. 그래서 B 집합의 경로는 바뀌지 않는다.
- **확인 방법.**
    - B 집합 손실이 0이어야 한다.
    - I1\~I3, C1, C2, X1\~X4를 확인한다(`single-usw2`).
    - R3: TGW 라우트 테이블에 0/0이 들어오는지 본다(확인 항목 1의 일부).
    - 확인 항목 2: E1이 TGW 안에서만 오가는지 본다.
    - 확인 항목 6(선택): 빈 TGW 라우트 테이블 `cwlab-apne2-prod-tgwrt2`로 두 번째 rt 어태치먼트를 만들어 보고 결과를 기록한 뒤 지운다.
- **완료 기준.** B 집합 손실이 0이고 새 행이 기대 결과대로 나온다. 경로가 보인 직후 한 번이 아니라, 매트릭스가 통과할 때까지 반복해 확인한다(최대 10분).
- **되돌리는 방법.** destroy 30. 롤백 리허설(RB-30)로 한 번 실제로 해 보고 다시 만든다. 이때 B 집합이 그대로인지 확인한다.

!!! warning "재적용 직후에는 경로가 보여도 바로 통신된다고 보지 않는다"
    랩 실측에서 30을 적용한 직후 TGW 라우트 테이블에 경로가 보였지만 Cloud WAN을 지나는 흐름 일부가 실패했다. 재적용 직후 15개 중 6개(2026-12-18), 처음 적용 직후 21개 중 3개(2026-12-19)였고, 10분 안에 모두 통과했다. 처음 적용과 재적용 모두 매트릭스가 통과할 때까지 반복 확인한다.

### 단계 32: 검사 모드 비교와 결정(32-mode-trials)

정책만 바꾸므로 구성은 단계 30과 같다. [단계 30 그림](diagrams/stage30.png)

- **바꾸는 것.**
    1. **프로필 순회.** `single-usw2` → `single-apne2` → `dual` → `integrated-usw2` → `integrated-apne2`(선택) 순으로 바꾼다. 프로필마다 다음을 한다.
        - 변경 세트 실행이 끝날 때까지 기다린다.
        - X1\~X4, I1\~I5, C1, C2, N4, N5, K1을 확인한다.
        - ANFW 로그로 검사 위치를 확인한다(5.2절).
        - 장기 연결(`/stream`)이 전환을 거쳐 살아남는지 본다. 검사 방화벽이 바뀌면 이미 맺어진 흐름이 끊길 수 있다(추정).
    2. **카나리 egress(K1).** 카나리의 workload-rt-c 0/0을 TGW로 보낸다(00 변수).
        - `apne2-egress-nat`의 공인 IP로 나가는지 본다(확인 항목 1의 send-to 부분).
        - 이어서 `dev-tgwrt`에 정적 `0.0.0.0/0` 블랙홀을 넣으면 K1이 실패하고, 빼면 복구되는지 본다. 정적 경로가 이기는지 실측하는 것이다.
        - 시험이 끝나면 0/0을 되돌린다.
    3. **장애 시험(확인 항목 5).** 단일 리전 장애 영역은 4.3절 표를 따른다.
        - a. **방화벽 고장 모사.** `apne2-insp`의 attach 라우트 테이블에서 0/0을 지운다. 기대: 어태치먼트가 살아 있으므로 Cloud WAN은 계속 보내고 흐름은 블랙홀된다. 자동 우회는 없다(추정).
        - b. **어태치먼트 제거.** `apne2-insp` cwatt를 지운다(25 변수). 기대: single-hop의 리전 간 흐름은 오레곤으로 옮겨진다(문서 문구에서 추정). 서울 리전 내 DEV↔PROD와 dual-hop은 결과를 기록한다.
        - c. **운영 우회.** `single-apne2` 상태에서 a를 일으킨 뒤 `single-usw2`로 바꾼다. 리전 간 흐름이 복구될 때까지 걸리는 시간을 잰다.
    4. **정책 롤백 시간.** 직전 프로필로 되돌리는 데 걸리는 시간을 잰다(확인 항목 12).
    5. **결정.** 모드를 확정하고 결정 기록(`docs/adr/0001-inspection-egress-topology.md`)에 남긴다. 프로필을 고정한다.
- **서비스 영향.** 없음. B 집합은 아직 Cloud WAN을 쓰지 않는다. 카나리와 새 흐름만 영향을 받는다.
- **확인 방법.** 위 1\~4의 각 항목.
- **완료 기준.** 4.3절의 판단 기준에 따라 결정했고, 장애 시험 결과를 기록했다.
- **되돌리는 방법.** 정책을 직전 프로필로 되돌린다.

!!! info "장애 시험 랩 실측(2026-12-17, `single-apne2`)"
    - **a.** X1, X2, I1, I3이 블랙홀되었고 자동 우회는 없었다. 경로를 되돌리자 복구되었다.
    - **b.** 추정과 반대였다. 리전 간 X1, X2는 오레곤으로 옮겨지지 않고 블랙홀되었다. `with-edge-overrides`가 서울↔오레곤 쌍의 검사 edge를 ap-northeast-2로 고정하기 때문으로 본다(추정). 서울 내 DEV↔PROD(I1, I3)는 override 대상이 아니어서 usw2-insp로 옮겨져 계속 검사되었다. dual-hop의 같은 시험은 60에서 한다.
    - **c.** a 상태에서 `single-usw2`로 바꾸자 정책 변경 시작 250초 뒤 X1, X2가 복구되었다(apply 전체 415초).

### 단계 35: 서울 인터넷 출구 전환(35-seoul-egress)

![단계 35: 서울 인터넷 출구를 Egress VPC로 전환](diagrams/stage35.png)

확인 항목 1의 send-to가 통과했을 때만 한다. 실패하면 35를 건너뛰고 egress 전환을 40-d에서 한다.

- **사전 조건.**
    - `apne2-egress-fw` 정책이 AS-IS VPC ANFW와 같다(전부 허용, alert).
    - 고객 실제 환경이라면 새 공인 IP(`apne2-egress-nat`의 AZ별 주소)를 외부 허용 목록에 먼저 등록한다(D14, D16).
- **바꾸는 것.** VPC 하나씩 `internet = "tgw"`로 바꾼다. 순서는 dev2 → dev1 → prod2 → prod1이다. VPC ANFW와 NAT는 남긴다. 정책 변경은 없다.
- **서비스 영향.** 있음.
    - 그 VPC가 옛 NAT로 맺어 둔 인터넷 연결은 끊긴다. 앱이 다시 연결해야 한다.
    - 새 연결은 라우트를 바꾼 뒤 수 초 안에 성공한다(예상).
    - 출발지 공인 IP가 바뀐다.
    - 같은 VPC 안 통신과 TGW 동서 통신(E1, E2)에는 영향이 없다.
- **확인 방법.**
    - N1\~N3의 출발 공인 IP를 확인한다.
    - `apne2-egress-fw`의 flow 로그에 흐름이 보이고, VPC ANFW에는 새 흐름이 없는지 본다.
    - dev2에서 롤백 리허설(RB-35)을 한다.
- **완료 기준.** 4개 VPC를 모두 전환했고, 하나마다 끊김을 측정했으며, 30분 동안 지켜봤다.
- **되돌리는 방법.** `internet = "local"`로 되돌린다(수 초).

### 단계 40: 서울 VPC 하나씩 옮기기(40-seoul-cutover)

![단계 40: dev2를 옮긴 상태](diagrams/stage40.png)

VPC 하나씩 dev2 → dev1 → prod2 → prod1 순으로 하위 단계 a\~e를 반복한다. 정책 변경은 없다.

| 하위 단계 | 바꾸는 것 | 바뀌는 흐름 | 서비스 영향 | 되돌리는 방법 |
|---|---|---|---|---|
| 40-a | 40 디렉터리의 `cutover_vpcs`에 VPC를 넣어 cwatt를 만든다(attach 서브넷 41/42, `segment` 태그) | Cloud WAN에서 이 VPC로 들어오는 방향(리전 간, DEV↔PROD). B 집합은 그대로 | 전환 VPC로 들어오는 Cloud WAN 경유 흐름(I1, X2 등)이 최대 약 1분 30초 끊긴다. 검사 흐름은 같은 `apne2-insp`를 지난다 | cwatt 삭제 |
| 40-b | 00 변수: `private = "cwan"`. 35를 했으면 `internet = "cwan"`도 | 이 VPC에서 나가는 방향 전부. 아직 TGW에 있는 같은 환경 VPC와는 비대칭이 된다(나갈 때 Cloud WAN, 들어올 때 TGW) | 수 초 이내 | 라우트 되돌림 |
| 40-c | 00 변수: `tgw_propagation = false` | TGW에 남은 VPC에서 이 VPC로 오는 방향이 Cloud WAN 경로로 바뀐다 | 수 초 | 전파 다시 켬 |
| 40-d | (35를 건너뛰었으면) `internet = "cwan"` | 인터넷. 출발 공인 IP가 바뀐다 | 기존 연결 끊김, 새 연결은 수 초 | 라우트 되돌림 |
| 40-e | 지켜보기(랩 기준 30분). TGW 어태치먼트는 50까지 남긴다 | - | - | - |

- **40-c 전 확인.** Cloud WAN 서울 세그먼트에서 그 VPC 대역(예: `10.14.0.0/16`)이 cwatt를 가리키는지 본다(R1). TGW에는 예비 경로가 보이지 않으므로 TGW 쪽은 미리 확인할 수 없다(3.1절).
- **혼합 상태 예.** dev2만 전환했을 때 E2(dev1 → dev2)는 dev TGW → 피어링 → 서울 edge `dev` → dev2-cwatt로 간다. 검사는 없다.
- **dev2 리허설.** 전환 → 전체 롤백 → 다시 전환 순으로 한 번 해 본다(RB-40).
- **확인 방법.** 하위 단계마다 다음을 확인한다.
    - B 집합 끊김을 잰다.
    - I1\~I3, X1\~X4, C1, C2를 확인한다.
    - R1, R3, R4를 확인한다.
- **완료 기준.**
    - 4개 VPC가 모두 cwatt만 쓴다.
    - TGW 라우트 테이블에 VPC 전파 경로가 없다.
    - 모든 행이 기대 결과다.
    - 하위 단계마다 끊김이 5.5절의 기준 안에 든다.

!!! info "40-a 끊김 랩 실측"
    네 번의 전체 실행 모두 같은 위치(마지막 VPC prod1의 40-a 끝 무렵)에서 끊겼다. 1\~3차는 약 1분(58\~65초), 4차는 I1 91초, X2 95초였다. 같은 절차에서도 이만큼 달라지므로 1분 30초로 계획한다. cwatt가 붙어 이 VPC 대역이 세그먼트에 새로 전파되는 동안의 수렴이다. apply가 끝나기 전에 스스로 회복한다. 그래서 40-a도 작업 창 안에서 한다.

### 단계 50: 기존 TGW 정리(50-seoul-cleanup)

![단계 50: 기존 TGW 정리](diagrams/stage50.png)

- **사전 조건(게이트).** 15분 동안 다음 지표가 모두 0이어야 한다.
    - TGW 어태치먼트별 `BytesIn`과 `BytesOut`(AWS/TransitGateway)
    - VPC ANFW의 `Packets`(AWS/NetworkFirewall)
    - VPC NAT의 `BytesOutToDestination`
- **바꾸는 것.** 아래 순서로 지운다.
    1. TGW VPC 어태치먼트 제거(00 변수)
    2. destroy 30(rt 어태치먼트, 피어링)
    3. TGW 제거
    4. VPC ANFW, NAT, IGW, public·firewall 서브넷 제거. 모든 VPC의 `0.0.0.0/0`이 core network로 옮겨 갔고 게이트를 통과한 뒤에만 한다. IGW를 먼저 지우면 아직 로컬 출구를 쓰는 흐름이 끊긴다.
    - 32에서 분리안으로 정했으면 insp VPC의 NAT와 IGW도 이 단계에서 정리한다(`insp_nat_mode = "none"`, 4.2절).
- **서비스 영향.** 없음. 게이트로 확인한다.
- **확인 방법.** 전체 회귀(5.1절의 모든 행).
- **완료 기준.** 전체 회귀가 통과한다.
- **되돌리는 방법.** 00의 AS-IS 변수로 다시 만든다(수십 분, 예상).

!!! warning "되돌리기 어려운 단계다"
    - 재구축에 수십 분이 걸리므로 게이트를 반드시 통과해야 한다.
    - 고객 VPC에 IGW로 들어오는 인바운드(공개 ALB 등)가 있으면 IGW를 지우면 안 된다. 이번 범위에는 없다.

### 단계 60: 운영 훈련(60-ops-drill)

정책만 바꾸므로 구성은 단계 50과 같다. [단계 50 그림](diagrams/stage50.png)

- **바꾸는 것.** 최종 구성에서 4.3절의 장애·우회 훈련을 다시 한다. 통합안과 분리안 사이를 오가면 서울 egress의 공인 IP가 바뀐다는 점도 실측한다(4.4절).
- **서비스 영향.** 있음. B 집합에 생기는 영향을 재는 것이 목적이다.
- **확인 방법.** B 집합 끊김, 리전 간 DEV↔PROD 복구 시간(RB-60).
- **되돌리는 방법.** 끝나면 결정된 프로필로 되돌린다.
- 랩을 정리할 때는 비용이 계속 나가므로 역순으로 destroy한다.

### 3.4 작업 시간 계획

랩 실측에 여유를 더한 계획 시간이다. 고객 환경은 VPC와 경로가 더 많아 apply 시간이 리소스 수에 비례해 늘 수 있다. 정책 변경 시간은 리소스 수와 거의 무관하다.

사전 구축(10·25·30)은 전환일 전날까지 끝낸다.

| 작업 | 계획 시간 | 서비스 영향 |
|---|---|---|
| Cloud WAN 코어 네트워크 생성(10) | 25분 | 없음 |
| 서울 insp·egress VPC 구축(25) | 20분 | 없음 |
| TGW 피어링·rt 어태치먼트(30, 경로 수렴 확인까지) | 25분 | 없음 |
| Cloud WAN 정책 변경 1회 | 10분 | 프로필에 따라 다름 |

서울 VPC 4개 전환일 예시는 다음과 같다.

| 순서 | 계획 시간 |
|---|---|
| 사전 점검, 프로브 시작, 매트릭스 | 30분 |
| 35 egress 전환과 5분 안정화 확인 | 15분 |
| 40 VPC 4개 × 45분 | 3시간 |
| 마지막 관찰과 매트릭스 | 30분 |
| 합계 | 약 4시간 15분(되돌림이 필요하면 VPC당 5분 + 확인 10분 추가) |

50 정리는 트래픽 0 게이트 때문에 별도 작업일(약 45분)로 잡는다. 항목별 실측값은 [검증 결과](results.md)에 있다.

### 3.5 단계별 시간당 비용

랩 구성을 켜 둔 동안 드는 고정비다. 단가는 2026-12-23에 Price List API로 조회한 온디맨드 요금(USD)이다. 데이터 처리와 전송, 로그 요금은 트래픽에 따라 달라 넣지 않았다.

| 단계 | 바뀌는 과금 리소스 | 증감($/시간) | 누적($/시간) | NAT 할인 적용 누적 |
|---|---|---|---|---|
| 00 | TGW VPC 어태치먼트 4, ANFW 엔드포인트 8, NAT 8, 공인 IP 8, EC2 5(EBS 40GB) | +3.98 | 3.98 | 3.51 |
| 10 | 코어 네트워크 엣지 2 | +1.00 | 4.98 | 4.51 |
| 20 | 오레곤 cwatt 6, ANFW 엔드포인트 4, zonal NAT 2, Regional NAT 1(AZ 2개분), 공인 IP 4, EC2 4(EBS 32GB) | +2.19 | 7.17 | 6.61 |
| 25 | 서울 cwatt 2, ANFW 엔드포인트 4, zonal NAT 2, Regional NAT 1(AZ 2개분), 공인 IP 4 | +2.02 | 9.19 | 8.51 |
| 30 | 피어링 2(Cloud WAN 쪽과 TGW 쪽에 각각 과금) | +0.32 | 9.51 | 8.83 |
| 32, 35 | 없음 | 0 | 9.51 | 8.83 |
| 40 | 서울 cwatt 4(TGW 어태치먼트는 50까지 함께 둔다) | +0.36 | 9.87 | 9.19 |
| 50 | 00의 TGW 어태치먼트·ANFW·NAT·공인 IP와 30의 피어링 제거 | -4.27 | 5.60 | 5.39 |
| 60 | 없음 | 0 | 5.60 | 5.39 |

- **NAT 할인.** 공인 zonal NAT를 ANFW와 같은 경로에 두면 엔드포인트 시간과 1:1로 NAT 시간 요금과 데이터 처리 요금이 면제된다. Regional NAT는 대상이 아니다. 그래서 00의 NAT 8개와 insp의 zonal NAT만 면제되는 것으로 계산했다. 실제 청구서로 확인하지는 않았다.
- **Regional NAT.** 걸쳐 있는 AZ마다 NAT 한 대 요금이 나온다. 2개 AZ에 걸치고 AZ마다 공인 IP가 1개라고 보고 계산했다.
- **50의 insp NAT.** 분리안에서 insp VPC의 NAT까지 지우는 선택 작업은 넣지 않았다.

??? note "계산에 쓴 단가"
    | 항목 | 서울 | 오레곤 |
    |---|---|---|
    | ANFW 엔드포인트 | $0.395/시간 | $0.395/시간 |
    | ANFW 데이터 처리 | $0.065/GB | $0.065/GB |
    | NAT Gateway(zonal, Regional은 AZ마다) | $0.059/시간, $0.059/GB | $0.045/시간, $0.045/GB |
    | TGW 어태치먼트(VPC, 피어링) | $0.07/시간 | $0.05/시간 |
    | TGW 데이터 처리 | $0.02/GB | $0.02/GB |
    | 코어 네트워크 엣지 | $0.50/시간 | $0.50/시간 |
    | Cloud WAN 어태치먼트, TGW 피어링 | $0.09/시간 | $0.065/시간 |
    | Cloud WAN 데이터 처리(VPC가 보낸 양) | $0.02/GB | $0.02/GB |
    | 공인 IPv4 | $0.005/시간 | $0.005/시간 |
    | t4g.nano(Linux) | $0.0052/시간 | $0.0042/시간 |
    | EBS gp3(한 달을 730시간으로 계산) | $0.0912/GB-월 | $0.08/GB-월 |

    - TGW 라우트 테이블 어태치먼트에는 추가 요금이 없다. 엣지와 TGW 사이 피어링으로 오가는 트래픽에는 Cloud WAN 데이터 처리 요금이 없다.
    - 근거: [Cloud WAN 요금](https://aws.amazon.com/cloud-wan/pricing/), [Network Firewall 요금](https://aws.amazon.com/network-firewall/pricing/), [VPC 요금](https://aws.amazon.com/vpc/pricing/)

## 4. Inspection·Egress 통합 검토

### 4.1 두 안

| 안 | NFG 구성 | 리전 간 DEV↔PROD 검사 | egress |
|---|---|---|---|
| 분리, dual-hop | `inspection`(insp VPC)은 dual-hop, `egress`(egress VPC)는 send-to | 양쪽 리전 insp | 각 리전 egress VPC |
| 분리, single-hop | `inspection`은 single-hop과 override, `egress`는 send-to | override 리전 insp 한 곳 | 각 리전 egress VPC |
| 통합 | `inspection`을 single-hop send-via와 send-to가 함께 씀 | override 리전 insp 한 곳 | 각 리전 insp VPC |

- dual-hop에 쓴 NFG는 send-to에 쓸 수 없다(확인됨). 그래서 통합안은 single-hop일 때만 가능하다.
- 통합안이 실제로 동작하는지(확인 항목 3)는 공식 문서에 직접 나오지 않는다. 20(리전 내)과 32(리전 간)에서 실측한다.

통합안의 서울 구성은 다음과 같다. Inspection VPC 하나가 동서(send-via)와 인터넷(send-to)을 함께 검사하고, AZ마다 NAT를 둔다(zonal).

![통합안 목표 구성: 서울](diagrams/integrated-seoul.png)

### 4.2 공유 VPC 구성: 한 번 만들고 정책만 바꿔 전환

insp VPC를 처음부터 통합안도 받을 수 있게 만든다. 그러면 어태치먼트와 태그는 그대로 두고 정책 프로필만 바꿔 세 안을 오갈 수 있다. insp와 egress VPC 모두 아래처럼 만든다(NAT 방식이 Regional일 때).

| 라우트 테이블(AZ별) | 목적지 | 대상 |
|---|---|---|
| attach-rt-a/(c,b) | `0.0.0.0/0` | 같은 AZ의 ANFW 엔드포인트 |
| firewall-rt-a/(c,b) | `10.0.0.0/8` | core network |
| firewall-rt-a/(c,b) | `0.0.0.0/0` | Regional NAT Gateway(AZ 공통 ID 하나) |
| Regional NAT 전용 라우트 테이블(AWS가 자동 생성) | `0.0.0.0/0` | IGW(자동 설정) |
| Regional NAT 전용 라우트 테이블 | 워크로드 서브넷별 CIDR(예: `10.1X.11.0/24`, `10.1X.12.0/24`) | 그 서브넷과 같은 AZ의 ANFW 엔드포인트(D15) |

**NAT 방식.** insp·egress VPC의 NAT는 Regional NAT Gateway(`availability_mode = "regional"`, 자동 모드)로 만든다(결정 2026-12-16). 공용 서브넷이 필요 없으므로 public 서브넷을 만들지 않는다. 서울 AS-IS VPC 4개는 고객 구성을 재현하므로 AZ별(zonal) NAT를 그대로 둔다.

- egress cwatt는 appliance mode를 끄고, Regional NAT에 워크로드 서브넷별 반환 경로를 둔다(D15).
- insp cwatt는 동서 검사 때문에 appliance mode를 켠다. 그래서 랩의 insp NAT는 zonal이 기본이다(아래 "통합안과 insp NAT").
- 태그는 insp가 `segment=inspection`, egress가 `segment=egress`다.
- 반환 경로나 NAT를 바꾼 뒤에는 5분 기다리고, 호스트별 https 40회가 모두 성공해야 다음 단계로 간다.

!!! note "appliance mode"
    VPC 어태치먼트의 appliance mode를 켜면 한 흐름의 양방향을 흐름 해시로 고른 같은 AZ로 보낸다. 동서 검사처럼 양쪽 끝이 모두 다른 VPC인 흐름을 한 방화벽에서 대칭으로 보려면 필요하다. 끄면 트래픽은 출발지와 같은 AZ로 들어온다. egress에는 동서 흐름이 없으므로 끌 수 있다.

!!! warning "Regional NAT와 중앙 egress의 반환 경로 비대칭"
    - Regional NAT의 라우트 테이블은 VPC에 하나다. 반환 경로 하나(예: `10.0.0.0/8`)에는 ANFW 엔드포인트 하나(한 AZ)만 대상으로 고를 수 있다.
    - 이러면 다른 AZ 방화벽을 지나 나간 흐름의 응답이 다른 AZ 방화벽으로 돌아온다. 상태 기반 방화벽인 ANFW는 이 응답을 버릴 수 있다.
    - AWS 자료(re:Post, 2025-11 소개 블로그)의 해법은 같은 VPC 안의 AZ별 앱 서브넷용이다. TGW나 Cloud WAN으로 들어오는 중앙 egress 예시는 없다(확인됨).
    - 이 계획의 해법(D15): egress 어태치먼트의 appliance mode를 꺼서 흐름이 출발지와 같은 AZ로 들어오게 한다. 그리고 "워크로드 서브넷 CIDR → 같은 AZ 엔드포인트" 반환 경로를 서브넷마다 둔다. 서브넷을 늘리면 반환 경로도 함께 늘려야 한다.

??? info "랩 실측 경과(확인 항목 16)"
    - **1차(2026-12-17, 단계 35).** 반환 경로 `10.0.0.0/8` 하나, egress appliance mode 켬. 서울 VPC 4개를 중앙 egress로 옮기자 https 요청의 20\~25%가 타임아웃되었다. egress ANFW AZ c 로그에 응답 없는 SYN만 남았다. 같은 출발지 IP의 흐름이 AZ a와 c로 나뉘어 들어왔다. appliance mode 때문에 Cloud WAN이 흐름 해시로 AZ를 고르는 것으로 본다(TGW와 같은 Hyperplane 동작, 추정). `egress_nat_mode = "zonal"`로 바꾸자 80/80 성공했다.
    - **재시험.** egress appliance mode를 끄고 서브넷별 반환 경로를 넣은 Regional NAT에서 호스트 3대 각 80회(적용 5분 뒤, 7분 뒤)가 모두 성공했다. 흐름의 96%가 출발 AZ로 들어왔다. 적용 직후 60초에는 prod2에서 40회 중 17회가 실패했다(과도 상태). 컷오버 직후 몇 분은 실패가 날 수 있으므로 변경 창 안에서 바꾼다.
    - **3차(2026-12-18).** D15를 기본값으로 둔 25에서 35 직후 호스트 3대 모두 40/40이었다. 원인을 나눠 잰 결과는 다음과 같다.
        - appliance mode만 켜거나 끄면 8분 동안 실패가 없었다.
        - 반환 경로를 `10.0.0.0/8` 하나로 두면 카나리가 5분 내내 실패했다.
        - 서브넷별 반환 경로로 되돌리면 약 3분 간헐 실패 뒤 안정되었다.
        - NAT 방식(Regional ↔ zonal) 변경은 30초 안에 안정되었다.
        - 결론: 대칭을 정하는 것은 서브넷별 반환 경로다.
    - 검토했던 다른 대안: zonal NAT로 되돌리기(기존 설계), Regional NAT를 유지하고 방화벽 하나로 반환 경로 고정(AZ 장애 대비 포기). 결과는 D15에 있다.

??? note "Regional NAT의 공인 IP, AZ 확장, 대역폭(확인됨)"
    - **근거.** 2025-11-19 출시, GovCloud·중국을 뺀 모든 상용 리전 지원(서울·오레곤 포함). Regional NAT는 자체 라우트 테이블을 가지며, 그 테이블에 middlebox(ANFW 엔드포인트, TGW 등)로 가는 반환 경로를 넣는다. hashicorp/aws provider의 `aws_nat_gateway`가 `availability_mode`, `vpc_id`, `route_table_id`를 지원한다.
    - **공인 IP가 바뀔 수 있다.** 자동 모드는 AZ마다 공인 IP를 따로 쓴다. 같은 목적지로 동시 연결이 약 40,000개를 넘으면 약 5분 안에 IP를 더 붙인다. 외부 허용 목록(D14)이 있으면 출발 IP를 미리 알 수 없다. 고객 운영에서는 수동 모드(AZ별 EIP 지정, 자동 확장 꺼짐)나 IPAM 풀을 검토한다(D16). 랩은 자동 모드로 하고 AZ별 공인 IP를 기록한다.
    - **AZ 확장 대기.** 자동 모드는 AZ에 ENI가 생긴 뒤 평균 15\~20분, 최대 60분 걸려 그 AZ로 확장한다. 그동안 그 AZ의 트래픽은 다른 AZ의 NAT로 간다. 그래서 확인 항목 16은 NAT가 두 AZ에 모두 확장된 것(`describe-nat-gateways`의 AZ별 주소)을 본 뒤 시작한다.
    - **대역폭.** AZ마다 5 Gbps에서 시작해 100 Gbps까지 자동으로 늘어난다. CloudWatch 지표는 zonal NAT와 같고 AZ별로 나온다.

**NAT 모드 변수(Terraform `nat_mode`).** `regional`(기본, 위 표), `zonal`, `none` 중 하나다.

- `zonal`은 D15의 대안이다. public 서브넷과 AZ별 NAT를 만들고, public-rt-<AZ>에서 `10.0.0.0/8`을 같은 AZ의 ANFW 엔드포인트로 돌려 송신과 반환이 같은 방화벽을 지나게 한다.
- `none`은 32에서 분리안으로 결정한 뒤 insp의 NAT와 IGW만 지울 때 쓴다.

!!! warning "NAT 방식을 바꾸기 전에 AZ당 NAT 한도를 확인한다"
    - AZ당 NAT 한도(Service Quotas `L-FE5A380F`, 서울 기본 5개)와 AZ별 사용 중인 zonal NAT 수를 확인한다. 바꾼 뒤 AZ마다 zonal NAT 수가 한도 이하여야 한다.
    - 랩 실측(2026-12-18): 서울은 AS-IS 4개와 insp zonal 1개로 이미 5개였다. egress zonal 전환이 `NatGatewayLimitExceeded`로 실패했다. 이때 기존 Regional NAT가 먼저 지워져 서울 중앙 인터넷이 약 5분 끊겼다.
    - 여유가 없으면 한도 증가를 먼저 요청하거나, 다른 VPC의 NAT를 먼저 줄인다. Regional NAT는 AZ당 한도에 들어가지 않았다(관찰).

??? note "NAT 교체 순서와 Terraform state"
    - **바뀐 순서.** 예전 코드는 기존 NAT와 반환 경로를 먼저 지우고 새 NAT를 만들었다. 그래서 바꾸는 동안(약 3분) 인터넷이 끊기고, 새 NAT 생성이 실패하면 끊긴 채로 남았다.
    - 지금은 `modules/shared-vpc`의 NAT·EIP·NAT용 경로에 `create_before_destroy`를 켜고, firewall의 `0.0.0.0/0` 경로가 반환 경로에 의존하게 했다. 새 NAT와 반환 경로를 만들고 `0.0.0.0/0`을 옮긴 뒤에 기존 것을 지운다. 새 NAT 생성이 실패하면 기존 NAT와 경로가 그대로 남는다(로컬 Terraform 순서 시험으로 확인, AWS 실측은 아직).
    - **state 조건.** 이 순서는 state에 저장된 플래그로 정해진다. 수정 전에 배포한 환경은 NAT 방식을 바꾸기 전에 변경 없는 apply를 한 번 해서 플래그를 기록한다. 바로 바꾸면 예전 순서로 지운다(로컬 시험으로 확인).
    - **강제 교체 금지.** 이 순서는 NAT 방식을 바꿀 때만 지켜진다. NAT, EIP, NAT용 경로, public 서브넷, IGW를 `-replace`로 강제 교체하지 않는다. 같은 EIP·같은 CIDR·같은 목적지 경로를 먼저 만들려다 AWS가 거부한다. 다시 만들어야 하면 `nat_mode`를 다른 방식으로 바꿨다가 되돌린다.

**통합안과 insp NAT.** 랩에서 NAT는 insp에도 늘 둔다. 통합안(integrated 프로필)은 두 리전 insp가 모두 인터넷 흐름을 받는다. insp cwatt는 appliance mode를 켜야 하므로 Regional NAT로는 반환이 비대칭이 된다. 그래서 insp NAT는 zonal이 기본이다.

- 랩 실측(단계 60, integrated 재확인): Regional insp NAT에서 카나리 https 0/40, zonal로 바꾸면 40/40.
- 10-core는 두 리전에 Regional insp NAT가 남아 있으면 integrated 정책을 막는다. 20·25는 integrated 상태에서 insp를 regional로 바꾸는 plan을 막는다.
- 32에서 분리안으로 결정하면 insp의 NAT와 IGW는 50에서 정리한다.

**ANFW 정책.** strict order로 둔다. DEV, PROD 대역은 IP 세트로 쓴다.

- `insp-fwpol`은 동서 규칙 그룹과 egress 규칙 그룹을 함께 가진다. egress 규칙 그룹은 통합 모드일 때만 실제로 쓰인다.
- `egress-fwpol`은 egress 규칙 그룹만 가진다. 동서 흐름이 잘못 들어오면 기본 차단에 걸려 바로 드러난다.
- 동서 규칙: ICMP는 DEV↔PROD 허용, TCP 80은 DEV→PROD 허용, PROD→DEV 차단(alert), 나머지는 기본 차단이다.
- egress 규칙: 서울은 AS-IS와 같다(전부 허용, alert). 오레곤은 시연을 위해 `example.com`(TLS SNI)을 차단하고 나머지는 허용한다.
- 동서·egress 규칙 그룹 끝에는 내부 대역 간 흐름을 막는 `drop` 규칙을 둔다. 실제 동작은 N4·N5·I1\~I5로 확인한다.

!!! note "ANFW strict order와 기본 동작"
    - `$HOME_NET` 기본값은 방화벽이 있는 VPC의 CIDR이라 중앙 검사에는 맞지 않는다. 규칙에 HOME_NET을 쓴다면 `10.0.0.0/8`로 바꾼다.
    - 처음 설계는 기본 동작 `aws:drop_established`와 `aws:alert_established`(AWS 권장)였다. TCP 흐름에 `pass`가 걸리면 흐름 전체가 통과한다. 그래서 핸드셰이크용 `pass tcp` 규칙을 두면 그 뒤의 SNI 차단이 무력화된다. 이를 막으려고 오레곤 egress는 TLS·HTTP·UDP·ICMP만 허용하고 그 밖의 TCP egress는 막았다.
    - ClientHello나 HTTP 헤더가 여러 TCP 세그먼트로 나뉘는 경우(큰 ClientHello)에도 N4 허용·N5 차단이 맞는지 시험했다.

!!! info "ANFW 규칙 랩 실측(2026-12-17)과 반영"
    처음 설계에서 두 가지가 틀렸다. 둘 다 `terraform/modules/shared-vpc`에 반영했다.

    1. 약 2KB ClientHello로 SNI 차단이 3/3 우회되었다. 기본 동작을 `aws:drop_established_app_layer` + `aws:alert_established_app_layer`로 바꾸고, 허용 규칙에 `tls.sni; content:"."`, `http.host; content:"."`를 걸어 고쳤다.
    2. `flow:to_server`인 `pass tcp` 동서 규칙은 응답 패킷을 통과시키지 않아 응답이 기본 차단 규칙에 걸렸다. `flow:to_client` 응답 규칙을 짝으로 둔다.

**통합안 전용 NFG는 쓰지 않는다.** 통합안 전용 NFG(`inspegress`)로 바꾸려면 어태치먼트 태그를 바꿔야 한다. 그러면 정책 적용과 태그 전환 사이에 NFG가 비어 블랙홀이 생긴다. 그래서 `inspection` NFG가 send-to까지 맡는 정책 프로필로 통합안을 표현한다.

### 4.3 판단 기준

| 기준 | 분리, dual | 분리, single(override) | 통합(single) |
|---|---|---|---|
| 검사 위치 | 리전 간 흐름을 두 리전에서 각자 정책으로 검사 | 리전 간 흐름을 한 리전에서 검사 | 리전 간 흐름을 한 리전에서 검사. egress도 같은 방화벽 |
| 리전 간 대칭 | 구조상 대칭 | override로 양방향 모두 같은 리전에 고정(대칭) | 같음 |
| 서울 insp 장애(32-3에서 확인) | 서울 리전 내 + 모든 리전 간 DEV↔PROD 중단 | usw2 override: 서울 리전 내만 중단. apne2 override: 서울 리전 내 + 리전 간 중단 | 서울 override: 위에 더해 서울 egress까지 중단 |
| 우회 수단 | 없음(dual-hop은 override 불가, 추정) | 정책으로 override 리전을 바꿈(32-3c에서 시간 측정) | 동서는 override 변경으로 가능, egress는 불가 |
| 비용(고정) | 리전마다 ANFW 2개 | 같음 | 리전마다 ANFW 1개. 오레곤 기준 2 AZ × $0.395 = $0.79/시간/리전 절감 |
| 비용(변동) | 리전 간 DEV↔PROD는 ANFW 처리 2회(오레곤 $0.065/GB 기준 2배) | 1회 | 1회 |
| 변경 위험 | egress 규칙 변경이 동서에 영향 없음 | 같음 | 자주 바뀌는 egress 규칙과 동서 규칙이 한 정책에 있음 |
| 이후 선택지 | - | NFG만 dual-hop으로 바꿀 수 있음 | dual-hop으로 가려면 VPC를 다시 나눠야 함(NFG 제약) |
| 근거 수준 | 공식 문서 패턴 | 공식 문서 | 공식 문서에 직접 나오지 않음(2차 자료) |

서울 ANFW 단가는 오레곤과 같다($0.395/시간, $0.065/GB). 단계별 비용과 단가는 3.5절에 있다. 검사를 위해 insp VPC를 거쳐 다시 보낸 트래픽에 Cloud WAN 데이터 처리가 몇 번 과금되는지는 실제 청구로 확인하지 않았다.

### 4.4 권장안

**분리 + single-hop, override `us-west-2`(`single-usw2`)를 권장한다.** 근거는 다섯 가지다.

1. 리전 간 흐름은 어차피 오레곤이 정상이어야 성립한다. 그러니 오레곤에서 검사해도 서울만 쓰는 흐름에 새 의존성이 생기지 않는다. 서울 insp는 서울 리전 내 흐름만 처리하므로, 오레곤이 커져도 서울 방화벽의 부하와 규칙 변경 범위가 늘지 않는다. "서울 영향 최소화"라는 목표와 맞는다.
2. egress와 동서를 나누면 장애 영역과 변경 영역이 갈린다. 동서 검사 VPC에는 IGW가 없어도 된다.
3. NFG를 나눠 두면 나중에 지역별 규제 같은 이유로 dual-hop이 필요할 때 egress 구조를 건드리지 않고 바꿀 수 있다.
4. 통합안은 공식 근거가 약하다. 절감액은 리전당 방화벽 1개의 고정비다.
5. 모드를 바꾸면 egress 공인 IP와 검사 방화벽이 바뀐다. 그래서 운영 중에 모드를 바꾸기 어렵다. 처음 고를 때 확장 여지가 있는 쪽을 고른다.

조건부 대안은 통합안(`integrated-usw2`)이다. 다음 셋이 모두 맞을 때 고른다.

- 32에서 확인 항목 3이 통과한다.
- 고객이 고정비 절감을 우선한다.
- 한 정책 안에서 egress와 동서를 함께 변경 관리할 수 있다.

## 5. 검증 방법

### 5.1 데이터 경로 매트릭스

- 접속은 EC2 Instance Connect Endpoint(EICE)로 한다.
- HTTP는 각 테스트 EC2의 80 포트(`curl -m 2 http://<IP>/`)를 쓴다.
- 장기 연결은 `curl -sN http://<IP>/stream`으로 한다.
- 인터넷 확인은 `curl -s -m 3 https://checkip.amazonaws.com`이다. 결과를 NAT 공인 IP와 비교하면 어느 경로로 나갔는지 알 수 있다.

| ID | 출발지 → 목적지 | 시험 | 기대 결과 | 기대 경로·방화벽 |
|---|---|---|---|---|
| E1 | apne2-prod1 `10.11.11.10` → apne2-prod2 `10.12.11.10` | ping, :80, /stream | 허용 | \~35: prod TGW 직접. 40 중: 혼합. 40 후: 서울 edge `prod`. 검사 없음 |
| E2 | apne2-dev1 `10.13.11.10` → apne2-dev2 `10.14.11.10` | ping, :80, /stream | 허용 | E1과 같고 dev |
| N1 | apne2-prod1 → checkip | HTTPS | 허용 | \~30: `apne2-prod1-fw`, `prod1-nat` 공인 IP. 35\~: `apne2-egress-fw`, `egress-nat` 공인 IP. 통합: `apne2-insp-fw`, `insp-nat` |
| N2 | apne2-dev1 → checkip | HTTPS | 허용 | N1과 같음(dev1) |
| N3 | apne2-prod2 → `https://example.com` | HTTPS | 허용(AS-IS와 같음) | 그 시점 egress 방화벽에 alert만 |
| E3 | usw2-prod1 `10.21.11.10` → usw2-prod2 `10.22.11.10` | ping, :80 | 허용 | 오레곤 edge `prod`. 검사 없음 |
| E4 | usw2-dev1 `10.23.11.10` → usw2-dev2 `10.24.11.10` | ping, :80 | 허용 | 오레곤 edge `dev` |
| N4 | usw2-prod1 → checkip | HTTPS | 허용 | `usw2-egress-fw`(통합: `usw2-insp-fw`) |
| N5 | usw2-dev1 → `https://example.com` | HTTPS | 차단 | 위와 같은 방화벽의 drop alert |
| I1 | apne2-dev1 `10.13.11.10` → apne2-prod1 `10.11.11.10` | ping, :80, /stream | 30 전: 경로 없음. 30\~: 허용 | `apne2-insp-fw` 1회(모든 모드) |
| I2 | apne2-prod1 → apne2-dev1 | :80(ping은 허용) | 차단 | `apne2-insp-fw` drop alert |
| I3 | apne2-dev2 `10.14.11.10` → apne2-prod2 `10.12.11.10` | :80 | 허용 | `apne2-insp-fw` 1회 |
| I4 | usw2-dev1 → usw2-prod1 | ping, :80 | 허용 | `usw2-insp-fw` 1회(dual에서도) |
| I5 | usw2-prod1 → usw2-dev1 | :80 | 차단 | `usw2-insp-fw` |
| C1 | apne2-prod1 → usw2-prod1 `10.21.11.10` | ping, :80 | 30\~: 허용 | 서울 edge ↔ 오레곤 edge. insp 로그에 없어야 함 |
| C2 | apne2-dev2 → usw2-dev2 `10.24.11.10` | ping, :80 | 30\~: 허용 | 같음(dev) |
| X1 | apne2-dev1 → usw2-prod1 `10.21.11.10` | ping, :80, /stream | 허용 | 5.2절 |
| X2 | usw2-dev1 `10.23.11.10` → apne2-prod1 | :80 | 허용 | 5.2절 |
| X3 | usw2-prod2 `10.22.11.10` → apne2-dev2 `10.14.11.10` | :80 | 차단 | 5.2절에서 첫 번째로 만나는 방화벽 |
| X4 | apne2-prod2 `10.12.11.10` → usw2-dev2 `10.24.11.10` | :80 | 차단 | 같음 |
| K1 | apne2-dev2 카나리 `10.14.12.10` → checkip | HTTPS | 32-2: 허용 | dev TGW → 피어링 → `apne2-egress-fw`(통합: insp) |

단계별로 다시 확인하는 행은 다음과 같다(O = 확인). 저장소의 `scripts/lab/lab.py matrix <단계>`가 이 표를 바탕으로 행과 기대값을 고른다. 20에는 N4b·N5b, 35부터는 N6·N7, 40부터는 K1을 더한다([행 설명](results.md#appendix-a)). 실패한 행에는 관련 VPC·TGW·세그먼트 라우트를 함께 보여 준다. 20에서 `base` 정책일 때는 `20-base`를 쓴다.

| ID | 00 | 10 | 20 | 25 | 30 | 32 | 35 | 40 | 50 | 60 |
|---|---|---|---|---|---|---|---|---|---|---|
| E1, E2, N1\~N3(B 집합, 상시) | O | O | O | O | O | O | O | O | O | O |
| E3, E4, N4, N5 | | | O(프로필마다) | O | O | O | | O | O | O |
| I1 | O(경로 없음) | | | | O | O | O | O | O | O |
| I2, I3 | | | | | O | O | O | O | O | O |
| I4, I5 | | | O(프로필마다) | O | O | O | | | O | O |
| C1, C2 | | | | | O | O | | O | O | O |
| X1\~X4 | | | | | O | O(프로필마다) | | O | O | O |
| K1 | | | | | | O | | | | |

### 5.2 모드별 검사 위치

ANFW flow 로그에 남는 방화벽이다.

| 프로필 | X1 apne2-dev1 → usw2-prod1 | X2 usw2-dev1 → apne2-prod1 | I1(서울 내) | I4(오레곤 내) | 서울 egress(35 이후) |
|---|---|---|---|---|---|
| `dual` | apne2-insp, usw2-insp | usw2-insp, apne2-insp | apne2-insp 1회 | usw2-insp 1회 | apne2-egress |
| `single-usw2` | usw2-insp | usw2-insp | apne2-insp | usw2-insp | apne2-egress |
| `single-apne2` | apne2-insp | apne2-insp | apne2-insp | usw2-insp | apne2-egress |
| `integrated-usw2` | usw2-insp | usw2-insp | apne2-insp | usw2-insp | apne2-insp(insp-nat 공인 IP) |

- 32는 35보다 앞이다. 그래서 32에서 통합 모드의 서울 egress는 K1(카나리)로만 본다.
- dual-hop에서 차단 행(X3, X4)은 출발지 리전의 방화벽이 먼저 차단할 것으로 예상한다.

### 5.3 제어면 확인(R 행)

명령에는 랩 AWS 프로필(`--profile cwan`)을 붙인다. networkmanager 명령은 `--region us-west-2`를 붙인다.

| ID | 대상 | 명령 | 볼 것 |
|---|---|---|---|
| R1 | 세그먼트 라우트 | `aws networkmanager get-network-routes --global-network-id $GN --route-table-identifier '{"CoreNetworkSegmentEdge":{"CoreNetworkId":"'$CN'","SegmentName":"prod","EdgeLocation":"ap-northeast-2"}}'` | DEV 대역이 inspection 어태치먼트를 가리키는지, 0/0이 egress(또는 inspection)를 가리키는지, 서울 대역이 rt 어태치먼트인지 cwatt인지 |
| R2 | NFG 라우트 | 같은 명령에 `CoreNetworkNetworkFunctionGroup` 식별자(필드 이름은 `aws networkmanager get-network-routes help`로 확인) | 양쪽 세그먼트 대역. 표시 지연은 최대 30분 |
| R3 | TGW 라우트 | `aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $RT --filters Name=state,Values=active,blackhole --region ap-northeast-2` | 경로 종류(propagated)와 대상이 VPC 어태치먼트인지 피어링인지. 0/0이 있는지 |
| R4 | VPC 라우트 | `aws ec2 describe-route-tables --filters Name=tag:Name,Values='cwlab-apne2-*-workload-rt-*'` | 10/8과 0/0의 대상 |
| R5 | 어태치먼트와 정책 | `aws networkmanager list-attachments --core-network-id $CN`, `get-core-network-policy --alias LIVE`, `get-core-network-change-set` | SegmentName·NetworkFunctionGroupName, 정책 버전, 변경 내용 |

!!! note "판정은 데이터 경로로 한다"
    - NFG 라우트 테이블의 BGP 갱신은 GetNetworkRoutes와 콘솔에 최대 30분 늦게 보일 수 있다(확인됨). 실제 전달에는 영향이 없다.
    - ANFW flow 로그도 수 분 늦게 들어온다(추정).
    - 그래서 통과 여부는 프로브로 판정하고, 라우트 조회와 로그는 경로 확인용으로 쓴다.
    - traceroute와 tracepath는 AWS 관리 구간(TGW, Cloud WAN, ANFW)의 hop을 보여 주지 않을 것으로 본다(추정). RTT 참고용으로만 쓴다.

ANFW 로그는 CloudWatch Logs Insights로 조회한다. 로그 그룹은 `/cwlab/<리전>/<vpc>/anfw/flow`(또는 `alert`)이다.
```
fields @timestamp, firewall_name, availability_zone, event.src_ip, event.dest_ip, event.dest_port, event.proto
| filter event.src_ip = "10.13.11.10" and event.dest_ip = "10.21.11.10"
```
- 같은 흐름의 양방향이 같은 방화벽의 같은 AZ에 남으면 대칭이다.
- 확인 항목 2에는 TGW Flow Logs를 쓴다. `tgw-pair-attachment-id`가 상대 VPC의 TGW 어태치먼트이면 그 흐름은 TGW 안에서만 오간 것이다.

### 5.4 프로브

프로브는 출발지 EC2에서 `nohup`으로 돌리고 `/var/tmp/probe/<ID>.log`에 쓴다. 단계가 끝나면 EICE로 가져온다.

- **새 연결(HTTP).** 1초마다 시도하고 한 줄에 epoch, ID, 응답 코드, 소요 시간을 남긴다.
    ```bash
    while :; do t=$(date +%s.%N); r=$(curl -s -o /dev/null -m 1 -w '%{http_code} %{time_total}' "$URL") || r="000 -"
      echo "$t $ID $r"; sleep 1; done >> /var/tmp/probe/$ID.log
    ```
- **ICMP.** `ping -D -O -i 0.2 -W 1 <IP>`를 쓴다. `no answer yet` 줄 수에 0.2초를 곱하면 손실 시간이다.
- **장기 연결.** `curl -sN http://<IP>/stream`의 각 줄에 수신 시각을 붙인다. 연결이 끊기면 `STREAM_BROKEN <epoch>`를 남기고 다시 연결한다. 이미 맺어진 흐름이 살아남는지 보는 용도다. NAT 변경이나 검사 방화벽 변경에서 끊길 것으로 예상한다.
- **egress.** checkip을 1초마다 호출해 공인 IP를 기록한다. 공인 IP가 바뀐 시각이 곧 전환 시점이다.
- **작업 시각.** 운영자 PC의 `events.log`에 변경 명령의 시작과 끝을 epoch로 남긴다. 운영자 PC는 NTP로, EC2는 Amazon Time Sync로 시각을 맞춘다.
- **분석.** 대상마다 연속 실패 구간을 "마지막 성공부터 다음 첫 성공까지"로 계산하고 최댓값을 쓴다(`scripts/analyze/`). 측정 도구는 00에서 일부러 30초 끊어 검증한다.
- **원자료 위치.** 원자료는 저장소 밖(예: `~/cwlab-results/<단계>/<시각>/`)에 두고 요약표만 결과 문서에 남긴다.

### 5.5 완료 기준(결정 D12)

| 대상 | 기준 |
|---|---|
| 서울에 영향 없다고 한 단계(10, 20, 25, 30, 32)의 B 집합 | 실패 0회 |
| 40-a/b/c 각각의 B 집합 동서 흐름 | 연속 실패 3초 이하 |
| egress 전환(35, 40-d) | 새 연결이 5초 안에 성공. 기존 연결이 끊기는 것은 예상된 영향으로 기록 |
| 라우트 기반 롤백 | 명령 시작부터 프로브 정상까지 1분 이하 |
| 정책 기반 롤백 | 측정값을 기록하고, 운영 runbook의 RTO로 쓴다 |
| 중단 | 기준을 넘으면 그 하위 단계를 즉시 되돌리고 원인을 분석한 뒤 다시 한다 |

### 5.6 롤백 리허설

| 리허설 | 시점 | 내용 | 잴 것 |
|---|---|---|---|
| RB-30 | 30 | destroy 30 후 다시 apply | B 집합에 변화가 없는지, TGW에서 Cloud WAN 경로가 빠지는 시간. 다시 apply한 뒤에는 TGW rt에 경로 7개 이상이 보여도 매트릭스가 통과할 때까지 반복 확인한다(단계 30 주의 상자) |
| RB-32 | 32 | 프로필 A → B → A | 정책 적용 시작부터 LIVE까지, 데이터 경로가 바뀌는 시점(확인 항목 12) |
| RB-35 | 35, dev2 | `internet` local → tgw → local → tgw | 각 전환의 끊김, 공인 IP가 바뀌는 시점 |
| RB-40 | 40, dev2 | a→b→c를 한 뒤 c→b→a로 되돌리고 다시 a→b→c | 하위 단계별 끊김과 전체 롤백 시간(확인 항목 7) |
| RB-60 | 60 | override를 바꿔 우회 | 리전 간 DEV↔PROD 복구 시간 |

## 6. 결정 항목

2026-12-17에 아래 항목을 모두 "권장" 열대로 확정했다. D3은 가정값 65111/65112를 쓴다. 조건이 붙은 항목(D1의 2025.11 대체, D8의 확인 항목 1, D15의 비대칭 대안)은 시험 결과에 따라 그 조건대로 처리한다.

| # | 항목 | 선택지 | 권장 | 근거 | 결정 시점 |
|---|---|---|---|---|---|
| D1 | 정책 버전 | 2021.12 / 2025.11 / 2026.10 | 2026.10 | 새 core network라 경로가 옮겨질 위험이 없다. 리전 간 동률을 정해진 규칙으로 처리한다. 라우팅 정책(2025.11 이상)을 쓸 수 있다. 도구가 받지 못하면 2025.11 | 10 전 |
| D2 | core network ASN | 랩 설계 값(64600-64609, 64601/64602) | 그대로 | 바꿀 수 없으므로 고객 ASN(TGW, 앞으로의 DX/VPN)과 겹치지 않는지 먼저 확인 | 10 전 |
| D3 | 랩 TGW ASN | 가정값(65111/65112) / 고객 실제 값 | 가정값으로 확정(2026-12-17). 고객 실제 값은 받지 않는다 | `651<리전><환경>` 규칙이라 읽기 쉽다. 두 TGW가 같은 ASN일 때의 루프 방지 문제는 확인 항목 11의 변형 시험으로 따로 본다 | 확정 |
| D4 | 통합안 / 분리안 | 4.1절 | 분리안 | 4.4절 | 32 끝(35 전) |
| D5 | single-hop / dual-hop | | single-hop | 비용, 우회 수단, 4.4절 | 32 끝 |
| D6 | single-hop override 리전 | `us-west-2` / `ap-northeast-2` | `us-west-2` | 4.4절의 근거 1 | 32 끝 |
| D7 | 어태치먼트 수락 | 자동(false) / 수동(true) | 랩은 false, 고객 운영은 true | 랩은 단순하게. 운영에서는 태그를 바꿀 때 자동으로 옮겨지는 위험을 막는다(2.2절) | 10 전 |
| D8 | egress 중앙화 시점 | 35(TGW 경유) / 40-d | 확인 항목 1이 통과하면 35 | egress 변경과 동서 변경을 떼어 놓는다 | 32 끝 |
| D9 | 경로 교체 방식 | 00 변수 / CLI 직접 / 40으로 소유권 이전 | 00 변수(3.3절) | 리소스마다 주인이 하나이고, 전환 상태가 한 파일에 보인다. CLI는 상태가 어긋나고, 소유권 이전은 import/removed가 필요하다 | 00 수정 전 |
| D10 | 카나리 EC2 | 둔다 / 안 둔다 | 둔다(`10.14.12.10`) | 32에서 send-to over TGW를 B 집합에 영향 없이 시험할 수 있다 | 00 |
| D11 | AS-IS VPC ANFW·NAT의 AZ 수 | 2(현재 코드) / 1 | 2 유지. 비용이 문제면 1 | 전환 동작은 AZ 수와 관계없다. 1로 줄이면 VPC 4개 × ANFW 엔드포인트 1개만큼 시간당 비용이 준다 | 00 apply 전 |
| D12 | 끊김 완료 기준 | 5.5절 | 5.5절의 값 | 고객과 합의할 출발점 | 30 전 |
| D13 | 서울 중앙 egress 정책 | AS-IS와 같게 / 차단 규칙 추가 | AS-IS와 같게 | 전환과 정책 변경을 섞지 않는다. 차단 시연은 오레곤(N5)에서 | 25 |
| D14 | 고객 외부 허용 목록(공인 IP) | - | 35 전에 새 공인 IP 등록 | egress 전환 직후 외부 연동이 실패하는 것을 막는다(실제 이전 때) | 35 전 |
| D15 | Regional NAT가 비대칭일 때 대안 | zonal NAT로 복귀 / Regional 유지 + 방화벽 1개로 반환 고정 / Regional 유지 + egress appliance mode 끔 + 서브넷별 반환 경로 | Regional 유지 + egress appliance mode 끔 + 서브넷별 반환 경로(재시험 120/120, 3차 기본값으로 40/40 × 3대). 통합안은 zonal | 반환 경로를 서브넷별로 두면 Regional NAT의 관리 편의를 지키면서 대칭이 된다. 서브넷을 늘릴 때 반환 경로도 함께 늘려야 한다 | 20 끝 |
| D16 | Regional NAT의 공인 IP 관리(고객 운영) | 자동 모드 / 수동 모드(AZ별 EIP 지정) / IPAM 풀 | 외부 허용 목록이 있으면 수동 모드나 IPAM 풀 | 자동 모드는 연결이 늘면 IP를 더 붙여 출발 IP가 바뀐다 | 35 전 |

## 부록

### A. 확인 항목 목록

사전 조사에서 "랩에서 직접 확인할 사항"으로 남긴 항목(1\~10)과 이 계획을 쓰며 새로 찾은 항목(11\~16)이다. 항목별 결과는 [검증 결과 부록 C](results.md#appendix-c)에 있다.

??? note "확인 항목: 사전 조사에서 남긴 것"
    | # | 확인 사항 | 단계 | 시험 | 합격 기준 |
    |---|---|---|---|---|
    | 1 | TGW rt 어태치먼트를 send-via·send-to로 실제 검사하는지, 0/0이 TGW로 전파되는지, 정적 0/0과의 우선순위 | 30, 32-2 | send-via는 I1\~I3과 `apne2-insp-fw` 로그. 0/0 전파는 R3. send-to는 K1과 공인 IP. 우선순위는 정적 블랙홀을 넣었다 빼기. TGW 문서상 정적이 이긴다(확인됨) | I1\~I3가 `apne2-insp-fw` 로그에 1회씩 남고, K1이 `egress-nat` 공인 IP로 나간다. R3에 Cloud WAN 0/0이 보이고, 정적 블랙홀을 넣으면 K1이 실패하고 빼면 1분 안에 복구된다 |
    | 2 | 같은 TGW 라우트 테이블 안 VPC 간 통신이 core network를 거치지 않는지 | 30 | E1, E2의 TGW Flow Logs pair attachment, R3의 경로 종류, insp 로그에 없음 | E1, E2의 TGW Flow Logs pair attachment가 상대 VPC의 TGW 어태치먼트이고, 그 흐름이 insp 로그에 0건 |
    | 3 | 통합안의 라우팅과 반환 경로 | 20(리전 내), 32(리전 간) | `integrated-*`에서 I4, I5, N4, N5, X1\~X4, K1. R2. 양방향이 같은 방화벽·AZ에 남는지 | `integrated-*`에서 표의 행이 모두 기대대로이고, 각 흐름의 양방향이 같은 방화벽·같은 AZ 로그에 남는다 |
    | 4 | 같은 VPC를 두 NFG에 넣을 수 있는지(어태치먼트 2개) | 20 | usw2-insp에 태그 없는 두 번째 cwatt 생성을 시도. 성공하면 임시 NFG에 넣는 것은 선택 시험 | 두 번째 cwatt 생성이 성공하거나 거부 메시지를 기록한다(어느 쪽이든 결과 확정이 합격) |
    | 5 | 한 리전 inspection이 장애일 때 dual-hop과 single-hop의 동작 | 32-3, 60 | 방화벽 고장 모사, 어태치먼트 제거, override 우회. X1, X2, I1 프로브 | 모드별 장애 중 X1, X2, I1의 끊김 시간과 override 우회 뒤 복구 시간을 기록한다. 우회 뒤 X1, X2가 다시 허용된다 |
    | 6 | TGW 피어링 하나에 rt 어태치먼트 여러 개 | 30(선택) | 빈 `prod-tgwrt2`로 두 번째 rt 어태치먼트 생성 | 두 번째 rt 어태치먼트 생성 성공 또는 거부 메시지를 기록한다 |
    | 7 | VPC 하나를 옮길 때 끊김과 롤백 시간 | 40(dev2), 35 | RB-40, RB-35 | 5.5절 기준(하위 단계마다 연속 실패 3초 이하, 롤백 1분 이하)을 dev2에서 만족 |
    | 8 | 오레곤 ANFW 지원과 가격 | 00 전, 20 | `aws ssm get-parameters-by-path --path /aws/service/global-infrastructure/regions/us-west-2/services/network-firewall`, Price List API. 실제 생성 성공 여부 | 오레곤에 ANFW가 실제로 생성되고, 두 리전의 시간·GB 요금을 기록한다 |
    | 9 | 문서에 없는 NFG 할당량 | 10 | `aws service-quotas list-aws-default-service-quotas --service-code networkmanager --region us-east-1`(us-west-2에서는 이 서비스가 조회되지 않는다) | networkmanager 기본 할당량 목록을 기록하고, 이 랩 구성(NFG 2개)이 한도 안에 있다 |
    | 10 | 정책 버전 | 10 | `base`를 2026.10으로 적용하고 LIVE 버전 확인(결정 D1) | LIVE 정책 버전이 2026.10이다(실패하면 2025.11로 적용되고 그 이유를 기록) |

??? note "확인 항목: 이 계획에서 추가한 것"
    | # | 확인 사항 | 단계 | 시험 | 합격 기준 |
    |---|---|---|---|---|
    | 11 | 고객 TGW들의 ASN이 같을 때(예: 기본값 64512) 다른 환경 경로가 BGP 루프 방지로 버려지는지 | 30 변형 | 두 TGW를 같은 ASN으로 만들어 R3에서 상대 환경 대역이 들어오는지 | 같은 ASN일 때 R3에 상대 환경 대역이 들어오는지 여부를 기록한다. 들어오지 않으면 고객 대응안(ASN 변경 등)을 결정 항목에 올린다 |
    | 12 | 정책 변경이 적용되는 시간(롤백 RTO) | 10, 20, 32 | RB-32 | 정책 적용 시작부터 LIVE, 그리고 데이터 경로가 바뀌는 시각까지를 3회 재고 최댓값을 기록. 실측 34회 215\~569초(중앙값 383초, 90% 468초)라 계획에는 변경 1회 10분으로 잡는다 |
    | 13 | 검사 방화벽이 바뀔 때 이미 맺어진 흐름이 유지되는지(ANFW stream exception policy 설정 포함) | 32, 40, 60 | `/stream` 프로브 | `/stream` 연결이 끊긴 시각과 다시 연결된 시각을 기록한다. 끊기면 예상된 영향으로 기록하고 고객 공지 항목에 넣는다 |
    | 14 | 로컬 egress 어태치먼트가 없을 때 다른 리전 egress로 넘어가는지 | 32-3(선택) | apne2-egress cwatt 제거 후 K1 | K1이 다른 리전 egress 공인 IP로 나가는지 아니면 실패하는지를 기록한다 |
    | 15 | 같은 VPC에 TGW 어태치먼트와 cwatt가 같은 attach 서브넷을 함께 쓸 수 있는지(추정: 가능) | 40-a | 생성 성공과 프로브 | TGW 어태치먼트와 cwatt가 같은 attach 서브넷에 함께 생성되고, 생성 중 B 집합 실패 0회 |
    | 16 | Regional NAT + AZ별 ANFW에서 중앙 egress 반환 경로가 대칭인지 | 20(오레곤 egress), 25(서울 egress) | 두 AZ의 워크로드에서 N4·N5·N1을 각각 여러 번(출발 포트를 바꿔 흐름을 AZ마다 분산) 보낸다. ANFW flow 로그에서 흐름마다 양방향이 같은 AZ 방화벽에 남는지, 실패나 `STREAM_BROKEN`이 있는지 본다. NAT 공인 IP가 AZ별로 다른지 본다 | 모든 흐름이 같은 AZ 방화벽에서 양방향으로 기록되고 실패 0회. 하나라도 비대칭이면 불합격으로 보고 D15를 결정한다 |

### B. 랩 설계 문서 수정 제안

??? note "lab-design.md에 반영할 항목"
    1. **단계 구조.** `25-seoul-shared/`를 추가한다. 40의 "VPC별 ANFW 제거"를 50으로 옮긴다. 35, 50, 60은 절차 단계라고 적는다. `terraform/policies/`를 추가하고 "정책은 10-core만 가진다"를 적는다.
    2. **경로 소유권.** 서울 VPC의 0/0과 10/8, TGW 전파는 00이 `seoul_vpc_state`로 가진다고 적는다. 지금 `modules/vpc`는 두 경로를 고정으로 만들고, 00의 출력 설명에는 "40 단계에서 경로 교체에 쓴다"고 되어 있다. 40에서 같은 목적지 경로를 만들면 충돌하므로 이 설명도 고친다.
    3. **NFG 이름.** `inspegress`를 뺀다. 통합안은 `inspection` NFG가 send-to까지 맡는 정책 프로필로 표현한다(4.2절).
    4. **서브넷 표.** insp VPC가 통합안 시험을 위해 NAT와 IGW를 가진다고 적는다. insp와 egress의 attach 라우트 테이블은 AZ별(`attach-rt-a`)이라고 적는다. 지금 모듈은 하나다.
    5. **테스트 EC2.** 예외로 카나리 `cwlab-apne2-dev2-ec2-c`(`10.14.12.10`)를 둔다. EICE는 dev2 것을 같이 쓴다.
    6. **ASN.** TGW ASN 65111/65112는 가정값이라고 적는다(D3). 같은 ASN 문제는 확인 항목 11에서 본다.
    7. **이름 표.** TGW rt 어태치먼트 `cwrtatt`(예: `cwlab-apne2-prod-cwrtatt`), 카나리 EC2, ANFW 로그 그룹(`/cwlab/<리전>/<vpc>/anfw/{alert,flow}`), TGW Flow Logs 그룹(`/cwlab/apne2/<env>/tgw/flow`), ADR 파일을 추가한다.
    8. **태그.** TGW rt 어태치먼트에도 `segment`(`prod`, `dev`)를 붙인다. insp cwatt는 appliance mode 켬, egress cwatt는 끔이라고 적는다.
    9. **접속.** "VPC마다 하나씩"을 "prod·dev VPC마다 하나씩"으로 고친다. insp와 egress에는 EC2가 없다.
    10. **범위.** AS-IS VPC ANFW는 alert만 남기고 차단하지 않는다는 것과 AS-IS 라우팅(1절)을 적는다. 전환 절차가 이 가정에 기댄다.
    11. **IP 체계 참고.** PROD(`10.11`, `10.12`, `10.21`, `10.22`)와 DEV(`10.13`, `10.14`, `10.23`, `10.24`)는 하나의 접두사로 묶이지 않는다. ANFW 규칙은 IP 세트로 쓴다. 데모 가독성을 위해 체계는 바꾸지 않는다.

### C. 배포 전 점검표

??? note "2026-12-16 조회 결과(읽기 전용)"
    | 항목 | 결과 | 판정 |
    |---|---|---|
    | 대상 계정 | 랩 전용 계정과 IAM 사용자 | 일치 |
    | Terraform 인증 | 00-seoul-asis `plan` 성공(236 to add, 0 change, 0 destroy). AWS 환경 변수를 모두 지운 상태에서 provider의 `profile = "cwan"`만으로 서울·오레곤 `aws_caller_identity`가 같은 계정을 반환 | 정상 |
    | 서울 기존 VPC | 기본 VPC 1개 `172.31.0.0/16` | 랩 CIDR(`10.11~10.19.0.0/16`)과 겹치지 않음 |
    | 오레곤 기존 VPC | 기본 VPC 1개 `172.31.0.0/16` | 랩 CIDR(`10.21~10.29.0.0/16`)과 겹치지 않음 |
    | 기존 TGW | 서울 0, 오레곤 0 | 충돌 없음 |
    | 기존 Cloud WAN 글로벌 네트워크 | 0 | 충돌 없음 |

    - 모든 조회와 배포는 랩 프로필(`cwan`)의 AWS CLI와 Terraform으로만 한다. 다른 계정으로 인증되는 도구는 쓰지 않는다.
    - apply 직전에 위 조회를 다시 실행해 바뀐 것이 없는지 확인한다.

## 근거

- https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-service-insertion.html
- https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policies-json.html
- https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-route-evaluation.html
- https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html
- 사전 조사 문서(`docs/research/2026-12-16-service-insertion-migration.md`)의 근거 목록
