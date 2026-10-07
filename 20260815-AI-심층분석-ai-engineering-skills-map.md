# AI 엔지니어의 채점표가 코딩에서 판단으로 바뀐다 — Andrew Ng의 스킬 맵이 던지는 신호

*📅 2026-08-15*

---

## 01. Cover — 표지

기간: 2023년 8월~2026년 8월 관측(핵심 신호는 2025년 1월 이후) · 발표 2026-08-14 · 작성 2026-08-15 · AI 리서치팀

한 줄 thesis: AI 엔지니어의 채점 기준이 코딩에서 판단으로 옮겨갔다.

```metrics
4개 | 스킬 맵이 추린 핵심 역량 수 | 신규 발표 | [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
10,000건+ | 지도의 근거가 된 채용공고 분석 규모 | 신규 발표 | [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
2026-08-14 | The AI Engineering Skills Map 공개일 | 신규 발표 | [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
```

이 리포트는 세 질문에 답한다. 핵심 내용은 무엇인가(§02·§03), 그 안에서 어떤 인사이트가 나오는가(§04), 그래서 어떤 점이 의미가 있는가(§05·§06).

먼저 개념 하나를 풀고 시작한다. 지금까지 소프트웨어는 자판기에 가까웠다. 버튼을 누르면 정해진 음료가 나오고, 다시 눌러도 같은 것이 나온다. AI를 넣은 소프트웨어는 시장 상인에게 "오늘 좋은 걸로 주세요"라고 말하는 쪽에 가깝다. 대체로 괜찮은 물건이 오지만 매번 같지는 않다. Andrew Ng의 스킬 맵은 이 차이 하나에서 출발해, 자판기를 만들던 사람이 시장에서 장을 보려면 무엇이 더 필요한지를 네 갈래로 정리한 문서다.

## 02. Executive Summary — 무엇이 달라졌나

**AI 엔지니어의 채점 기준이 코딩에서 판단으로 옮겨갔다.** 2026년 8월 14일 Andrew Ng과 DeepLearning.AI는 The AI Engineering Skills Map을 공개했다. 채용공고 1만 건 이상 분석, AI 전문가·채용 담당자·리크루터 대상 구조화 인터뷰 수십 건, 설문과 온라인 데이터 종합이 근거다. 여기서 도출한 네 역량은 AI 애플리케이션 구축·배포, 소프트웨어 엔지니어링 기초, 코딩 에이전트 활용, 빌드 형성이다.

핵심은 Ng이 이것을 직함이 아니라 역량으로 규정했다는 점이다. Ng은 "AI Engineer라는 역할이 아니라 AI Engineering 스킬을 말한다"고 못 박고, 그 이유로 후자가 훨씬 넓다는 점을 든다. 지금은 모든 개발자가 클라우드를 다룰 줄 알아야 하지만 직함에 Cloud Engineer가 붙는 사람은 소수인 것과 같은 구조다. 즉 이 지도는 특정 직군의 채용 요건이 아니라, 소프트웨어를 만드는 모든 사람의 채점표를 다시 그린 문서다.

판단은 이렇다. 네 역량 중 뒤의 두 개, 코딩 에이전트 활용과 빌드 형성은 기존 개발자 평가 체계 어디에도 항목이 없던 것이다. 조직의 채용 기준과 교육 예산이 여전히 앞의 두 개에만 걸려 있다면, 지금 뽑는 사람은 2022년의 채점표로 뽑히는 셈이다. 액션은 하나다. 우리 조직의 개발 직무 기준서와 평가 항목에 뒤의 두 역량이 들어 있는지 이번 분기 안에 점검한다.

신뢰도는 높음이다. 확인한 핵심 출처는 41개, 이 가운데 Tier 0 공식·권위 기관 출처는 16개로 39.0%다. 원문은 DeepLearning.AI 공식 레터로 직접 확인했고, 노동시장 수치는 Stanford HAI AI Index·Lightcast·ManpowerGroup·WEF·PwC로, 개발 현장 수치는 DORA·Stack Overflow·METR로 교차검증했다. 시장에서 떠돌던 수치 세 건은 원 출처 추적 결과 두 건을 폐기했다(§08 참조).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| 미국 채용공고 중 AI 스킬 명시 비중 | 2.5% | +55% (2024→2025) | 2025년, [Lightcast·AI Index 2026](https://lightcast.io/resources/research/stanford-ai-index-2026) |
| Agentic AI 스킬 언급 공고 | 0.23% (약 9만 건) | +280% (2024→2025) | 2025년, [Lightcast](https://lightcast.io/resources/research/stanford-ai-index-2026) |
| 가장 구하기 어려운 스킬 1위 — AI 모델·앱 개발 | 20% | 사상 첫 1위 | 2025-10, 39,063개사·41개국, [ManpowerGroup](https://www.manpowergroup.com/en/news-releases/news/global-talent-shortage-reaches-turning-point-as-ai-skills-claim-top-spot) |
| AI 스킬 요구 직무의 임금 프리미엄 | 56% | +31%p (25%→56%) | 2025년, 공고 약 10억 건, [PwC](https://www.pwc.com/gx/en/news-room/press-releases/2025/ai-linked-to-a-fourfold-increase-in-productivity-growth.html) |
| 인력 부족을 호소한 국내 AI 사업 기업 | 81.9% | n/a (단년 조사) | 2023년, 2,354개사, [SPRi](https://spri.kr/posts/view/23877?code=issue_reports&board_type=issue_reports&t=) |

### Top Insights

- **Ng은 직함이 아니라 역량을 채점하기로 했다.** AI Engineer라는 직함을 가진 소수가 아니라 모든 개발자에게 적용되는 네 축을 제시했다. `성숙도: 성장기` · `시급도: 즉시` [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
- **AI 앱의 진짜 난이도는 출력이 예측되지 않는다는 데 있다.** 그래서 evals와 error analysis 루프를 돌리는 능력이 1번 역량의 핵심으로 지목됐다. `성숙도: 성장기` · `시급도: 즉시` [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
- **코딩 에이전트는 프롬프트가 아니라 엔지니어링 언어로 부린다.** 기초가 없으면 에이전트가 무슨 트레이드오프를 하는지조차 모른다. `성숙도: 과열기` · `시급도: 즉시` [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
- **일의 무게중심이 구현에서 스펙 결정으로 이동한다.** 미국 소프트웨어 개발 공고 증가분의 71%가 시니어 직무로 몰렸다. `성숙도: 성장기` · `시급도: 3~6개월` [Indeed Hiring Lab](https://hiringlab.indeed.com/2026/07/08/ai-and-job-postings-from-destruction-to-creation/)
- **한국의 병목은 인원수가 아니라 층위다.** 고급 인력은 모자라고 초·중급은 남는 구조가 전망치에 이미 잡혀 있다. `성숙도: 회복기` · `시급도: 즉시` [ZDNet Korea](https://zdnet.co.kr/view/?no=20230901074558)

## 03. AI Landscape — 전체 변화 지형도

이 섹션은 "스킬 맵이 왜 하필 지금 나왔는가"에 답한다. 네 개 레이어에서 각각 다른 압력이 쌓였고, 스킬 맵은 그 압력들이 만나는 지점에 놓인다.

| 레이어 | 지금 움직이는 것 | 대표 신호 | 출처 |
|--------|------------------|----------|------|
| Technology | 코딩 에이전트가 감독 없이 도는 시간이 길어졌다 | Ng은 에이전트가 한 시간 가까이 개입 없이 작업한 사례를 직접 기록했다 | [deeplearning.ai](https://www.deeplearning.ai/the-batch/three-key-loops-for-building-great-software) |
| Product | AI를 쓰는 개발이 예외가 아니라 기본값이 됐다 | 기술 전문가의 90%가 업무에 AI를 쓴다 | [DORA 2025](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) |
| Business | 채용 시장이 AI 역량에 가격을 매기기 시작했다 | AI 모델·앱 개발이 구인난 스킬 1위로 처음 올라섰다 | [ManpowerGroup](https://www.manpowergroup.com/en/news-releases/news/global-talent-shortage-reaches-turning-point-as-ai-skills-claim-top-spot) |
| Ecosystem | 벤더 인증 체계가 흔들리는 사이 벤더 중립 지도가 나왔다 | Microsoft의 Azure AI Engineer(AI-102) 인증은 폐지 공지 상태다 | [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/) |

레이어를 관통하는 흐름은 하나다. 도구는 빠르게 좋아졌는데 그 도구를 쓰는 사람을 채점할 기준이 따라오지 못했다. WEF는 2030년까지 근로자 핵심 스킬의 39%가 바뀌거나 진부해진다고 보고, 고용주의 63%가 스킬 격차를 사업 전환의 최대 장애물로 꼽았다([WEF Future of Jobs 2025](https://www.weforum.org/press/2025/01/future-of-jobs-report-2025-78-million-new-job-opportunities-by-2030-but-urgent-upskilling-needed-to-prepare-workforces/), 55개 경제권 1,000개사 이상). Gartner는 2027년까지 생성형 AI가 엔지니어링 인력의 80%에게 업스킬링을 요구할 것으로 예측했다(2024년 10월 3일 발표, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2024-10-03-gartner-says-generative-ai-will-require-80-percent-of-engineering-workforce-to-upskill-through-2027)). 무엇을 가르치고 무엇으로 뽑을지를 두고 합의가 없는 채로 압력만 커진 것이다.

**왜 진짜 중요한가**
스킬 맵의 가치는 새 개념을 발명한 데 있지 않다. context engineering도 evals도 이미 다른 사람들이 만든 말이다. 가치는 흩어져 있던 요구를 네 칸으로 묶어 채용과 교육이 같은 표를 보게 만든 데 있다. 표준이 없는 시장에서는 가장 먼저 나온 그럴듯한 표가 사실상 표준 노릇을 한다.

다음 섹션은 그 네 칸이 각각 무엇을 요구하고, 우리 조직에 무엇을 청구하는지를 본다.

## 04. Key Insights — 핵심 인사이트

이 섹션은 "네 역량이 각각 우리 조직에 무엇을 청구하는가"에 답한다. 인사이트 다섯 개를 "무엇이 바뀌나 → 그래서 뭐가 달라지나"의 2블록 카드로 나눈다.

### Insight 01. Ng은 직함이 아니라 역량을 채점하기로 했다

`성숙도: 성장기` · `시급도: 즉시` · `신뢰도: 높음 (1차 출처 4개)`

#### 무엇이 바뀌나 (WHAT'S CHANGING)

지난 3년간 채용 시장은 직함으로 이 문제를 풀려 했다. AI Engineer, GenAI Engineer, LLM Engineer, RAG Engineer가 각각 다른 자리처럼 올라왔다. Ng은 그 방향을 접었다. 그는 AI Engineer라는 역할이 아니라 AI Engineering 스킬을 말한다고 선언하고, 풀스택·데이터·DevOps·머신러닝 엔지니어를 포함한 모든 개발자가 이 역량을 필요로 한다고 적었다. 자리 이름을 늘리는 대신 채점 항목을 바꾼 것이다.

- 지도의 근거는 채용공고 1만 건 이상 분석, 전문가·채용 담당자·리크루터 대상 구조화 인터뷰 수십 건, 설문과 온라인 데이터 종합이다. [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
- Ng은 방법론을 "직무와 전문가 인터뷰의 대규모 데이터셋에 클러스터링을 돌린 것에 가깝다"고 설명한다. 지금뿐 아니라 가까운 미래의 중요도까지 반영했다고 밝혔다. [deeplearning.ai](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
- 직함 난립은 실제로 관찰된다. 미국의 AI 관련 직함 종류는 2022년 264개에서 2026년 1분기 822개로 늘었고, 이 가운데 63%는 비테크 직군에서 나왔다. [Indeed Hiring Lab](https://www.hiringlab.org/2026/07/08/ai-is-no-longer-just-a-tech-occupation-story/)
- 반론도 명확하다. 채용공고는 시장을 뒤따라가는 기록이고, 그 기록 자체가 직함 인플레이션으로 오염돼 있다는 지적이 나온다. [ivanturkovic.com](https://www.ivanturkovic.com/2026/04/24/ai-job-titles-2026-naming-chaos/)

| 구분 | 직함으로 접근할 때 | 역량으로 접근할 때 |
|------|------------------|------------------|
| 채용 | 새 직함을 신설하고 그 자리만 따로 뽑는다 | 기존 개발 직무 기준서에 항목을 더한다 |
| 교육 | 소수 전담 인력에게 예산이 몰린다 | 개발 조직 전체가 대상이 된다 |
| 평가 | 직함 보유 여부가 곧 역량 증명이 된다 | 네 축의 수준을 개별로 채점한다 |
| 리스크 | 같은 일에 다른 이름과 다른 보상이 붙는다 | 축 정의가 모호하면 채점이 흔들린다 |

#### 그래서 뭐가 달라지나 (SO WHAT)

직함이 아니라 역량이라는 선언은 예산의 주소를 바꾼다. AI 전담팀 한 곳에 붙던 교육비가 개발 조직 전체로 흩어져야 한다는 뜻이기 때문이다. 동시에 채용 기준서의 문구도 바뀐다. "LLM 경험 3년"처럼 이력으로 확인하는 항목 대신, 네 축 각각을 무엇으로 확인할지 정해야 한다. 이 작업을 미루면 지도가 있어도 채점표는 그대로 남는다.

- 기존 → 변화 → 미래: AI 전담 직함을 신설해 소수를 뽑던 방식 → 개발 직무 공통 역량으로 네 축을 편입 → 직함이 아니라 역량 수준으로 보상이 갈리는 구조
- 함의 [기술]: 네 축의 정의가 조직 안에서 합의되지 않으면 채점이 사람마다 달라진다.
- 함의 [제품]: 제품팀이 개발 조직에 요구할 수 있는 것의 범위가 넓어진다.
- 함의 [비즈니스]: 교육 예산의 배분 단위가 전담팀에서 개발 조직 전체로 바뀐다.
- 함의 [사용자]: 개발자 개인은 직함을 갈아타는 대신 네 축의 약한 칸을 채우는 쪽이 유리해진다.
- 전망 단기: Ng이 예고한 후속 레터로 각 역량의 하위 항목이 구체화된다.
- 전망 중기: 채용 기준서에 코딩 에이전트 활용 항목을 넣는 기업이 늘어난다.
- 행동 Now: 우리 개발 직무 기준서를 네 축과 대조해 빠진 항목을 표시한다.
- 행동 Next: 각 축을 무엇으로 확인할지(과제·포트폴리오·인터뷰 질문) 채점 방법을 정한다.
- 행동 Later: 직함 기반 보상 체계를 역량 수준 기반으로 재설계할지 판단한다.

### Insight 02. AI 앱의 진짜 난이도는 출력이 예측되지 않는다는 데 있다

`성숙도: 성장기` · `시급도: 즉시` · `신뢰도: 높음 (1차 출처 2개)`

#### 무엇이 바뀌나 (WHAT'S CHANGING)

첫 번째 역량의 정의는 짧고 분명하다. Ng은 AI 앱과 비AI 앱의 결정적 차이가 출력의 예측 불가능성이라고 적는다. LLM에 프롬프트를 넣어도 무엇이 돌아올지 모르고, 딥러닝을 학습시켜도 새 데이터에서 어떤 예측을 낼지 모른다. 전통 소프트웨어는 그보다 훨씬 예측 가능하게 움직인다. 그래서 이 역량을 갖춘 사람은 통계 기법으로 AI 시스템을 재고 손봐서 더 예측 가능하게 만들며, 그 핵심 수단이 규율 있는 evals와 error analysis 루프다.

여기서 evals는 AI가 낸 답이 쓸 만한지 정해진 방식으로 반복 채점하는 절차를 뜻한다. error analysis는 틀린 사례를 모아 어디서 왜 틀렸는지 분류하는 작업이다. 자판기는 검식이 필요 없지만, 매번 재료가 다른 주방은 음식을 내보내기 전에 맛을 본다. evals는 그 검식을 사람 기분이 아니라 정해진 기준으로 하는 일이다.

- 개발자들이 AI를 쓰며 가장 힘들다고 꼽은 것은 "거의 맞지만 정확히는 틀린 답"이다. 응답자의 66%가 이를 1위 좌절 요인으로 지목했다. [Stack Overflow 2025](https://survey.stackoverflow.co/2025/ai)
- AI 도구의 정확도를 신뢰한다는 응답은 33%, 신뢰하지 않는다는 응답은 46%다. 강하게 신뢰한다는 답은 3%에 그쳤다. [Stack Overflow 2025](https://survey.stackoverflow.co/2025/ai)
- 이 역량은 Ng이 만든 개념이 아니다. Ng 스스로 LLM·context engineering·RAG를 이미 있던 구성 요소로 열거하며, 예컨대 Anthropic은 2025년 9월 context engineering을 공식 엔지니어링 문서로 정리했다. 스킬 맵은 흩어진 실무 계보를 흡수한 쪽에 가깝다. [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

```barchart
AI 도구 정확도를 신뢰하지 않는다 | 46 | Stack Overflow 2025
AI 도구 정확도를 신뢰한다 | 33 | 이 중 강한 신뢰는 3%
거의 맞지만 틀린 답을 최대 좌절로 꼽음 | 66 | 1위 좌절 요인
```

#### 그래서 뭐가 달라지나 (SO WHAT)

예측 불가능성은 기술 문제이자 조직 문제다. 자판기를 전제로 만든 QA 절차는 "정답과 일치하는가"를 묻는다. 시장에서 장을 보는 시스템은 "이 정도면 쓸 만한가"를 물어야 하고, 그 기준은 누군가 명시적으로 정해야 한다. 정하지 않으면 판단이 배포 직전 회의실의 인상으로 결정된다. Stack Overflow 응답에서 가장 큰 고통이 "거의 맞는 답"이었다는 사실이 이 지점을 정확히 가리킨다. 완전히 틀린 답은 걸러지지만, 그럴듯하게 틀린 답은 채점 기준이 없으면 통과한다.

- 기존 → 변화 → 미래: 정답 일치로 판정하던 테스트 → 기준을 명시한 evals로 합격선을 정의 → evals 자산이 제품 경쟁력의 일부가 되는 단계
- 함의 [기술]: 테스트 코드와 별개로 평가 데이터셋과 채점 기준을 관리해야 한다.
- 함의 [제품]: 품질 기준을 제품팀이 문장으로 써야 엔지니어가 채점표로 옮길 수 있다.
- 함의 [비즈니스]: 출시 판정의 근거가 인상에서 수치로 바뀌면 릴리스 논쟁이 줄어든다.
- 함의 [사용자]: 그럴듯하게 틀린 답이 걸러지는 만큼 신뢰가 회복된다.
- 전망 단기: 사내 AI 기능마다 최소 평가셋을 갖추라는 요구가 개발팀에 들어온다.
- 전망 중기: evals 운영 경험이 채용 인터뷰의 확인 항목으로 자리 잡는다.
- 행동 Now: 운영 중인 AI 기능 하나를 골라 합격 기준을 문장으로 적는다.
- 행동 Next: 그 기준을 반복 실행 가능한 평가셋으로 만들고 실패 사례를 분류한다.
- 행동 Later: 평가셋과 error analysis 결과를 릴리스 승인 절차에 정식으로 건다.

### Insight 03. 코딩 에이전트는 프롬프트가 아니라 엔지니어링 언어로 부린다

`성숙도: 과열기` · `시급도: 즉시` · `신뢰도: 높음 (1차 출처 3개)`

#### 무엇이 바뀌나 (WHAT'S CHANGING)

두 번째와 세 번째 역량은 사실상 한 쌍이다. Ng은 기초의 쓸모를 이렇게 규정한다. 기초가 있어야 어떤 트레이드오프가 존재하는지 비로소 알아보고, 소프트웨어 엔지니어링의 정밀한 언어로 코딩 에이전트를 부릴 수 있다. 반례로는 트레이드오프를 모른 채 바이브 코딩하는 초보 개발자를 든다. 무슨 컨텍스트를 줘야 할지 모르기 때문에 대개 나쁜 선택이 나온다는 것이다.

인테리어 공사에서도 같은 일이 벌어진다. "예쁘게 해주세요"는 시공자에게 판단을 통째로 넘기는 말이다. "거실 조명은 3000K로, 콘센트는 이 벽면에 4구"는 판단의 기준을 넘기는 말이다. 코딩 에이전트에게 넘기는 말도 같다. 무엇이 비용이고 무엇이 확장성인지 아는 사람만 그 언어를 쓸 수 있다.

- AI 사용은 이미 기본값이다. 기술 전문가의 90%가 업무에 AI를 쓰고, 응답자의 80% 이상이 AI가 생산성을 높였다고 답했다(자기보고). [DORA 2025](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- 같은 조사에서 AI 생성 코드를 거의 또는 전혀 신뢰하지 않는다는 응답이 30%였다. 쓰면서 믿지는 않는 상태다. [DORA 2025](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
- 체감과 실측은 갈린다. METR 무작위 대조 실험에서 숙련 개발자 16명이 자기 저장소의 실제 이슈 246건을 처리할 때, AI를 허용한 조건이 19% 더 오래 걸렸다. 같은 개발자들은 자신이 20% 빨라졌다고 인식했다. [METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- 생태계 규모는 계속 커진다. LLM SDK를 가져다 쓰는 GitHub 공개 저장소는 113만 개를 넘었고 전년 대비 178% 늘었다(2025년 8월 기준, GitHub 자체 집계). [GitHub Octoverse](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)

| 구분 | 체감 (자기보고) | 실측 (무작위 대조) |
|------|----------------|-------------------|
| 대상 | 기술 전문가 약 5,000명 | 숙련 오픈소스 개발자 16명·과제 246건 |
| 결과 | 80% 이상이 생산성 향상을 보고 | AI 허용 조건이 19% 더 오래 걸림 |
| 조건 | 2025년 DORA 서베이 | 2025년 초 모델·대형 자기 저장소 |
| 해석 | 도구 사용이 표준이 됐다 | 익숙한 코드베이스에서는 감독 비용이 크다 |

METR는 이 결과를 일반화하지 말라고 직접 못 박았다. 표본이 일반적 개발 업무를 대표하지 않을 수 있고, 미래 모델에도 같은 결과가 나온다는 뜻이 아니다. 이 리포트도 "AI가 개발자를 느리게 한다"가 아니라 "체감이 곧 실측은 아니다"라는 좁은 결론으로만 인용한다.

#### 그래서 뭐가 달라지나 (SO WHAT)

에이전트를 쓰는 조직에서 병목은 생성이 아니라 검증으로 옮겨간다. 코드가 빨리 나오는 만큼 그 코드가 무슨 트레이드오프를 택했는지 읽어내는 일이 늘어난다. 기초가 얕은 팀일수록 이 검증에서 시간을 잃고, 그래서 도구를 도입할수록 격차가 벌어진다. Ng의 논지도 여기에 걸린다. 기초는 옛날 지식이 아니라 에이전트에게 무엇을 어떻게 시킬지 정하는 언어다. 다만 반대 방향의 목소리도 있다. 같은 행사(AI Dev 26)에서 발표한 AWS의 Marc Brooker는 에이전틱 AI의 확산을 가르는 변수가 능력이 아니라 결함률이라고 주장하며, 형식 기법과 명세 주도 개발 도구를 결함을 줄이는 장치로 앞세웠다([Marc Brooker](https://brooker.co.za/blog/2026/04/30/be-right.html)). 감독을 줄이라는 Ng의 개인 실천과는 결이 다르다.

- 기존 → 변화 → 미래: 사람이 코드를 쓰고 사람이 리뷰하던 구조 → 에이전트가 쓰고 사람이 기준을 걸어 검증 → 검증 자체를 에이전트에 위임하되 기준은 사람이 소유
- 함의 [기술]: 에이전트에 줄 컨텍스트와 검증 장치를 설계하는 일이 새 작업 항목이 된다.
- 함의 [제품]: 개발 속도 지표를 산출량이 아니라 통과한 검증 기준으로 재정의해야 한다.
- 함의 [비즈니스]: 도구 구독료보다 검증 체계 부재로 새는 시간이 더 큰 비용이 된다.
- 함의 [사용자]: 그럴듯한 코드가 늘어난 만큼 장애의 원인 추적이 어려워진다.
- 전망 단기: 팀별 에이전트 사용 규칙과 금지 영역을 문서로 정하는 조직이 늘어난다.
- 전망 중기: 다중 에이전트 오케스트레이션 경험이 시니어 채용의 확인 항목이 된다.
- 행동 Now: 에이전트가 건드리면 안 되는 영역(운영 DB·비밀값·배포)을 목록으로 못 박는다.
- 행동 Next: 에이전트에 줄 컨텍스트 표준과 검증 절차를 팀 문서로 만든다.
- 행동 Later: 체감이 아니라 실측으로 도구 효과를 측정할 사내 실험을 설계한다.

### Insight 04. 일의 무게중심이 구현에서 스펙 결정으로 이동한다

`성숙도: 성장기` · `시급도: 3~6개월` · `신뢰도: 높음 (1차 출처 3개)`

#### 무엇이 바뀌나 (WHAT'S CHANGING)

네 번째 역량인 빌드 형성이 지도에서 가장 낯선 칸이다. Ng의 논리는 단순하다. 명확한 스펙만 주면 에이전트가 빠르게 잘 해내므로, 엔지니어의 일은 스펙에 무엇이 들어가야 하는지 정하는 쪽으로 옮겨간다. 그래서 그는 엔지니어가 픽셀 단위로 완성된 디자인을 받아 구현만 하는 역할을 더는 기대하지 말아야 한다고 적는다. 효과적인 AI 엔지니어링은 제품 감각을 요구하고, 비즈니스 맥락과 고객 목표를 이해할 것을 요구한다. 언제 빠르게 MVP를 만들어 사용자에게 들고 갈지, 언제 속도를 늦추고 더 신중히 만들지를 아는 판단이 예시로 붙는다.

> **Andrew Ng** · 2026-08-14 · [The Batch](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map)
>
> "Given a clear spec, coding agents are rapidly improving at delivering to it. Thus, our work as engineers is shifting toward deciding what should be in the spec."
>
> *명확한 스펙만 주어지면 코딩 에이전트는 그것을 구현하는 데서 빠르게 좋아지고 있다. 그래서 엔지니어의 일은 스펙에 무엇이 들어가야 하는지를 정하는 쪽으로 옮겨간다.*
>
> 컨텍스트: 네 번째 역량 빌드 형성의 정의 문장이다. 구현 능력의 희소성이 떨어질 때 무엇이 남는지를 한 문장으로 규정한다.

- 채용 데이터가 같은 방향을 가리킨다. 2025년 5월부터 2026년 5월까지 미국 소프트웨어 개발 공고 증가분의 71%가 시니어 직무였고, 37%는 직무명에 AI를 명시했다. [Indeed Hiring Lab](https://hiringlab.indeed.com/2026/07/08/ai-and-job-postings-from-destruction-to-creation/)
- 반대편에서는 사다리가 무너진다. Stanford HAI는 22~25세 소프트웨어 개발자 고용이 2024년 대비 약 20% 줄었다고 집계했다. [Stanford HAI AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)
- 현장의 정서는 기회보다 상실에 가깝다. 대형 테크 기업의 한 주니어 엔지니어는 자신을 "Claude Code의 대리인"이라 표현하며, 수년간 쌓은 기술이 일반에 상품화된 허탈함을 말했다. [SF Standard](https://sfstandard.com/2026/02/19/ai-writes-code-now-s-left-software-engineers/)
- 국내에서도 같은 진단이 나온다. 토스 테크 블로그에 글을 쓴 개발자는 AI로 빨리 했으니 더 많은 일을 맡을 수 있다는 접근이 잘못됐다고 지적했다. [toss.tech](https://toss.tech/article/will-ai-replace-developers)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260815/20260815_marketing_architecture_01.webp" alt="2025년 2월 Claude Code 출시 시점을 100으로 지수화한 미국 소프트웨어 개발 채용공고 추이. 이후 소프트웨어 개발 공고는 약 15% 올랐고 전체 공고는 7% 내려갔다." />
<figcaption><em>Claude Code 출시 이후 소프트웨어 개발 공고만 반등했다, 출처: Indeed Hiring Lab</em></figcaption>
</figure>

#### 그래서 뭐가 달라지나 (SO WHAT)

이 칸은 개인 역량 문제로만 읽으면 잘못 읽는 것이다. 스펙을 정하는 일은 원래 조직이 권한으로 배분해온 일이다. 엔지니어에게 제품 감각을 요구하면서 스펙 결정 권한은 그대로 두면, 요구만 늘고 실행은 막힌다. 사다리 문제도 같다. 시니어에게 공고가 몰리고 주니어 채용이 줄면 다음 세대 시니어를 어디서 만들지를 답해야 한다. 지도는 개인이 무엇을 배울지는 알려주지만, 조직이 무엇을 열어줄지는 알려주지 않는다.

- 기존 → 변화 → 미래: 완성된 요구사항을 받아 구현하던 역할 → 요구사항의 내용에 관여하는 역할 → 문제 발굴과 실행 책임을 함께 지는 역할
- 함의 [기술]: 스펙 문서의 품질이 산출물 품질을 직접 결정하는 변수가 된다.
- 함의 [제품]: 기획과 개발의 경계가 흐려지므로 의사결정 절차를 다시 그려야 한다.
- 함의 [비즈니스]: 주니어 채용을 줄인 만큼 내부 육성 비용을 계상해야 한다.
- 함의 [사용자]: 고객 목표를 아는 사람이 만들면 헛된 기능이 줄어든다.
- 전망 단기: 스펙 작성 품질을 개발 직무 평가에 반영하는 조직이 나온다.
- 전망 중기: 주니어 채용 축소가 이어지면 시니어 공급 부족이 3~5년 뒤 드러난다.
- 행동 Now: 최근 프로젝트 하나를 골라 스펙의 빈칸이 어디서 재작업을 유발했는지 되짚는다.
- 행동 Next: 엔지니어가 스펙 결정에 참여하는 지점을 절차상 명시한다.
- 행동 Later: 주니어 육성 경로를 에이전트 시대 기준으로 다시 설계한다.

### Insight 05. 한국의 병목은 인원수가 아니라 층위다

`성숙도: 회복기` · `시급도: 즉시` · `신뢰도: 중간 (1차 출처 2개, 기준 연도 상이)`

#### 무엇이 바뀌나 (WHAT'S CHANGING)

국내 수치를 보면 문제의 모양이 다르게 보인다. 고용노동부와 한국직업능력연구원의 전망에서 2023~2027년 국내 AI 분야는 수요 66,100명에 공급 53,300명으로 12,800명이 모자란다. 그런데 이 부족은 고르게 퍼져 있지 않다. 석·박사급 고급 인력은 16,600명 모자라고, 초·중급은 오히려 3,800명 남는다. 사람이 없는 게 아니라 필요한 층의 사람이 없는 구조다.

```barchart
고급(석·박사) 부족 | 16600 | 명 (2023~2027 전망)
초·중급 과잉 | 3800 | 명 (같은 기간, 부호 반대)
AI 분야 순부족 | 12800 | 명 (수요 66,100 / 공급 53,300)
```

- 기업 체감도 같은 방향이다. AI 사업을 하는 국내 기업 2,354곳 중 81.9%가 인력이 부족하다고 답했다(원 데이터는 과기정통부·SPRi 「인공지능산업 실태조사」 2023년 기준). [SPRi](https://spri.kr/posts/view/23877?code=issue_reports&board_type=issue_reports&t=)
- 인재 유치 경쟁력은 정체 상태다. 한국의 AI 인재 유치 매력도 순위는 2020년 36위에서 2024년 35위로 사실상 제자리다. [SPRi](https://spri.kr/posts/view/23877?code=issue_reports&board_type=issue_reports&t=)
- 순유출도 이어진다. Stanford HAI 지표 기준 한국은 인구 10만 명당 0.3명의 AI 인재 순유출을 기록했다(2023년). [SPRi](https://spri.kr/posts/view/23877?code=issue_reports&board_type=issue_reports&t=)
- 국내 기업의 진단도 스킬 맵과 겹치되 강조점이 다르다. 삼성SDS 인사이트 리포트는 정교한 의도 정의, 비판적 검증, 거시적 판단력을 세 축으로 제시하며 검증을 독립 역량으로 세웠다. [삼성SDS](https://www.samsungsds.com/kr/insights/future-of-software-development-agentic-ai.html)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260815/20260815_marketing_person_01.webp" alt="고용노동부가 2023~2027년 AI 분야 인력 12,800명 부족 전망을 발표한 보도 관련 이미지." />
<figcaption><em>고용노동부는 2023~2027년 AI 분야에서 특히 고급 인력이 모자란다고 밝혔다, 출처: ZDNet Korea</em></figcaption>
</figure>

#### 그래서 뭐가 달라지나 (SO WHAT)

층위 미스매치는 채용으로 풀리지 않는다. 고급 인력이 모자란 시장에서 고급 인력을 뽑겠다는 계획은 같은 사람을 놓고 값을 올리는 일에 가깝다. 스킬 맵이 국내에서 실질적으로 쓰이는 지점이 여기다. 지도는 고급 인력을 데려오는 방법이 아니라, 이미 있는 초·중급 인력이 어느 칸을 채우면 위로 올라가는지를 보여준다. 특히 세 번째와 네 번째 칸은 학위가 아니라 실무 경험으로 쌓이는 종류다. 다만 국내 수치의 기준 연도가 2023년이라 최근 급변을 반영하지 못한다는 점은 감안해야 한다.

- 기존 → 변화 → 미래: 부족한 고급 인력을 외부에서 확보하던 접근 → 내부 초·중급 인력의 역량 축을 올리는 접근 → 층위 이동 경로가 제도화된 조직
- 함의 [기술]: 코딩 에이전트 활용과 evals는 학위보다 실무 반복으로 축적된다.
- 함의 [제품]: 국내 제품팀은 검증 역량을 별도 축으로 세우는 편이 현실에 맞는다.
- 함의 [비즈니스]: 고급 인력 확보 예산의 일부는 내부 전환 프로그램으로 가야 한다.
- 함의 [사용자]: 층위 이동 경로가 보이면 이직이 아니라 성장으로 문제를 푼다.
- 전망 단기: 사내 AI 역량 진단을 네 축 기준으로 돌리는 기업이 나온다.
- 전망 중기: 고급 인력 부족이 이어지면 내부 육성 경로를 갖춘 조직이 유리해진다.
- 행동 Now: 개발 인력을 네 축 기준으로 진단해 조직의 약한 칸을 찾는다.
- 행동 Next: 약한 칸을 채우는 실무 과제를 정규 업무 안에 배치한다.
- 행동 Later: 층위 이동 실적을 인사 지표로 반영할지 결정한다.

**왜 진짜 중요한가**
다섯 카드가 요구하는 행동은 대부분 도구 구매가 아니다. 기준을 문장으로 적고, 권한의 위치를 옮기고, 사람의 층위를 올리는 일이다. 도구는 사면 그날 들어오지만 이 셋은 분기 단위로만 움직인다. 그래서 스킬 맵을 읽고 가장 먼저 손대야 할 것은 개발팀의 도구 목록이 아니라 직무 기준서와 의사결정 절차다.

## 05. Cross-Trend Analysis — 교차 분석

다섯 인사이트는 한 방향으로 이어진다. Insight 01이 채점표를 바꾸겠다는 선언이라면, Insight 02와 03은 그 채점표의 앞 세 칸이 왜 필요한지를 데이터로 받친다. Insight 04는 네 번째 칸이 개인 역량이 아니라 조직 권한의 문제임을 드러내고, Insight 05는 그 모든 것이 한국에서는 층위 문제로 번역된다는 점을 보여준다. 선언 → 근거 → 조직 조건 → 지역 조건의 사슬이다.

사슬을 관통하는 메타 테제는 하나다. **구현 능력의 희소성이 떨어질수록 무엇을 만들지 정하는 힘에 값이 붙는다.** 네 역량 중 앞의 셋은 그 판단을 실행 가능하게 만드는 장비이고, 마지막 하나가 실제로 값이 매겨지는 자리다.

이 지도의 사각지대도 함께 봐야 한다. 세 가지다. 첫째, 검증이 독립 축이 아니다. Ng의 지도에서 비판적 검증은 evals 안에 흡수돼 있지만, 삼성SDS 인사이트 리포트는 이를 별도 축으로 세웠다. 둘째, 보안과 에이전트 권한 관리가 항목에 없다. 에이전트가 운영 환경에 손대는 시대에 이는 작은 공백이 아니다. 셋째, 이해관계가 있다. 역량 지도를 그린 주체가 그 역량을 가르치는 상품을 판다. 실제로 DeepLearning.AI 카탈로그를 훑어보면 앞의 세 역량에는 대응 과정이 여럿 있지만, 네 번째 빌드 형성에 직접 대응하는 분류는 보이지 않는다.

**왜 진짜 중요한가**
그럼에도 이 지도가 의미 있는 이유는 정확해서가 아니라 먼저 나왔기 때문이다. 채용과 교육 양쪽이 참조할 공통 표가 없는 상태에서, 근거를 밝히고 나온 첫 표는 사실상 기준선 노릇을 한다. 우리가 할 일은 이 표를 그대로 베끼는 게 아니라, 우리 조직의 빈칸을 이 표 위에 겹쳐 보고 어디를 고쳐 쓸지 정하는 것이다.

## 06. Strategic Implications — 전략 함의

역량 지도가 각 역할에 남기는 청구서는 서로 다르다.

- **경영**: 개발 교육 예산의 배분 단위를 AI 전담팀에서 개발 조직 전체로 옮길지 이번 분기에 결정한다. 판단 기준은 우리 제품에 AI 기능이 몇 개 붙어 있느냐가 아니라, 그 기능의 품질을 누가 어떤 기준으로 판정하느냐다. 주니어 채용을 줄인 조직이라면 내부 육성 비용을 별도 항목으로 계상한다.
- **제품**: 품질 기준을 문장으로 쓰는 일을 제품팀 산출물에 포함한다. "정확해야 한다"가 아니라 "이런 입력에서 이 정도면 통과"까지 적어야 엔지니어가 채점표로 옮길 수 있다. 스펙 결정에 엔지니어가 참여하는 지점을 절차상 명시해 요구만 늘고 권한은 없는 상태를 피한다.
- **마케팅**: AI 역량을 조직 홍보와 채용 브랜딩에 쓸 때 직함 나열 대신 네 축의 실제 수준으로 말한다. 채용 시장에서 직함 종류는 이미 포화 상태라 변별력이 없다. 개발자 대상 콘텐츠는 도구 소개보다 검증 방법과 실패 사례에 수요가 몰린다는 점을 반영한다.

## 07. Watch List — 추적 신호

다음 리포트까지 이 다섯 신호를 본다.

| 신호 | 확인 지표 | 임계값 | 확인 시점 |
|------|----------|--------|----------|
| 상세 스킬 맵 공개 | Ng이 예고한 후속 레터와 세부 맵 | 하위 항목 포함 버전 공개 | 2026년 하반기 |
| 채용 기준서의 실제 변화 | 공고에 코딩 에이전트 활용을 명시한 비율 | 소프트웨어 개발 공고의 5% 이상 | 2027년 상반기 |
| 주니어 사다리 | 22~25세 개발자 고용 지표의 방향 전환 | 감소 폭 축소 또는 반등 | AI Index 2027 |
| 검증 역량의 독립 | 스킬 맵 개정에서 검증·보안이 별도 축이 되는지 | 별도 항목 신설 | 개정판 공개 시 |
| 국내 층위 미스매치 | 신기술 인력수급 전망의 갱신치 | 고급 부족 폭 축소 | 차기 전망 발표 |

예측의 기각 조건도 함께 적는다. 2027년 상반기까지 소프트웨어 개발 공고에 코딩 에이전트 활용 요건이 유의미하게 늘지 않으면, "채점표가 바뀌었다"는 이 리포트의 판단은 시기상조였던 것으로 본다. 이 리포트는 이 주제의 첫 발행이므로 지난 예측 회고는 생략한다.

## 08. Sources & Methodology — 출처·방법론

이 리포트는 DeepLearning.AI 공식 레터 원문(1차 출처)을 기준점으로 삼고, 노동시장 수치는 Stanford HAI AI Index 2026·Lightcast·ManpowerGroup·WEF·PwC·Indeed Hiring Lab으로, 개발 현장 수치는 DORA 2025·Stack Overflow 2025·METR·GitHub Octoverse로 교차검증했다. 국내 맥락은 고용노동부·한국직업능력연구원 전망과 SPRi 이슈리포트를 사용했다. 관측 기간은 2023년 8월부터 2026년 8월까지이며, 핵심 신호는 2025년 1월 이후 자료를 썼고 모든 수치에 기준 시점을 붙였다.

수집 소스는 총 41건이며 5버킷 분포는 official 10 · quant 13 · independent 13 · community 2 · youtube 3이다. Tier 분포는 Tier 0(1차·권위 기관) 16건 39.0%, Tier 1 14건, Tier 2 9건, Tier 3 2건 4.9%다. Tier 1~2에 속한 23건은 개인 분석가와 기업 인사이트 블로그가 다수이며, 수치 근거가 아니라 해석·증언으로만 인용했다. 저신뢰 집계 매체 2건은 본문에서 제외했다. community와 youtube 소스도 정성 증언으로만 썼다. 본문 링크 70개를 대상으로 소스 신뢰도 감사를 돌린 결과 차단 도메인(block)은 0건, 허용 도메인 비율은 87%다. 미분류로 남은 6개 도메인(개인 분석가 블로그, 발표자 개인 사이트, 지역 매체, YouTube)은 전부 정성 증언·논점 인용에만 썼고 수치 근거로 쓰지 않았다. 팩트체크 단계에서 원 출처 2건(Indeed Hiring Lab 직함 분석, Marc Brooker의 AI Dev 26 발표 원문)을 추가로 확인해 본문 인용을 바로잡았다.

수치 검증에서 폐기한 항목을 밝힌다. 첫째, "LinkedIn 기준 AI 직무 공고 전년 대비 74% 증가"는 폐기했다. 원 수치는 LinkedIn 2020 Emerging Jobs Report의 "AI 전문가 수요가 지난 4년간 연 74% 성장"이며, 리포트·지표·기간이 모두 다르게 인용돼 있었다. 둘째, "AI 엔지니어 수요-공급 갭 3.2:1"도 폐기했다. 게재처가 전부 채용 에이전시 블로그였고 방법론과 원 데이터가 확인되지 않았다. 셋째, Robert Half의 "2025년 AI·ML·데이터사이언스 공고 49,200건, 전년 대비 163% 증가"는 원문에서 확인했으나 미국 한정 자체 집계라 본문 근거로는 쓰지 않았다. McKinsey State of AI 수치는 원문 접근 실패로 인용하지 않았다.

### 소스 목록

1. [The AI Engineering Skills Map — The Batch](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map) — 2026-08-14 (Tier 0)
2. [Three Key Loops for Building Great Software — The Batch](https://www.deeplearning.ai/the-batch/three-key-loops-for-building-great-software) — 2026-06 (Tier 0)
3. [AI Rewards Generalists Who Can Build New Skills — The Batch](https://www.deeplearning.ai/the-batch/ai-rewards-generalists-who-can-build-new-skills) — 2026-07 (Tier 0)
4. [Forward Deployed Engineers and the Future of AI Engineering — The Batch](https://www.deeplearning.ai/the-batch/forward-deployed-engineers-and-the-future-of-ai-engineering) — 2026-05 (Tier 0)
5. [DeepLearning.AI Courses 카탈로그](https://www.deeplearning.ai/courses) — 2026-08 확인 (Tier 0)
6. [Effective context engineering for AI agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — 2025-09 (Tier 0)
7. [Azure AI Engineer Associate (AI-102) 인증 폐지 공지 — Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/) — 2026-08 확인 (Tier 0)
8. [Economy — The 2026 AI Index Report, Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — 2026 (Tier 0)
9. [Stanford AI Index 2026 노동시장 데이터 — Lightcast](https://lightcast.io/resources/research/stanford-ai-index-2026) — 2026 (Tier 0)
10. [2026 Talent Shortage — ManpowerGroup](https://www.manpowergroup.com/en/news-releases/news/global-talent-shortage-reaches-turning-point-as-ai-skills-claim-top-spot) — 2026 (Tier 1)
11. [2025 DORA Report: State of AI-assisted Software Development — Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) — 2025 (Tier 0)
12. [AI — 2025 Stack Overflow Developer Survey](https://survey.stackoverflow.co/2025/ai) — 2025 (Tier 0)
13. [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity — METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) — 2025-07-10 (Tier 1)
14. [Octoverse 2025 — GitHub](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/) — 2025-10 (Tier 1)
15. [AI and Job Postings: From Destruction to Creation? — Indeed Hiring Lab](https://hiringlab.indeed.com/2026/07/08/ai-and-job-postings-from-destruction-to-creation/) — 2026-07-08 (Tier 1)
16. [Future of Jobs Report 2025 — World Economic Forum](https://www.weforum.org/press/2025/01/future-of-jobs-report-2025-78-million-new-job-opportunities-by-2030-but-urgent-upskilling-needed-to-prepare-workforces/) — 2025-01 (Tier 0)
17. [AI linked to a fourfold increase in productivity growth — PwC](https://www.pwc.com/gx/en/news-room/press-releases/2025/ai-linked-to-a-fourfold-increase-in-productivity-growth.html) — 2025-06 (Tier 1)
18. [Gartner Says Generative AI will Require 80% of Engineering Workforce to Upskill Through 2027](https://www.gartner.com/en/newsroom/press-releases/2024-10-03-gartner-says-generative-ai-will-require-80-percent-of-engineering-workforce-to-upskill-through-2027) — 2024-10-03 (Tier 1)
19. [신기술분야 인력수급 전망 — 2027년까지 AI 12,800명 부족 (ZDNet Korea)](https://zdnet.co.kr/view/?no=20230901074558) — 2023-09-01 (Tier 1)
20. [주요국 AI 인재 양성 및 유치 정책 — SPRi 이슈리포트 IS-203](https://spri.kr/posts/view/23877?code=issue_reports&board_type=issue_reports&t=) — 2025-05-26 (Tier 1)
21. [The Rise of the AI Engineer — Latent Space](https://www.latent.space/p/ai-engineer) — 2023-06-30 (Tier 1)
22. [AI Is No Longer Just a Tech Occupation Story — Indeed Hiring Lab](https://www.hiringlab.org/2026/07/08/ai-is-no-longer-just-a-tech-occupation-story/) — 2026-07-08 (Tier 1)
23. [AI Job Titles in 2026: A CTO's Guide to the Naming Chaos](https://www.ivanturkovic.com/2026/04/24/ai-job-titles-2026-naming-chaos/) — 2026-04-24 (Tier 2)
24. [The impact of AI on software engineers in 2026 — Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-impact-of-ai-on-software-engineers-2026) — 2026 (Tier 1)
25. [AI writes the code now. What's left for software engineers? — SF Standard](https://sfstandard.com/2026/02/19/ai-writes-code-now-s-left-software-engineers/) — 2026-02-19 (Tier 2)
26. [개발자는 AI에게 대체될 것인가 — 토스 테크](https://toss.tech/article/will-ai-replace-developers) — 2026-01-21 (Tier 2)
27. [AI는 개발자의 역할을 어떻게 바꾸고 있나 — 삼성SDS](https://www.samsungsds.com/kr/insights/future-of-software-development-agentic-ai.html) — 2026-06-01 (Tier 2)
28. [AI Dev 26 x SF: Andrew Ng — The Future of Software Engineering (YouTube)](https://www.youtube.com/watch?v=g8um2AEf5ZA) — 2026 (Tier 1)
29. [AI Is No Longer Just a Tech Occupation Story — Indeed Hiring Lab](https://www.hiringlab.org/2026/07/08/ai-is-no-longer-just-a-tech-occupation-story/) — 2026-07-08 (Tier 1)
30. [It's time to be right (AI Dev 26 발표 원문) — Marc Brooker, AWS](https://brooker.co.za/blog/2026/04/30/be-right.html) — 2026-04-30 (Tier 1)

### Glossary — 이 리포트에서 쓴 용어

| 용어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| LLM | Large Language Model | 대량의 텍스트로 학습해 문장을 생성하는 거대 언어 모델 |
| RAG | Retrieval-Augmented Generation | 외부 문서를 찾아 근거로 붙인 뒤 답을 생성하는 방식 |
| evals | Evaluations | AI 산출물이 쓸 만한지 정해진 기준으로 반복 채점하는 절차 |
| error analysis | Error Analysis | 틀린 사례를 모아 원인과 유형을 분류하는 작업 |
| context engineering | Context Engineering | 모델에 무엇을 얼마나 넣어줄지 설계하는 일 |
| agentic workflow | Agentic Workflow | AI가 스스로 단계를 나눠 실행하고 결과를 확인하는 작업 흐름 |
| 코딩 에이전트 | Coding Agent | 지시를 받아 코드를 직접 작성·수정·실행하는 AI 도구 |
| 바이브 코딩 | Vibe Coding | 세부 구조를 따지지 않고 감으로 지시해 코드를 뽑는 방식 |
| 트레이드오프 | Trade-off | 비용·속도·안정성처럼 하나를 얻으면 하나를 내주는 선택 |
| MVP | Minimum Viable Product | 핵심 기능만 담아 빠르게 검증하는 최소 제품 |
| DORA | DevOps Research and Assessment | 구글이 운영하는 소프트웨어 개발 실태 연구 프로그램 |
| RCT | Randomized Controlled Trial | 대상을 무작위로 나눠 효과를 비교하는 실험 설계 |

<!-- nav-start -->
---

← [이전 2026-08-10](<20260810-AI-심층분석-google-maps-ask-maps>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-08-28](<20260828-AI-심층분석-ponytail-overengineering-guardrail>) →
<!-- nav-end -->
