# TGW → Cloud WAN 단계적 마이그레이션 검증

서울의 Transit Gateway(TGW) 환경을 서비스를 멈추지 않고 AWS Cloud WAN으로 옮기는 계획을 세우고, 실제 AWS 랩에서 처음부터 끝까지 네 번 실행해 검증했다. 네 번 모두 단계별 판정이 같았다. 계획은 그대로 실행할 수 있다.

## 무엇을 옮기는가

| 구분 | 서울(ap-northeast-2) | 오레곤(us-west-2) |
|---|---|---|
| 현재 | PROD VPC 2개, DEV VPC 2개. 환경별 TGW 2개(서로 연결 없음). VPC마다 Network Firewall과 NAT | 없음 |
| 목표 | 모든 VPC를 Cloud WAN에 연결. DEV ↔ PROD 검사는 Inspection VPC, 인터넷 출구는 Egress VPC로 모은다 | 같은 구조로 새로 만든다 |

![목표 구성: 서울(분리안)](diagrams/separated-seoul.png)

!!! note "Inspection VPC와 Egress VPC"
    Cloud WAN은 정책으로 트래픽을 검사용 VPC로 보낸다. DEV ↔ PROD처럼 VPC 사이를 오가는 흐름(동서)은 `send-via`로 Inspection VPC를 지나고, 인터넷으로 나가는 흐름은 `send-to`로 Egress VPC를 지난다. 두 VPC를 하나로 합치는 통합안도 함께 검토했다. 자세한 비교는 [마이그레이션 계획](migration-plan.md)에 있다.

## 단계 요약

| 단계 | 바꾸는 것 | 서비스 영향(랩 실측) |
|---|---|---|
| 00 | 현재 환경(AS-IS) 재현 | 없음 |
| 10 | Cloud WAN 코어 네트워크와 정책 골격 | 없음 |
| 20 | 오레곤 VPC와 공유 VPC를 Cloud WAN에 연결 | 없음(새 환경) |
| 25 | 서울 Inspection·Egress VPC 준비 | 없음 |
| 30 | 서울 TGW를 Cloud WAN에 연결(TGW 피어링) | 없음 |
| 32 | 정책 프로필 시험과 장애 시험 | 시험 중에만 |
| 35 | 서울 인터넷 출구를 Egress VPC로 전환 | 새 연결은 바로 새 출구로 나간다. 기존 인터넷 연결은 다시 맺어야 한다(출구 공인 IP가 바뀐다) |
| 40 | 서울 VPC를 하나씩 Cloud WAN에 직접 연결 | VPC당 최대 약 1분 30초 |
| 50 | 기존 TGW와 VPC별 방화벽·NAT 정리 | 없음(트래픽이 0인 것을 확인한 뒤) |
| 60 | 운영 훈련(정책 전환, 장애 대응) | 훈련 중에만 |

!!! info "랩 실측 요약"
    - 네 번의 실행에서 단계별 연결 시험 판정이 모두 같았다.
    - 서비스에 영향이 있는 단계는 35와 40이다. 40에서 VPC를 옮길 때 Cloud WAN을 거쳐 들어오는 흐름이 최대 약 1분 30초 끊겼다가 스스로 회복했다.
    - Cloud WAN 정책 변경은 한 번에 약 4\~10분 걸렸다. 계획에서는 10분으로 잡는다.

## 문서 안내

- [마이그레이션 계획](migration-plan.md): 단계별 절차, 확인 방법, 되돌리는 방법, 결정 항목
- [검증 결과](results.md): 네 번 실행한 결과, 단계별 소요 시간과 서비스 영향, 계획에 반영한 사항
- [구성도](diagrams/README.md): 단계별 구성도와 목표 구성
