```mermaid
flowchart LR
    User["사용자"]
    DNS["Route 53"]
    CDN["CloudFront"]
    Bucket["S3 버킷"]

    subgraph VPC["VPC"]
        subgraph Public["퍼블릭 서브넷"]
            ALB["ALB"]
        end
        subgraph Private["프라이빗 서브넷"]
            WebA["EC2 웹 서버 A"]
            WebB["EC2 웹 서버 B"]
            Primary["RDS 주 DB"]
            Standby["RDS 대기 DB"]
        end
    end

    User -->|DNS 조회| DNS
    User -->|정적 파일 요청| CDN
    CDN -->|정적 파일 조회| Bucket
    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달| WebA
    ALB -->|HTTPS 요청 전달| WebB
    WebA -->|읽기·쓰기| Primary
    WebB -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby
```
