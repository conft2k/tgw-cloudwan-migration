# 구성도

마이그레이션 단계마다 서울 구성이 어떻게 바뀌는지 그렸다. 그림 번호는 [마이그레이션 계획](../migration-plan.md)의 단계 번호와 같다. 오레곤은 단계 20에서 만든 뒤 바뀌지 않으므로 한 장이다.

!!! note "그림 읽는 법"
    - **번호**는 대표 흐름의 순서다. 각 구간을 결정하는 라우트와 정책은 그림의 범례에 적었다. 번호가 없는 선은 같은 흐름의 이어지는 구간이거나 나머지 연결이다.
    - **점선**은 이 단계에서 새로 만들거나 지우는 것, 또는 남아 있지만 쓰지 않는 경로다. 어느 쪽인지는 노드의 "신규", "삭제"와 범례에 적었다.
    - **Core network** 상자 안에 엣지, 세그먼트(prod, dev), 네트워크 기능 그룹(NFG: inspection, egress)을 따로 그렸다. VPC에서 나온 선이 닿는 세그먼트나 NFG가 그 어태치먼트의 소속이다. 통합안 그림에는 쓰지 않는 NFG egress와 Egress VPC를 그리지 않았다.
    - **AZ와 서브넷**은 방화벽(ANFW) 엔드포인트가 있는 VPC에만 그렸다. 트래픽이 어느 AZ의 방화벽을 지나는지가 중요한 VPC이기 때문이다. 방화벽이 없는 workload VPC는 VPC 상자 하나로 줄였다.
    - **IGW**는 VPC 경계에 있다. Regional NAT GW는 서브넷 없이 VPC에 하나다.
    - 상자 제목은 영어다. AZ는 서울 ap-northeast-2a·2c, 오레곤 us-west-2a·2b다.

## 목표 구성

### 분리안(권장): Inspection VPC와 Egress VPC를 나눈다

![분리안 목표 구성: 서울](separated-seoul.png)

DEV ↔ PROD는 Inspection VPC에서, 인터넷은 Egress VPC에서 검사한다. Egress VPC는 Regional NAT GW 하나를 쓴다.

!!! note "Egress VPC가 Regional NAT를 쓸 수 있는 이유"
    Regional NAT는 라우트 테이블이 VPC에 하나라서, 응답이 들어온 AZ와 다른 AZ의 방화벽으로 돌아갈 수 있다. 방화벽은 갈 때와 올 때가 같아야 흐름을 정상으로 처리한다. 그래서 두 가지를 함께 쓴다.

    1. Egress 어태치먼트의 appliance mode를 끈다. 흐름이 출발지와 같은 AZ의 방화벽으로 들어온다.
    2. Regional NAT 라우트 테이블에 workload 서브넷별 반환 경로(`10.1X.11.0/24 → AZ a`, `10.1X.12.0/24 → AZ c` 방화벽)를 넣는다.

    workload 서브넷을 늘리면 반환 경로도 함께 늘려야 한다.

### 통합안: Inspection VPC가 인터넷 출구까지 맡는다

![통합안 목표 구성: 서울](integrated-seoul.png)

DEV ↔ PROD(`send-via`)와 인터넷(`send-to`)이 모두 Inspection VPC를 지난다. Egress VPC는 쓰지 않는다.

!!! note "통합안은 AZ별(zonal) NAT GW를 쓴다"
    Inspection 어태치먼트는 DEV ↔ PROD 흐름의 대칭을 위해 appliance mode를 켜야 한다. 그러면 흐름이 출발지와 다른 AZ로 들어올 수 있어 Regional NAT의 반환 경로로는 대칭을 보장할 수 없다. AZ마다 NAT GW를 두면 응답이 들어온 AZ의 방화벽으로 그대로 돌아간다.

## 단계별 구성(서울)

### 단계 00: 현재 환경

![단계 00: 서울 현재 환경](stage00.png)

### 단계 10: Cloud WAN 기본 골격

![단계 10: Cloud WAN 기본 골격](stage10.png)

### 단계 20: 오레곤 구성(목표 구성과 같다)

![단계 20: 오레곤 구성](oregon.png)

### 단계 25: 서울 공유 VPC(Inspection·Egress) 준비

![단계 25: 서울 공유 VPC 준비](stage25.png)

### 단계 30: 서울 TGW를 Cloud WAN에 연결

![단계 30: 서울 TGW를 Cloud WAN에 연결](stage30.png)

단계 32는 정책만 바꾸므로 구성이 30과 같다.

### 단계 35: 서울 인터넷 출구를 Egress VPC로 전환

![단계 35: 서울 인터넷 출구를 Egress VPC로 전환](stage35.png)

번호는 dev2 AZ a에서 인터넷으로 나가는 경로 순서다.

### 단계 40: 서울 VPC를 하나씩 옮기기(dev2를 옮긴 상태)

![단계 40: dev2를 옮긴 상태](stage40.png)

### 단계 50: 기존 TGW 정리

![단계 50: 기존 TGW 정리](stage50.png)

단계 60은 정책만 바꾸므로 구성이 50과 같다. 분리안으로 정하면 단계 50에서 Inspection VPC의 NAT GW와 IGW도 지운다.
