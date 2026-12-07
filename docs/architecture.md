# 참조 아키텍처 도식 (Kubernetes 적용)

Amazon EKS 기반으로 웹 애플리케이션을 컨테이너화하고, Kubernetes Ingress 및 Service를 통해 Pod에 트래픽을 분산하는 구조입니다.

- **퍼블릭 서브넷**: Application Load Balancer(ALB)
- **프라이빗 서브넷**: Amazon EKS 워커 노드 및 웹 애플리케이션 Pod
- **트래픽 처리**: ALB → Kubernetes Ingress → Service → 웹 애플리케이션 Pod
- **데이터베이스**: Pod에서 RDS 주 DB로 읽기·쓰기
- **고가용성**: RDS 주 DB에서 대기 DB로 동기 복제(점선)

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[(S3 버킷)]

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 조회| S3

    subgraph VPC["VPC"]
        direction LR

        subgraph PublicSubnet["퍼블릭 서브넷"]
            ALB[Application Load Balancer]
        end

        subgraph PrivateAppSubnet["프라이빗 서브넷 - EKS 워커 노드"]
            subgraph EKS["Amazon EKS 클러스터"]
                Ingress[Kubernetes Ingress]
                Service[Kubernetes Service]
                subgraph Deployment["웹 애플리케이션 Deployment"]
                    PodA[웹 애플리케이션 Pod A]
                    PodB[웹 애플리케이션 Pod B]
                end
                Ingress -->|요청 라우팅| Service
                Service -->|트래픽 분산| PodA
                Service -->|트래픽 분산| PodB
            end
        end

        subgraph PrivateDBSubnet["프라이빗 서브넷 - DB 계층"]
            PrimaryDB[(RDS 주 DB)]
            StandbyDB[(RDS 대기 DB)]
        end

        ALB -->|HTTPS 요청 전달| Ingress
        PodA -->|읽기·쓰기| PrimaryDB
        PodB -->|읽기·쓰기| PrimaryDB
        PrimaryDB -.->|동기 복제| StandbyDB
    end

    User -->|HTTPS 요청| ALB
```
