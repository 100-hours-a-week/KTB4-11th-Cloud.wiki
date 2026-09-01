# 1. 초기 서비스 규모 정의

<h3>우리의 서비스의 주요 고객</h3>
<p>우리 서비스는 투자 경험이 없고, 이제 막 시작하려고 <strong>AI의 투자 판단과 근거를 통해 투자 의사결정 과정을 학습하려는 초보 투자자</strong>를 주요 사용자로 설정한다.</p>
<h4>핵심 페르소나</h4>
<blockquote>
<p>첫 직장에 취업한 지 오래되지 않았고, 월급을 받기 시작하면서 투자에 관심을 갖게 됐지만 스스로 종목을 판단할 지식과 경험은 부족한 사회초년생</p>
</blockquote>
<h4>사회초년생의 조작적 정의</h4>
<blockquote>
<p>만 15~29세 최종학교 졸업자 중 첫 임금근로 일자리를 계속 다니고 있는 사람</p>
</blockquote>
<h3>우리 서비스가 얼마나 자주 사용될까?</h3>
<ul>
<li>
<p><strong>V1 초기 가입자 목표: 100명</strong></p>
<p>팀원들이 직접 잠재 사용자가 존재하는 채널에 접근하여 초기 사용자를 확보한다.</p>
<ul>
<li>재테크·주식 관련 카카오톡 오픈채팅, 투자·재테크 관련 온라인 커뮤니티, 학교·지인 네트워크, SNS 및 개발·창업 커뮤니티 등등</li>
<li>Unbounce가 41,000개 이상의 랜딩페이지, 약 4.64억 회의 방문을 분석한 결과 전체 산업의 방문→전환율 중앙값은 6.6%였으며, 교육 분야 랜딩페이지의 중앙값은 8.4%
<ul>
<li>즉, “6.6~8.4%의 방문→가입 전환을 가정할 경우, 100명 가입에 약 1,200~1,500명의 방문”이 필요하므로, 팀원들은 1,200~1,500명의 방문을 목표로 마케팅 진행</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>예상 MAU: 52명</strong></p>
<ul>
<li>
<p>TouchClass가 국내 107개 기업의 35개월 운영 데이터를 분석한 결과, 비필수교육의 등록 학습자 대비 MAU 1분위(Q1): <strong>9%,</strong> 중앙값: <strong>23%,</strong> 3분위(Q3): <strong>52%</strong></p>
<p>(직접 비교 가능한 국내 AI 투자 학습 서비스의 공개 활성 사용자 자료가 없어서 유사한 <strong>비필수 학습 서비스</strong> 데이터를 참고)</p>
</li>
<li>
<p>서비스 설계에 앞서 보수적으로 잡기 위해서 일반적인 중앙값보다 높은 활성도를 기대하는 상위 25% 경계값인 MAU 52%를 사용</p>
</li>
</ul>
</li>
</ul>
<h3>우리 서비스가 “언제” 주로 사용될까?</h3>
<ul>
<li>
<p>V1에서는 사용자가 직접 시장을 지속적으로 감시하거나 주식을 매수·매도하는 구조가 아니다.</p>
<p>AI Agent가 <strong>09시 / 11시 / 13시 / 15시</strong>에 투자 판단을 수행하고, 사용자는 이후 생성된 <strong>AI 판단 결과와 투자 근거를 확인하는 구조</strong>이다.</p>
</li>
</ul>
<p>→ 사용자가 주식 정규장 시간에 집중된다고 가정하지 않고, 주요 페르소나인 사회초년생·직장인의 생활 패턴을 기준으로 이용 시간대를 설정한다.</p>
<p>특히 15시 AI Batch 완료 이후 생성된 리포트를 퇴근 시간대에 확인할 것으로 예상</p>
<ul>
<li>
<p>국가데이터처의 「2024년 통근 근로자 이동 특성 분석」에 따르면 통근 근로자의 평균 퇴근 시각은 <strong>18시 18분</strong>이며, 평균 퇴근 소요시간은 <strong>37.4분</strong>이다.</p>
<p>(<a href="https://mods.go.kr/board.es?act=view&amp;bid=246&amp;list_no=434303&amp;mid=a10301010000&amp;utm_source=chatgpt.com">https://mods.go.kr/board.es?act=view&amp;bid=246&amp;list_no=434303&amp;mid=a10301010000&amp;utm_source=chatgpt.com</a>)</p>
</li>
<li>
<p>따라서 퇴근 이동 중 AI 투자 결과를 확인하거나, 저녁 시간에 투자 근거와 리포트를 확인하는 이용 패턴을 가정한다.</p>
</li>
</ul>
<h4>동시접속자 (CCU)</h4>
<p>예상 MAU는 낙관적 시나리오인 <strong>52명</strong>으로 설정한다.</p>
<p>출시 전에는 실제 DAU나 시간대별 접속 분포를 알 수 없으므로, V1에서는 가장 보수적으로 월간 활성 사용자 52명이 15시 AI 리포트 생성 이후 퇴근 시간대에 모두 동시에 접속하는 상황까지 처리 가능하도록 설정하였습니다.</p>
<ul>
<li>초기 가입자: <strong>100명</strong></li>
<li>예상 MAU: <strong>52명</strong></li>
<li>설계 최대 CCU: <strong>52명</strong></li>
</ul>
<h3>예상 REST API Traffic</h3>
<ul>
<li>종목 상세 화면의 지속적인 실시간 시세는 WebSocket으로 제공한다.</li>
<li>홈/발견 화면의 지수·순위 데이터 초기 조회는 REST API로 처리한다.</li>
<li>한 사용자는 서비스에 접속한 뒤 다음과 같은 흐름으로 이동한다고 가정한다.</li>
</ul>
<blockquote>
<p>홈 → AI 결과 확인 → 보유종목/종목상세 확인 → 관심·발견·마이페이지 중 일부 이용</p>
</blockquote>
<h4>화면별 1회 진입 시 API 호출 수</h4>

화면 | 호출 수 | 근거 (화면 스펙) | 최대 동시 접속자 동시 진입 시 (Requests)
-- | -- | -- | --
홈 (H1~H3) | 3회 | 계좌 목록 조회, 홈 데이터(계좌요약+보유종목+최근 AI 매매 3건), 코스피·코스닥 지수 초기값 | 156
관심 (W1) | 1회 | 관심 종목 목록 조회 | 52
발견 (D1) | 1회 | 실시간 순위 초기 데이터 (거래대금/거래량/급상승/급하락/인기 중 기본 탭) | 52
검색 (S1~S5) | 평균 2회 | 최근 검색어 조회 1회 + 검색 실행 평균 1회(300ms 디바운스로 키 입력당 호출 안 함) | 104
마이페이지 | 2회 | 프로필 정보 조회, 계좌 요약/누적 수익률 조회 | 104
종목 상세 진입 | 2회 | 종목 기본정보·관심여부 조회, 초기 차트 데이터 (실시간 시세 이후는 WS) | 104
계좌관리 / 주문내역 / AI 위임 설정 / AI 매매 내역 / 매수·매도 판단 리포트 | 각 1회 | 단순 목록·상세 조회 화면 | 52


<p>따라서 짧은 시간 동안 가장 많은 요청이 발생할 수 있는 초기 시나리오는 <strong>최대 CCU 52명이 동시에 홈 화면에 진입하는 경우</strong>로 설정한다.</p>
<h4>최대 화면 진입 Burst</h4>
<p>가장 많은 초기 REST API를 사용하는 화면은 <strong>홈 화면</strong>이다. 사용자 1명이 홈에 진입하면 3개의 API 요청이 발생하므로 최대 CCU 52명이 동시에 홈 화면에 진입하면 156 Requests (52 Users × 3 Requests)이 발생한다.</p>
<p>→ 52명의 사용자가 홈 진입 시 3개의 API를 1초 이내에 병렬 호출한다고 가정하면, Peak 부하테스트 기준은 약 156 RPS(52 × 3)가 될 것이다. (Peak 예측)</p>
<hr>
<h3><strong>1.4. 예상 WebSocket Connections</strong></h3>
<p>실시간 종목 시세 화면은 WebSocket으로 제공한다.</p>
<p>사용자 접속 트래픽의 최대 설계 기준이 <strong>52 CCU</strong>이므로 가장 보수적으로 모든 활성 사용자가 동시에 종목 상세 화면을 보고 있다고 가정하고, Backend는 최소한 <strong>52개의 사용자 WebSocket Connection을 안정적으로 유지</strong>해야한다.</p>
<hr>
<h3>1.5. 사용자 주문 처리량</h3>
<p><strong>V1 범위 정의</strong></p>
<ul>
<li>사용자 직접 매수·매도는 계좌 잔액과 보유 종목을 변경하는 트랜잭션이므로 일반 조회 요청과 별도로 확인 필요하지만, V1에서는 <strong>매수·매도를 AI가 전부 수행</strong>하며, 사용자가 직접 주문을 넣는 기능은 제공하지 않는다.</li>
</ul>
<hr>
<h3>1.6. AI 자동매매 처리량</h3>
<p>AI 자동매매는 사용자 접속 여부와 관계없이 <strong>09시 / 11시 / 13시 / 15시</strong>에 각 위임 계좌에 대해 투자 판단을 수행한다.</p>
<p><strong>가정</strong></p>
<ul>
<li>V1 초기 가입자 100명 전원이 AI 위임 계좌를 활성화한다.</li>
<li>각 판단 시점마다 계좌별로 하나의 AI 판단 Job이 생성된다.</li>
<li>AI는 계좌별로 매수 / 매도 / 중립 중 하나의 액션을 결정한다.</li>
<li>09시·11시·13시 Batch는 다음 판단 주기 이전에 처리를 완료해야 한다.</li>
<li>15시 Batch는 국내 주식 정규장이 <strong>15시 30분에 종료</strong>되므로 장중 주문까지 수행하려면 15시 30분 이전에 완료되어야 한다.</li>
</ul>
<p><strong>처리량 산정</strong></p>
<p>15시 AI 판단은 정규장 종료 시각인 <strong>15시 30분 이전에 판단 및 주문 처리가 완료되어야 한다.</strong></p>
<blockquote>
<ul>
<li>전체 가용 시간: <strong>30분</strong> (가장 짧은 처리 가능 시간 구간인 15시 Batch를 기준)</li>
<li>AI 판단 Batch 처리 목표: <strong>20분 이내</strong></li>
<li>주문 실행·Timeout·Retry 등을 위한 운영 여유: <strong>10분</strong></li>
</ul>
</blockquote>
<ul>
<li>AI 위임 계좌: <strong>100개</strong></li>
<li>1회 Batch: <strong>100 Jobs</strong></li>
<li>AI 판단 목표시간: <strong>20분 = 1,200초</strong></li>
<li>필요한 평균 처리량: 100 Jobs ÷ 1,200초 ≈ 0.083 Jobs/s</li>
</ul>
<p>→ 초기 AI 처리 시스템은 최소 평균 <strong>0.083 Jobs/s</strong> 이상의 처리량을 확보하는 것을 목표</p>
<!-- notionvc: 1997748f-855e-4720-90c1-3e8b867da9ba -->

# 2. 서버 구성 요소

<h1>어떤 CSP를 선택할 것인가</h1>

구분 | AWS (Amazon) | Azure (Microsoft) | GCP (Google)
-- | -- | -- | --
핵심 강점 | 시장 점유율 1위, 가장 방대하고 성숙한 서비스 생태계 | MS 소프트웨어(Windows, SQL Server) 및 엔터프라이즈 환경과의 강력한 연동 | 데이터 분석(BigQuery), AI/머신러닝, 쿠버네티스 원천 기술 기반의 컨테이너 환경
추천 대상 | 범용적인 서비스 구축, 대규모 트래픽 처리, 스타트업부터 대기업까지 | 기존에 Windows 서버나 MS Office 365, Active Directory를 많이 쓰는 기업 | 데이터 인프라 구축, AI/ML 모델 학습 및 대형 데이터 분석이 중심인 기업
AI 플랫폼 | Bedrock (Anthropic, Meta 등 다중 모델 지원) | Azure OpenAI (GPT-4o, DALL-E 등 OpenAI 독점 제휴) | Vertex AI (Gemini 기반 생태계)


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

<img width="491" height="651" alt="image" src="https://github.com/user-attachments/assets/1606d660-b719-489e-b452-91933e406b7e" />
