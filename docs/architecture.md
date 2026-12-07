```mermaid
flowchart LR
    User["사용자"]
    DNS["Route 53"]
    CDN["CloudFront"]
    Bucket["S3 버킷"]

    subgraph VPC["VPC"]
        subgraph Public["퍼블릭 서브넷 · AZ A/B"]
            ALB["인터넷 연결 ALB"]
        end
        subgraph Private["프라이빗 앱 서브넷 · AZ A/B"]
            subgraph EKS["Amazon EKS 워커 노드 영역"]
                Controller["AWS Load Balancer Controller"]
                Ingress["Kubernetes Ingress"]
                Service["Kubernetes Service · ClusterIP"]
                subgraph Deployment["웹 Deployment · 복제본 2개"]
                    PodA["웹 파드 A · AZ A"]
                    PodB["웹 파드 B · AZ B"]
                end
            end
        end
        subgraph Database["프라이빗 DB 서브넷 · AZ A/B"]
            Primary["RDS 주 DB · AZ A"]
            Standby["RDS 대기 DB · AZ B"]
        end
    end

    User -->|DNS 조회| DNS
    User -->|정적 파일 요청| CDN
    CDN -->|정적 파일 조회| Bucket
    User -->|HTTPS 요청| ALB
    ALB -->|HTTP 전달 · 파드 IP| PodA
    ALB -->|HTTP 전달 · 파드 IP| PodB
    PodA -->|읽기·쓰기| Primary
    PodB -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby
    Controller -. Ingress 감시 .-> Ingress
    Controller -. ALB 및 IP 타깃 그룹 구성 .-> ALB
    Ingress -. 백엔드 서비스 지정 .-> Service
    Service -. 라벨 셀렉터로 선택 .-> PodA
    Service -. 라벨 셀렉터로 선택 .-> PodB
```

- **웹 트래픽**은 ALB에서 TLS를 종료합니다. ALB는 IP 타깃 모드에서 각 파드로 HTTP 요청을 직접 전달합니다.
- **파드 배치**는 두 가용 영역에 걸친 워커 노드와 토폴로지 분산 제약을 전제로 합니다.
- **점선**은 Kubernetes 구성 관계와 RDS 동기 복제를 표시합니다.
