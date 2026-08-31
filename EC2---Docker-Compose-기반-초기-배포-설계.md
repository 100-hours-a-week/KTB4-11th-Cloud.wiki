# 1. 초기 서비스 규모 정의
## 1. 산정 기준

- 산정 기간: 출시 후 21일
- 대상: 국내 V1 서비스
- 투자 방식: AI 위임 비율 100%
- 사용자 흐름: 로그인 → 모의계좌 개설 → AI 투자 시작 → 현황·매매 내역·판단 근거 조회
- 모든 수치는 초기 전환율과 사용자 행동을 기반으로 한 가정값
## 2. 예상 사용자 수

## 2. 사용자 수 산정

| 단계 | 계산 근거 | 예상 인원 |
|---|---:|---:|
| 스토어 방문자 | 초기 유입 가정 | 525명 |
| 설치 사용자 | 525 × 설치 전환율 25% | 약 131명 |
| 가입자 | 131 × 가입 완료율 35% | 약 46명 |
| 모의계좌 개설자 | 46 × 개설률 70% | 약 32명 |
| AI 활성 사용자 | 32 × AI 투자 시작률 86% | 약 28명 |

> 평균 DAU, Peak DAU, Peak 동시 사용자(PCU)는 재방문율과 동시 접속률에 대한 별도 가정이 필요하므로 위 퍼널만으로는 산정하지 않는다.

## 3. 사용자 시나리오 기반 트래픽

### 사용자 행동 가정
> 위임률 100% 가정
- 사용자 1명당 일일 접속: 2회
- 활성 세션 1회당 Backend API 요청: 6회
- 활성 세션 1회당 화면 조회: 4회
- AI 판단 실행: 거래일당 2회
- 실시간 시세 WebSocket: 사용자 1명당 1개 연결

### 트래픽 계산

항목 | 계산식 | 결과
-- | -- | --
일일 사용자 세션 | 16명 × 2회 | 32회
일일 Backend 요청 | 32세션 × 6회 | 192회
일일 화면 조회 | 32세션 × 4회 | 128회
일반 Peak Backend 요청 | 16명 × 6회 ÷ 20초 | 약 4.8 RPS
집중 요청 상황 | 16명 × 6회 ÷ 10초 | 약 9.6 RPS
WebSocket 동시 연결 | 16명 × 1개 | 16개
WebSocket 신규 연결 | 16개 ÷ 10초 | 약 1.6개/초
실시간 시세 메시지 | 16명 × 초당 1회 | 약 16개/초
AI 작업 수/판단 회차 | 동시 AI 사용자 기준 | 16개
AI 작업 수/거래일 | 16개 × 2회 | 32개


## 4. 최종 산정값

- 예상 가입자: **300명**
- 예상 모의계좌 개설자: **210명**
- 예상 AI 활성 사용자: **180명**
- 평균 DAU: **27명**
- 이벤트 Peak DAU: **110명**
- Peak 동시 사용자: **15~20명**
- 트래픽 계산 대표 PCU: **16명**
- Backend Peak Traffic: **약 8~10 RPS**
- Backend 설계 목표: **20 RPS**
- WebSocket 동시 연결: **약 16개**
- AI 작업량: **거래일당 약 32개**

## 2. 서버 구성 요소

<h1>어떤 CSP를 선택할 것인가</h1>

구분 | AWS (Amazon) | Azure (Microsoft) | GCP (Google)
-- | -- | -- | --
핵심 강점 | 시장 점유율 1위, 가장 방대하고 성숙한 서비스 생태계 | MS 소프트웨어(Windows, SQL Server) 및 엔터프라이즈 환경과의 강력한 연동 | 데이터 분석(BigQuery), AI/머신러닝, 쿠버네티스 원천 기술 기반의 컨테이너 환경
추천 대상 | 범용적인 서비스 구축, 대규모 트래픽 처리, 스타트업부터 대기업까지 | 기존에 Windows 서버나 MS Office 365, Active Directory를 많이 쓰는 기업 | 데이터 인프라 구축, AI/ML 모델 학습 및 대형 데이터 분석이 중심인 기업
AI 플랫폼 | Bedrock (Anthropic, Meta 등 다중 모델 지원) | Azure OpenAI (GPT-4o, DALL-E 등 OpenAI 독점 제휴) | Vertex AI (Gemini 기반 생태계)


<p>++ NCP까지</p>
<ul>
<li>
<p>일단 GCP는 서비스 규모가 클수록, 오래 사용할 수록 가격이 낮아지는 체제</p>
</li>
<li>
<p>AI 플랫폼은 Gemini 기반 생태계 ← Gemini를 안쓸 경우 생기는 불이익이 있나?</p>
</li>
<li>
<p>Azure - MS 소프트웨어 연동과 강점이 있음.</p>
<p><a href="https://www.quora.com/What-are-the-drawbacks-of-Microsoft-Azure">https://www.quora.com/What-are-the-drawbacks-of-Microsoft-Azure</a> <a href="https://www.knowledgehut.com/blog/cloud-computing/microsoft-azure-advantages-and-disadvantages">https://www.knowledgehut.com/blog/cloud-computing/microsoft-azure-advantages-and-disadvantages</a></p>
<ul>
<li>복잡한 가격 구조 : 복잡한 가격 모델, 다양한 요소가 비용에 영향을 미치는 구조로, 기업이 비용을 정확하게 예측하기 어렵다고 함.
<ul>
<li>데이터 송출, 디스크 I/O 또는 지역 간 트래픽을 정확하게 모델링하지 않으면 예상치 못한 요금이 발생할 수 있습니다.</li>
</ul>
</li>
<li>모니터링하고 관리하는데 전용 도구와 지식이 별도로 필요</li>
<li>그러나 강력한 보안 제공</li>
<li>학습 곡선이 가파름 → 지속적인 교육과 플랫폼별 전문 지식이 필요
<ul>
<li>추가 학습 시간이 필요</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>GCP</strong></p>
<ul>
<li>AI/ 데이터 분석 위주면 적합하다고 하긴함 ← 우리 서비스 특성상 AWS보다 더 큰 장점이 발생하지 않을까</li>
<li>AWS 보다 제공하는 서비스 수가 적음 → 그러나 핵심 기능은 거의 대응되는 것으로 알고 있음.</li>
<li>AI/데이터분석/컨테이너 편의성 : GCP 강점 → 이것도 Vertex AI(Gemini)를 중심으로 파이프라인을 구성할 계획이라면 이득임
<ul>
<li>근데 우리 구성엔 Vertex AI가 고려되지 않음 그리고 그러면 LLM 사용이 한정적이어짐.</li>
</ul>
</li>
<li>AWS에 비해 특정 서드파티 솔루션이나 국내 레퍼런스가 부족할 수 있음
<ul>
<li>국내 점유율 10%라고함.</li>
</ul>
</li>
<li>일단 빠르게 배포해야하는 스타트업 특성상 GCP를 안쓸 이유가 있다기 보다 굳이 익숙한 AWS를 버리고 쓸만큼 GCP가 제공하는 AI지원이 큰가를 생각해봐야함</li>
</ul>
</li>
</ul>
<!-- notionvc: 3b19132b-39ab-412a-819b-1818731f1e73 -->

### 1. AWS VS GCP

<h1>1. MLOps</h1>

기준 | AWS | GCP
-- | -- | --
MLOps 플랫폼 | SageMaker | Vertex AI
파이프라인 | SageMaker Pipelines | Vertex AI Pipelines
모델 레지스트리 | SageMaker Model Registry | Vertex AI Model Registry
학습·배포·모니터링 | SageMaker 내부 서비스 중심 | Vertex AI 내부 통합
데이터 분석 연계 | S3·Glue·EMR·Redshift 조합 | BigQuery 연계가 강함
생성형 AI 연계 | Bedrock + SageMaker 조합 | Vertex AI 안에서 통합
운영 방식 | 서비스 조합 성격이 강함 | 하나의 AI 플랫폼처럼 묶여 있음


<h1>그렇다고 FE, BE도 GCP에 다 올려야하느냐?</h1>
<!-- notionvc: 28394dbd-3be6-4bec-9d39-dfc1c6d2ef2b --># 1. MLOps

| 기준 | AWS | GCP |
| --- | --- | --- |
| MLOps 플랫폼 | SageMaker | Vertex AI |
| 파이프라인 | SageMaker Pipelines | Vertex AI Pipelines |
| 모델 레지스트리 | SageMaker Model Registry | Vertex AI Model Registry |
| 학습·배포·모니터링 | SageMaker 내부 서비스 중심 | Vertex AI 내부 통합 |
| 데이터 분석 연계 | S3·Glue·EMR·Redshift 조합 | BigQuery 연계가 강함 |
| 생성형 AI 연계 | Bedrock + SageMaker 조합 | Vertex AI 안에서 통합 |
| 운영 방식 | 서비스 조합 성격이 강함 | 하나의 AI 플랫폼처럼 묶여 있음 |

## AI 생태계 차이

1. GCP Vertex AI

다음 기능을 하나의 Vertex AI 생태계로 묶음

```markdown
BigQuery / Cloud Storage
↓
Vertex AI Training
↓
Vertex AI Pipelines
↓
Vertex AI Model Registry
↓
Vertex AI Endpoint
↓
Model Monitoring / Evaluation
```

주요 기능:

- **Vertex AI Pipelines**: 데이터 전처리, 학습, 평가, 배포 파이프라인
- **Vertex AI Model Registry**: 모델 버전 관리와 배포 대상 관리
- **Vertex AI Model Monitoring**: 예측 데이터의 drift 및 feature 이상 감지
- **Vertex AI Experiments**: 실험 결과와 파라미터 추적
- **Vertex ML Metadata**: 파이프라인 실행·모델·데이터 계보 관리
- **Vertex AI Feature Store**: 학습·추론에 사용하는 Feature 저장·서빙
- **Vertex AI Evaluation**: 생성형 AI 응답 품질 평가
- **BigQuery ML 연계**: SQL로 학습한 모델을 Model Registry에 등록 가능

그러나, AWS의 SageMaker는  저장·CI/CD·이벤트 처리는 AWS 서비스와 결합하는 경우가 많다.

```markdown
S3 / Glue / Data Wrangler
        ↓
SageMaker Training
        ↓
SageMaker Pipelines
        ↓
SageMaker Model Registry
        ↓
SageMaker Endpoint
        ↓
CloudWatch / Model Monitor / Clarify
```

- **SageMaker Pipelines**: 전처리, 학습, 평가, 등록, 배포 DAG
- **SageMaker Model Registry**: 모델 버전·학습 지표·승인 상태·계보 관리
- **SageMaker Projects**: CI/CD 기반 모델 빌드·학습·배포 자동화
- **SageMaker Experiments**: 실험 파라미터와 결과 추적
- **SageMaker Feature Store**: Feature 생성·저장·공유·서빙
- **SageMaker Clarify**: 편향 분석·설명 가능성
- **SageMaker Model Monitor**: 운영 중인 모델의 drift 및 품질 모니터링 → 감지하는 기능이 있지만 현재 공식 문서상 **신규 고객에게는 더 이상 개방되지 않고 기존 고객만 계속 사용할 수 있다**고 안내되어 있다. ([Model Monitor 변경사항](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html?utm_source=chatgpt.com))
- **SageMaker Endpoints**: 실시간·비동기·배치 추론
- **SageMaker Lineage**: 데이터·학습 작업·모델·엔드포인트 추적

[SageMaker MLOps 공식 문서](https://docs.aws.amazon.com/sagemaker/latest/dg/mlops.html?utm_source=chatgpt.com)

## 가장 큰 차이: 통합도

### GCP

Vertex AI 내부에서 다음 흐름이 자연스럽다.

```
BigQuery
→ Vertex Pipelines
→ Vertex Registry
→ Vertex Endpoint
→ Vertex Monitoring
```

특히 데이터 분석을 BigQuery 중심으로 하고, Gemini·Vertex AI를 함께 사용할 때 통합성이 좋다.

### AWS

다음처럼 서비스 조합이 일반적이다.

```
S3
→ Glue
→ SageMaker Pipelines
→ Model Registry
→ Endpoint
→ CloudWatch
→ CodePipeline
```

기능은 충분하지만, AWS 서비스별 권한·이벤트·IAM·네트워크 연결을 직접 설계해야 하는 부분이 더 많다.

### 핵심

### GCP

Vertex AI 안에서 다음 기능을 연결하기 쉽다.

- Gemini·오픈 모델 호출
- 프롬프트 관리
- 모델 평가
- 응답 품질 평가
- 임베딩
- RAG
- 모델 튜닝
- 모델 모니터링
- Model Garden

[Vertex AI 생성형 AI 평가](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/evaluate-models)

### AWS

AWS는 다음처럼 나뉜다.

- Bedrock: LLM 호출·Agents·Knowledge Bases·Guardrails·평가
- SageMaker: 자체 모델 학습·튜닝·배포·관리
- S3·Glue·Step Functions·CloudWatch: 데이터와 운영 자동화

# 2. Gemini 튜닝 지원

## 1. Gemini를 튜닝할 경우

### GCP Vertex AI

Gemini 모델에 대해 공식적으로 **Supervised Fine-tuning**을 제공한다.

- 학습 데이터 업로드
- 튜닝 작업 실행
- 튜닝 모델 버전 관리
- 평가
- Endpoint 배포
- 이후 API 호출

| 튜닝 방식 | GCP | AWS |
| --- | --- | --- |
| 프롬프트 튜닝 | 가능 | 가능 |
| Gemini Supervised Fine-tuning | 공식 지원 | Bedrock에서는 불가 |
| Claude Fine-tuning | Vertex AI에서 지원 모델 한정 | Bedrock에서 지원 |
| Llama/Gemma 튜닝 | 가능 | Bedrock·SageMaker에서 가능 |
| Reinforcement Fine-tuning | 일부 지원 | Bedrock에서 지원 |
| 직접 GPU 학습 | Compute Engine·GKE·Vertex Training | EC2·EKS·SageMaker Training |
| 모델 평가·배포 | Vertex AI 통합 | SageMaker·Bedrock 조합 |

# 그렇다고 FE, BE도 GCP에 다 올려야하느냐?

### 2. 서버 구성 - 논의중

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
Public Subnet                R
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