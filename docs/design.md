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

## 사용자 1만~10만 단계

1. **병목과 장애 범위** — 반복 상품 조회와 정적 파일 전송이 웹 서버 및 주 DB에 부하를 만든다. 읽기 복제본의 지연은 오래된 조회 결과를 만들 수 있다. 복제본 한 대가 중단되면 지연 허용 조회 경로가 영향을 받고, 캐시 장애 시 DB로 요청이 몰릴 수 있다. 주 DB 쓰기 한계와 리전 전체 장애 범위는 계속 남는다.
2. **AWS 구성** — 앞 단계에 RDS for MySQL 읽기 복제본, CloudFront와 비공개 S3 원본, ElastiCache for Valkey를 추가한다. 정적 파일은 CloudFront가 S3에서 OAC로 가져오고 주문 API는 ALB로 보낸다. 앱은 캐시를 먼저 조회하고 미스 시 읽기 복제본에서 조회한 값을 TTL과 함께 저장하는 cache-aside 방식을 사용한다. 주문 직후 확인·재고 판정·쓰기에는 주 DB를 사용한다. 캐시는 서로 다른 AZ의 주 노드와 복제 노드, Multi-AZ 자동 장애 전환으로 구성한다. 캐시 무효화, 동시 미스 병합, DB 우회 요청 제한을 적용한다.
3. **개선되는 기둥과 비용·운영 부담** — **성능 효율성**은 CDN·캐시·읽기 분산으로 개선된다. **안정성**은 캐시 다중 AZ로 보완된다. 읽기 복제본 인스턴스·스토리지, 캐시 노드, CloudFront 요청·전송, S3 저장·요청 비용이 추가된다. 복제 지연 감시, TTL·무효화, 적중률 관리, 정적 파일 버전 관리가 필요하다.
4. **요청 흐름**

   ```mermaid
   flowchart LR
     U["사용자"]
     DNS["Route 53"]
     CDN["CloudFront"]
     subgraph REGION["서울 리전 · ap-northeast-2"]
       S3["S3 정적 파일 원본"]
       
       subgraph VPC["VPC"]
         ALB["ALB · 두 퍼블릭 서브넷"]
         
         subgraph A["가용영역 A"]
           WA["EC2 웹 서버 A"]
           P[("RDS 주 DB")]
           C["ElastiCache 주 노드"]
         end
         subgraph B["가용영역 B"]
           WB["EC2 웹 서버 B"]
           S[("RDS 대기 DB")]
           R[("RDS 읽기 복제본")]
           CR["ElastiCache 복제 노드"]
         end
       end
     end
     U -->|"DNS 조회"| DNS
     U -->|"정적 파일 HTTPS 요청"| CDN
     CDN -->|"캐시 미스 시 원본 조회 · OAC"| S3
     U -->|"주문 API HTTPS 요청"| ALB
     ALB -->|"트래픽 분산"| WA
     ALB -->|"트래픽 분산"| WB
     
     WA -->|"쓰기·최신 조회"| P
     WB -->|"쓰기·최신 조회"| P
     WA -->|"지연 허용 읽기 · 캐시 미스"| R
     WB -->|"지연 허용 읽기 · 캐시 미스"| R
     WA -->|"반복 조회·캐시 채우기"| C
     WB -->|"반복 조회·캐시 채우기"| C
     P -.->|"동기 복제"| S
     P -.->|"비동기 복제"| R
     C -.->|"캐시 비동기 복제"| CR
     
   ```

5. **draw.io 고도화** — 서울 리전 → VPC → AZ A·B → 퍼블릭·프라이빗 앱·데이터 서브넷을 그리고, 리전 밖 Route 53·CloudFront, 리전 안 VPC 밖 S3, VPC 안 ALB·EC2·RDS 주/대기/읽기 복제본·ElastiCache 주/복제 노드를 배치한다.

## 사용자 50만 단계

1. **병목과 장애 범위** — 웹 서버 두 대의 고정 용량이 피크 트래픽을 감당하기 어렵다. 확장 시 인스턴스 기동 시간이 필요하고, 웹 서버 증가가 DB 연결 수와 쓰기 부하를 늘린다. 한 AZ 장애 시 남은 AZ의 용량과 확장 여유가 처리량을 결정한다.
2. **AWS 구성** — 기존 데이터·캐시·정적 파일 구성을 유지하며 두 AZ의 프라이빗 앱 서브넷에 걸친 EC2 Auto Scaling 그룹을 추가한다. 최소 두 대와 AZ 분산을 기준으로 시작하고, ALBRequestCountPerTarget 또는 CPU 목표 추적으로 원하는 용량을 조절한다. 시작 템플릿, 인스턴스 준비 시간, ALB 상태 확인, 축소 시 연결 드레이닝을 설정한다. 세션은 공유 저장소에 두고 업로드는 S3에 저장한다. 최대 용량과 DB 연결 풀 상한은 부하 테스트로 결정한다.
3. **개선되는 기둥과 비용·운영 부담** — **성능 효율성**은 부하에 따른 웹 용량 조절로, **안정성**은 비정상 인스턴스 교체로 개선된다. **비용 최적화**는 한산한 시간의 축소로 개선될 수 있다. 피크 EC2·EBS·ALB 처리 비용과 지표 비용이 늘며, 확장 정책·배포·준비 시간·서비스 할당량 관리가 필요하다.
4. **요청 흐름**

   ```mermaid
   flowchart LR
     U["사용자"]
     DNS["Route 53"]
     CDN["CloudFront"]
     subgraph REGION["서울 리전 · ap-northeast-2"]
       S3["S3 정적 파일 원본"]
       
       subgraph VPC["VPC"]
         ALB["ALB · 두 퍼블릭 서브넷"]
         ASG["EC2 Auto Scaling 그룹 · AZ A·B"]
         subgraph A["가용영역 A"]
           WA["EC2 웹 서버 A · 가변 대수"]
           P[("RDS 주 DB")]
           C["ElastiCache 주 노드"]
         end
         subgraph B["가용영역 B"]
           WB["EC2 웹 서버 B · 가변 대수"]
           S[("RDS 대기 DB")]
           R[("RDS 읽기 복제본")]
           CR["ElastiCache 복제 노드"]
         end
       end
     end
     U -->|"DNS 조회"| DNS
     U -->|"정적 파일 HTTPS 요청"| CDN
     CDN -->|"캐시 미스 시 원본 조회 · OAC"| S3
     U -->|"주문 API HTTPS 요청"| ALB
     ALB -->|"트래픽 분산"| WA
     ALB -->|"트래픽 분산"| WB
     ASG -->|"용량 조절"| WA
     ASG -->|"용량 조절"| WB
     WA -->|"쓰기·최신 조회"| P
     WB -->|"쓰기·최신 조회"| P
     WA -->|"지연 허용 읽기 · 캐시 미스"| R
     WB -->|"지연 허용 읽기 · 캐시 미스"| R
     WA -->|"반복 조회·캐시 채우기"| C
     WB -->|"반복 조회·캐시 채우기"| C
     P -.->|"동기 복제"| S
     P -.->|"비동기 복제"| R
     C -.->|"캐시 비동기 복제"| CR
     
   ```

5. **draw.io 고도화** — 서울 리전·VPC·AZ A/B·퍼블릭/프라이빗 서브넷 경계에 기존 요소를 두고, 두 AZ의 EC2를 포괄하는 Auto Scaling 그룹 경계와 ALB 대상 그룹을 추가한다.

## 사용자 100만 단계

1. **병목과 장애 범위** — 주문 요청 안에서 알림·문서 생성 등 후속 작업을 완료하면 응답 시간이 늘고 외부 서비스 장애가 주문 응답에 전파된다. 큐 도입 후에는 적체 시간, Lambda 동시 실행 한도, 외부 서비스 처리 한도가 병목이다. 주문 저장용 주 DB의 쓰기 한계와 리전 장애는 여전히 전체 주문 서비스에 영향을 준다.
2. **AWS 구성** — 주문·재고 변경과 Outbox 이벤트를 주 DB의 한 트랜잭션으로 저장한 후 주문 접수 결과를 응답한다. 웹 서버의 발행 워커가 미발행 Outbox 레코드를 잠금/임대로 확보해 SQS에 전송하고 성공을 기록한다. 전송과 성공 기록 사이 장애는 재전송으로 복구한다. Lambda 이벤트 소스 매핑이 SQS를 폴링해 알림·영수증 생성 등 후속 작업을 처리한다. 이벤트 ID로 멱등 처리하고 가시성 제한 시간, 부분 배치 실패 응답, 최대 수신 횟수와 DLQ를 설정한다. 큐의 가장 오래된 메시지 나이와 DLQ를 감시하며 Lambda 동시성을 하위 서비스 처리량에 맞춘다. 프라이빗 웹 서버의 SQS 접근은 인터페이스 VPC 엔드포인트로 제공한다. 이 초안의 Lambda는 VPC 밖에서 실행하며 DB 직접 접근 없이 이벤트에 담긴 정보로 후속 작업을 수행한다.
3. **개선되는 기둥과 비용·운영 부담** — **안정성**은 후속 작업 장애 격리와 재시도로, **성능 효율성**은 주문 응답에서 후속 작업을 분리해 개선된다. SQS 요청, Lambda 요청·실행 시간, 로그, VPC 엔드포인트 비용이 추가된다. Outbox 정리·재발행, 멱등성 기록, DLQ 재처리, 큐 적체 및 외부 호출 실패 관리가 필요하다.
4. **요청 흐름**

   ```mermaid
   flowchart LR
     U["사용자"]
     DNS["Route 53"]
     CDN["CloudFront"]
     subgraph REGION["서울 리전 · ap-northeast-2"]
       S3["S3 정적 파일 원본"]
       Q["SQS 후속 작업 대기열"]
       L["Lambda 후속 작업"]
       DLQ["SQS DLQ"]
       subgraph VPC["VPC"]
         ALB["ALB · 두 퍼블릭 서브넷"]
         ASG["EC2 Auto Scaling 그룹 · AZ A·B"]
         subgraph A["가용영역 A"]
           WA["EC2 웹 서버 A · 가변 대수"]
           P[("RDS 주 DB")]
           C["ElastiCache 주 노드"]
         end
         subgraph B["가용영역 B"]
           WB["EC2 웹 서버 B · 가변 대수"]
           S[("RDS 대기 DB")]
           R[("RDS 읽기 복제본")]
           CR["ElastiCache 복제 노드"]
         end
       end
     end
     U -->|"DNS 조회"| DNS
     U -->|"정적 파일 HTTPS 요청"| CDN
     CDN -->|"캐시 미스 시 원본 조회 · OAC"| S3
     U -->|"주문 API HTTPS 요청"| ALB
     ALB -->|"트래픽 분산"| WA
     ALB -->|"트래픽 분산"| WB
     ASG -->|"용량 조절"| WA
     ASG -->|"용량 조절"| WB
     WA -->|"쓰기·최신 조회"| P
     WB -->|"쓰기·최신 조회"| P
     WA -->|"지연 허용 읽기 · 캐시 미스"| R
     WB -->|"지연 허용 읽기 · 캐시 미스"| R
     WA -->|"반복 조회·캐시 채우기"| C
     WB -->|"반복 조회·캐시 채우기"| C
     P -.->|"동기 복제"| S
     P -.->|"비동기 복제"| R
     C -.->|"캐시 비동기 복제"| CR
     WA -->|"Outbox 이벤트 발행"| Q
     WB -->|"Outbox 이벤트 발행"| Q
     Q -->|"이벤트 소스 매핑 폴링·배치 전달"| L
     Q -->|"최대 수신 횟수 초과"| DLQ
   ```

5. **draw.io 고도화** — 서울 리전·VPC·AZ·서브넷 및 Auto Scaling 경계를 유지하고, 리전 안 VPC 밖에 SQS·Lambda·DLQ, VPC 안에 SQS 인터페이스 엔드포인트를 추가하며 Outbox 발행과 소비 경로를 표시한다.

## 설계 전제

각 단계는 누적 확장안이다. 사용자 수는 동시 접속 수를 뜻하지 않으며, 100만 명 처리 가능 여부는 요청률·주문률·쿼리·지연 목표를 정한 부하 시험으로 검증한다. 도식의 ALB와 Auto Scaling 그룹은 두 AZ에 걸친 논리 구성이다. 대기 DB에는 앱 읽기 요청을 보내지 않는다.

## 참고 문서

- [AWS Well-Architected Framework의 기둥](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html)
- [Elastic Load Balancing의 요청 분산과 상태 확인](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)
- [Amazon RDS 다중 AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)

- [RDS 읽기 복제본과 복제 지연](https://aws.amazon.com/rds/faqs/)
- [Lambda의 SQS 처리와 재시도](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

## 100만 사용자 전체 구성

```mermaid
flowchart LR
  U["사용자"]
  DNS["Route 53"]
  CDN["CloudFront"]
  subgraph REGION["서울 리전 · ap-northeast-2"]
    S3["S3 정적 파일 원본"]
    Q["SQS 후속 작업 대기열"]
    L["Lambda 후속 작업"]
    DLQ["SQS DLQ"]
    subgraph VPC["VPC"]
      ALB["ALB · 두 퍼블릭 서브넷"]
      ASG["EC2 Auto Scaling 그룹 · AZ A·B"]
      subgraph A["가용영역 A"]
        WA["EC2 웹 서버 A · 가변 대수"]
        P[("RDS 주 DB")]
        C["ElastiCache 주 노드"]
      end
      subgraph B["가용영역 B"]
        WB["EC2 웹 서버 B · 가변 대수"]
        S[("RDS 대기 DB")]
        R[("RDS 읽기 복제본")]
        CR["ElastiCache 복제 노드"]
      end
    end
  end
  U -->|"DNS 조회"| DNS
  U -->|"정적 파일 HTTPS 요청"| CDN
  CDN -->|"캐시 미스 시 원본 조회 · OAC"| S3
  U -->|"주문 API HTTPS 요청"| ALB
  ALB -->|"트래픽 분산"| WA
  ALB -->|"트래픽 분산"| WB
  ASG -->|"용량 조절"| WA
  ASG -->|"용량 조절"| WB
  WA -->|"쓰기·최신 조회"| P
  WB -->|"쓰기·최신 조회"| P
  WA -->|"지연 허용 읽기 · 캐시 미스"| R
  WB -->|"지연 허용 읽기 · 캐시 미스"| R
  WA -->|"반복 조회·캐시 채우기"| C
  WB -->|"반복 조회·캐시 채우기"| C
  P -.->|"동기 복제"| S
  P -.->|"비동기 복제"| R
  C -.->|"캐시 비동기 복제"| CR
  WA -->|"Outbox 이벤트 발행"| Q
  WB -->|"Outbox 이벤트 발행"| Q
  Q -->|"이벤트 소스 매핑 폴링·배치 전달"| L
  Q -->|"최대 수신 횟수 초과"| DLQ
```
