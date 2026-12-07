# 쇼핑몰 주문 웹 서비스 설계 초안

배포 리전은 AWS 서울(`ap-northeast-2`)이다. 1명은 초기 기능 검증 단계, 1,000명은 확장 검토 단계로 가정한다. 사용자 수만으로 동시 접속 수나 초당 주문 수를 알 수 없으므로, 인스턴스 크기와 목표 용량은 피크 요청을 재현해 결정한다. AZ A·B는 서로 다른 가용영역을 뜻한다.

## 사용자 1명 단계

1. **병목과 장애 범위** — 웹 앱과 MySQL이 한 EC2의 CPU·메모리·디스크 I/O를 공유한다. 주문 처리와 DB 백업이 겹치면 응답이 느려질 수 있다. EC2나 AZ A가 중단되면 웹 접속과 주문 처리가 함께 멈춘다. DB 장애만 발생해도 주문 조회와 저장이 중단된다.
2. **AWS 구성** — 서울 리전의 VPC에 AZ A의 퍼블릭 서브넷 하나를 두고 EC2 한 대에 웹 앱과 MySQL을 배치한다. EC2는 인터넷 게이트웨이를 통해 HTTPS 요청을 받는다. MySQL은 루프백 주소에 바인딩하고 주문 DB는 EBS에 저장하며 별도로 백업한다.
3. **개선되는 기둥과 비용·운영 부담** — **비용 최적화** 측면에서 EC2 한 대와 EBS로 시작해 고정비를 낮춘다. EC2·EBS·퍼블릭 IPv4·백업 저장 비용이 들며, OS 및 DB 패치와 백업 복구 검증은 직접 맡는다.
4. **요청 흐름**

   ```mermaid
   flowchart LR
     U["사용자"]
     subgraph VPC1["VPC · 서울 리전"]
       subgraph AZ1["가용영역 A"]
         WEB1["퍼블릭 서브넷 · EC2 웹 앱 + 로컬 MySQL"]
       end
     end
     U -->|HTTPS 주문 조회·등록| WEB1
   ```

5. **draw.io 고도화** — 서울 리전 → VPC → AZ A → 퍼블릭 서브넷 경계를 그리고, VPC 경계에 인터넷 게이트웨이, 퍼블릭 서브넷에 EC2(웹 앱·MySQL)와 연결된 EBS를 표시한다.

## 사용자 1,000명 단계

1. **병목과 장애 범위** — 앞 단계의 웹과 DB 간 자원 경합, EC2·AZ 단일 장애점을 줄인다. 웹 서버 한 대나 AZ 하나에 장애가 나면 정상 AZ의 웹 서버가 트래픽을 맡는다. 이때 남은 서버 한 대가 처리할 수 있는 용량으로 줄어든다. 주 DB 장애 시 자동 전환 중 주문 조회·저장이 일시 중단될 수 있다. 정상 운영 중에도 주 DB의 쿼리·연결 수·쓰기 처리량이 병목이 될 수 있고, 서울 리전 전체 장애는 서비스 전체에 영향을 준다.
2. **AWS 구성** — 인터넷용 ALB 하나를 AZ A·B의 퍼블릭 서브넷에 연결한다. 각 AZ의 프라이빗 앱 서브넷에 EC2 웹 서버 한 대씩 배치하고 같은 대상 그룹에 등록한다. 두 웹 서버는 로그인 세션 등 요청 처리에 필요한 상태를 공유한다. 각 AZ의 프라이빗 DB 서브넷을 DB 서브넷 그룹에 넣고 Amazon RDS for MySQL 다중 AZ DB 인스턴스를 배치한다. 정상 상태에서는 주 DB(A)가 읽기·쓰기를 처리하고 대기 DB(B)는 동기 복제와 장애 전환에 쓰인다. DB 전환 후에는 웹 앱이 같은 RDS 엔드포인트로 재연결한다.
3. **개선되는 기둥과 비용·운영 부담** — **안정성**은 ALB 상태 확인에 따른 트래픽 분산과 RDS 자동 장애 전환으로, **성능 효율성**은 두 웹 서버의 요청 분담과 웹·DB 자원 분리로 개선된다. **보안**은 웹 서버와 DB의 프라이빗 배치 및 ALB → 웹 → DB로 제한한 보안 그룹 규칙으로 개선된다. ALB 사용 시간·LCU, EC2 두 대와 EBS, RDS 다중 AZ 인스턴스·스토리지 비용이 추가된다. 두 웹 서버의 배포 일치, ALB 상태 확인, DB 전환 시 재연결, 주문 재시도 시 중복 방지, 단일 AZ 용량 검증이 운영 항목으로 늘어난다. 동기 복제로 DB 쓰기 지연이 늘어날 수 있다.
4. **정상 운영 시 요청과 복제 흐름**

   ```mermaid
   flowchart LR
     U["사용자"]
     subgraph VPC2["VPC · 서울 리전"]
       ALB["ALB 1개 · AZ A·B 퍼블릭 서브넷"]
       subgraph AZA["가용영역 A"]
         WEBA["EC2 웹 서버 A"]
         PRIMARY["RDS 주 DB"]
       end
       subgraph AZB["가용영역 B"]
         WEBB["EC2 웹 서버 B"]
         STANDBY["RDS 대기 DB"]
       end
     end
     U -->|HTTPS 주문 조회·등록| ALB
     ALB -->|웹 요청·상태 확인| WEBA
     ALB -->|웹 요청·상태 확인| WEBB
     WEBA -->|RDS 엔드포인트로 SQL 읽기·쓰기| PRIMARY
     WEBB -->|RDS 엔드포인트로 SQL 읽기·쓰기| PRIMARY
     PRIMARY -. 동기 복제 .-> STANDBY
   ```

5. **draw.io 고도화** — 서울 리전 → VPC → AZ A·B → 각 AZ의 퍼블릭·프라이빗 앱·프라이빗 DB 서브넷 경계를 그리고, 퍼블릭 서브넷 두 곳에 연결된 ALB 하나, 앱 서브넷의 EC2 A·B, DB 서브넷의 RDS 주 DB(A)·대기 DB(B)를 표시한다.

## 참고 문서

- [AWS Well-Architected Framework의 기둥](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html)
- [Elastic Load Balancing의 요청 분산과 상태 확인](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)
- [Amazon RDS 다중 AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
