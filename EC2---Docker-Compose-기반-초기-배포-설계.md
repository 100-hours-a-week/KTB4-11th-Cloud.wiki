# 1. 초기 서비스 규모 정의

## 1. 

## 2. 서버 구성 요소

### 1. 서버 구성 - 초안

```jsx
사용자
  ↓
Route53
  ↓
Internet Gateway
  ↓
Public Subnet
  ↓
EC2
 ├─ Nginx
 ├─ Frontend
 └─ Backend
      ├─ Redis
      └─ 외부 증권사 API / WebSocket
  ↓                  ↓
Private Subnet       ↓
  ↓                  ↓
EC2                  ↓
 └─ AI               ↓
  ↓                  ↓
  
[         RDS        ]
```

- Backend 를 Public Subnet에 배치한 이유
    - 초기 외부 통신 비용 절감: 외부 증권사에 API로 주가 시세를 요청해야한다. private subnet에 배치하면 인터넷 통신을 위해 추가 구성 및 추가 비용 발생
    - private subnet에 두지 않은 대신 보안 그룹에서는 백엔드 포트를 노출 시키지 않고,
    - 대신 public subnet에 있으니, “/api/백엔드경로”로 호출 시 사용자가 호출 가능하다는 단점
- Redis는 분리하지 않은 이유
    - 여러 서버가 공유하는 구조가 아니고 Backend 내부 캐시 용도로만 사용, 아직 분리할 필요성을 느끼지 못함
    - 다만, EC2 장애 시 함께 중단됨
- ALB를 사용하지 않은 이유
    - ALB는 트래픽 분산하는 역할, 분산할 서버가 없고 1대씩 존재하므로 사용하지 않음

### 2. 서버 구성 - 확정안

```jsx
                    사용자
                      │
                ┌─────┴─────┐
                │           │
                ▼           ▼
           CloudFront    /api 요청
                │           │
                ▼           ▼
               S3       Public EC2
              React      ├─ Nginx
                         ├─ Backend (외부 증권사 API / WS 호출)
                         └─ Redis
                              │
                              │
                              ▼
Private Subnet                R
└─ AI EC2 ──────────────────→ D
                              S
```

- 이 구조를 고려하게 된 이유는 첫번째 구조에서 “대신 public subnet에 있으니, “/api/백엔드경로”로 호출 시 사용자가 호출 가능하다는 단점”이 존재하였기 때문입니다.’
    - React는 정적 파일 기반이므로 Backend EC2에서 함께 제공하기보다 S3 + CloudFront로 분리하는 구조를 고려해보았습니다.
    - 장점
        - Frontend와 Backend의 배포 파이프라인을 독립적으로 구성 가능하다
        - 초기 목표 사용자는 약 1,500명이며, CloudFront Free 플랜은 월 100GB 데이터 전송, 100만 요청을 포함하므로 초기 비용 부담이 좀 덜어질 것으로 예상 (그치만 실제로 얼마나 감소할지는 구체적으로 비용 계산 필요)
        - CloudFront에서 정적 파일을 전달하므로 백엔드의 정적 파일 처리, 네트워크 부하 감소
- Backend를 어느 서브넷에 둘지는 여전히 고민
    1. Public EC2에 둘 경우
        - Backend가 외부 증권사 API을 통해 실시간 시세를 지속적으로 받아와야 하는데, Internet Gateway를 통해 직접 외부와 통신 가능하므로 구조 단순, 추가 비용 없음
        - Public EC2에 Nginx를 두는 이유
            - 외부 HTTPS :443 요청 처리 (전송 시 암호화)
            - `/api` 요청을 내부 Backend 포트로 Reverse Proxy하여 Backend의 `8080` 포트를 직접 외부에 노출하지 않음
        - 단점
            - EC2 자체가 Public IP를 가지므로 Private EC2보다 공격 표면이 넓음 → IP/api 경로로 백엔드 호출 가능
            - 따라서 보안 요구가 커지는 시점에는 Private Backend 구조를 재검토함
    2. Private EC2에 둘 경우
        - 장점
            - Backend EC2 자체에 Public IP를 부여하지 않으므로 인터넷에서 인스턴스로 직접 접근할 수 없으므로 네트워크 격리, 보안 쪽에서는 Public EC2보다 유리
        - 단점
            - 사용자 API 요청을 Backend에 전달할 ALB 등 추가 작업 필요
            - 외부 증권사 API를 호출하기 위해서  NAT Gateway 필요