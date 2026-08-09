# 그래프 엔지니어링은 프로덕션 에이전트의 진입 조건이 됐다

*📅 2026-08-09 · 🔖 graph-engineering, AI-agent, orchestration, LangGraph, agentic*

---

> 작성일: 2026-08-09 | 작성: AI 리서치팀

---

## 1. Executive Summary — 시장은 직선 데모에서 그래프 운영으로 넘어갔다

**에이전트 시장은 데모에서 운영으로, 직선에서 그래프로 넘어갔다.** 2026년 말 엔터프라이즈 앱의 40%가 task-specific 에이전트를 탑재하고, 응답자의 51%가 이미 프로덕션에서 에이전트를 돌린다.

**상황**: 프로덕션 에이전트가 51%까지 확산되고, 최상위 우려는 비용이 아니라 품질로 이동했다.
**판단**: 품질·복구·사람 승인을 구조로 다루는 그래프 설계가 도입의 실질 진입 조건이 됐다.
**액션**: 재시도·분기·병렬·승인 게이트가 필요한 파이프는 직선 데모 대신 그래프 런타임으로 재설계하라.
**신뢰도**: 높음 — 확인한 핵심 출처 16개, 1차 출처 8개(Gartner·LangChain 공식·OpenAI·Bloomberg·CNBC·TechCrunch 포함).

여기서 에이전트(agent, 스스로 도구를 호출해 다단계 과업을 수행하는 LLM 시스템)를 노드·엣지·공유 상태의 실행 그래프로 짜는 설계가 그래프 엔지니어링이다. LLM(Large Language Model, 대규모 언어 모델).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 대비) | 기준/출처 |
|------|------|--------------|----------|
| 엔터프라이즈 앱의 task-specific 에이전트 탑재율 | 40% (2026년 말 전망) | 2025년 5% 미만 → +8배 | 2025-08, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |
| 프로덕션에서 에이전트 운영 비율 | 약 51% | 78%는 도입 계획 중 | 2024, [LangChain](https://www.langchain.com/stateofaiagents) |
| Klarna 응대 해결 시간 | 2분 | 기존 11분 → -82% | 2024, [OpenAI](https://openai.com/index/klarna/) |
| SCM 소프트웨어 내 agentic AI 지출 | $53B (2030 전망) | n/a (신규 카테고리) | 2026-04, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-04-07-gartner-forecasts-supply-chain-management-software-with-agentic-ai-will-grow-to-53-billion-in-spend-by-2030) |

> SCM은 Supply Chain Management(공급망 관리)의 약어다.

### Top Takeaways

- **탑재율이 8배로 뛴다**: Gartner는 엔터프라이즈 앱의 40%가 2026년 말 task-specific 에이전트를 넣는다고 본다(2025년 5% 미만 대비).
- **절반이 이미 운영 중이다**: 1,300명+ 설문에서 51%가 프로덕션 에이전트를 돌리고, 78%가 도입을 계획한다.
- **우려는 비용이 아니라 품질이다**: 같은 설문에서 품질이 비용·안전의 2배 넘는 최상위 우려로 꼽혔다.
- **표준 런타임이 굳었다**: LangGraph는 Klarna·Uber·LinkedIn·Elastic·AppFolio 등에서 프로덕션에 쓰인다.

### Key Insights

- **[조직]** 직선 프로토타입을 그래프로 승격하는 리팩터링 예산을 도입 초기에 확보해야 한다.
- **[산업]** 프레임워크 경쟁축이 "얼마나 빨리 만드나"에서 "얼마나 안전하게 운영하나"로 옮겨갔다.
- **[패러다임]** 에이전트 신뢰성의 병목이 모델 성능에서 오케스트레이션 구조 설계로 이동했다.

다음 섹션은 시장이 왜 직선을 버리고 그래프로 옮겨갔는지, 누가 무엇으로 도입하는지를 본다.

---

## 2. 핵심 내용 — 수요·경쟁·도입이 같은 방향을 가리킨다

이 섹션은 "왜 시장이 그래프로 옮겨가고, 어떤 도구로 누가 도입하는가"에 답한다.

### 2-1. 수요 신호 — 품질 우려가 직선을 그래프로 밀어냈다 — 회복기·즉시·중요

**핵심 한 줄**: 품질이 최상위 우려가 되자 직선 데모가 밀려났다.

프로덕션 확산과 함께 우려의 무게중심이 바뀌었다. 1,300명+ 설문에서 품질이 비용·안전의 2배 넘는 최상위 우려로 나왔다[[M-01]](https://www.langchain.com/stateofaiagents). 직선 파이프는 앞 단계가 끝나야 다음이 시작하고, 실패해도 되돌아오지 못한다[[S-20]](https://www.anthropic.com/research/building-effective-agents).

구조 차이가 품질 격차로 드러난다. 독립 툴 호출을 병렬 그래프로 묶으면 지연이 최대 3.7배 줄고[[S-04]](https://arxiv.org/abs/2312.04511), 상태 기계로 짜면 ALFWorld 성공률이 ReAct 대비 +28pp 오른다[[S-10]](https://arxiv.org/abs/2403.11322). pp는 퍼센트포인트다. 이 수치는 기술 트랙에서 상세히 다뤘고, 여기서는 "왜 시장이 옮겨가나"의 근거로만 인용한다.

**함의 (So what)**
- **[조직]** 품질 SLA가 걸린 파이프는 재시도·검증 노드를 구조로 넣어 이번 분기부터 재설계한다.
- **[산업]** LangChain·Anthropic·Microsoft가 같은 오케스트레이션 어휘로 수렴하며 시장 언어가 통일됐다[[M-11]](https://www.anthropic.com/research/building-effective-agents).
- **[패러다임]** "더 좋은 모델이 품질을 해결한다"는 가정이 "구조가 품질을 결정한다"로 바뀌었다.

**지켜볼 것**: 다음 State of AI Agents 설문에서 품질 우려 비중과 프로덕션 비율 변화.

### 2-2. 경쟁 지형 — 그래프 런타임이 표준으로 굳고 진영이 갈렸다 — 회복기·즉시·긴급

**핵심 한 줄**: 시장은 그래프 런타임 한 겹으로 표준화됐다.

프레임워크 경쟁이 4개 진영으로 정리됐다. LangGraph는 상태·영속화·체크포인트가 가장 강해 복잡한 stateful 오케스트레이션을 가져갔다[[M-12]](https://github.com/langchain-ai/langgraph). CrewAI는 역할 기반 팀을 빠르게 짜는 접근으로 프로토타이핑을 가져갔다[[M-13]](https://github.com/crewAIInc/crewAI).

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_marketing_architecture_03.webp" alt="Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together se..." />
<figcaption><em>Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together se..., 출처: https://github.com/crewAIInc/crewAI</em></figcaption>
</figure>


플랫폼 사업자도 그래프로 붙었다. OpenAI는 2025년 3월 Agents SDK를 내며 handoff를 핵심 추상으로 뒀고[[M-15]](https://openai.github.io/openai-agents-python/), Microsoft는 AutoGen을 유지보수 모드로 돌리고 Semantic Kernel과 합쳐 그래프 워크플로를 얹은 Agent Framework를 후속으로 냈다[[M-14]](https://learn.microsoft.com/en-us/agent-framework/overview/)[[M-16]](https://github.com/microsoft/autogen).

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_marketing_architecture_02.webp" alt="Microsoft Learn" />
<figcaption><em>Microsoft Learn, 출처: https://learn.microsoft.com/en-us/agent-framework/overview/</em></figcaption>
</figure>


#### 프레임워크 포지셔닝 (as of 2026-08)

| 진영 | 강점 | 적합 고객 | 근거 |
|------|------|-----------|------|
| LangGraph | 상태·영속화·체크포인트·HITL | stateful 프로덕션 파이프 | [M-12](https://github.com/langchain-ai/langgraph) |
| CrewAI | 역할 기반·빠른 조립·MCP+A2A | 멀티에이전트 프로토타입 | [M-13](https://github.com/crewAIInc/crewAI) |
| OpenAI Agents SDK | handoff·guardrails·세션 | OpenAI 네이티브 파일럿 | [M-15](https://openai.github.io/openai-agents-python/) |
| Microsoft Agent Framework | 그래프 워크플로·Azure/.NET | Azure 중심 엔터프라이즈 | [M-14](https://learn.microsoft.com/en-us/agent-framework/overview/) |

> HITL은 Human-in-the-loop(사람 개입), MCP는 Model Context Protocol, A2A는 Agent-to-Agent 프로토콜의 약어다.

**함의 (So what)**
- **[조직]** 프레임워크 선택은 스택(OpenAI·Azure·오픈소스)과 stateful 요구를 기준으로 이번 분기 확정한다.
- **[산업]** AutoGen 유지보수 전환처럼 프레임워크 수명주기 리스크가 실재하니 선택에 반영해야 한다[[M-16]](https://github.com/microsoft/autogen).
- **[패러다임]** 에이전트를 "챗봇"이 아니라 "상태 기계"로 짜는 관점이 도구 시장의 기본 전제가 됐다.

**지켜볼 것**: Microsoft Agent Framework GA 이후 엔터프라이즈 채택 속도와 LangGraph 대비 점유.

### 2-3. 도입 사례 — 큰 성과와 뚜렷한 반전이 함께 왔다 — 회복기·즉시·긴급

**핵심 한 줄**: 성과는 컸지만 과도한 자동화는 되돌려졌다.

성과 사례는 구체적이다. LangGraph는 Klarna(응대 해결시간 -80%, 활성 사용자 8,500만)·Uber(코드 마이그레이션 유닛테스트 자동화)·LinkedIn(계층형 에이전트 리크루터)에서 프로덕션에 쓰인다[[M-02]](https://www.langchain.com/built-with-langgraph). Klarna의 어시스턴트는 고객 채팅 2/3를 처리해 정규직 700명분 일을 했고, 2024년 $40M 이익 개선으로 집계됐다[[M-05]](https://openai.com/index/klarna/).

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_marketing_architecture_01.webp" alt="Read the customer stories from companies that choose LangGraph to build their production GenAI applications." />
<figcaption><em>Read the customer stories from companies that choose LangGraph to build their production GenAI applications., 출처: https://www.langchain.com/built-with-langgraph</em></figcaption>
</figure>


그러나 반전이 왔다. Klarna는 2025년 비용을 과도한 평가 기준으로 삼아 품질이 낮아졌다고 인정하고 인간 채용을 재개했다[[M-07]](https://fortune.com/2025/05/09/klarna-ai-humans-return-on-investment/)[[M-08]](https://www.bloomberg.com/news/articles/2025-05-08/klarna-turns-from-ai-to-real-person-customer-service). 인력은 5,500명에서 약 3,000명으로 줄었으나, VIP 응대는 사람으로 되돌렸다[[M-10]](https://www.cnbc.com/2025/05/14/klarna-ceo-says-ai-helped-company-shrink-workforce-by-40percent.html)[[M-09]](https://techcrunch.com/2025/06/04/klarna-ceo-says-company-will-use-humans-to-offer-vip-customer-service/).

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_marketing_person_02.webp" alt="The Swedish fintech provider has been outspoken about its aggressive adoption of AI tools across the company." />
<figcaption><em>The Swedish fintech provider has been outspoken about its aggressive adoption of AI tools across the company., 출처: https://www.cnbc.com/2025/05/14/klarna-ceo-says-ai-helped-company-shrink-workforce-by-40percent.html</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_marketing_person_01.webp" alt="A woman in a call center" />
<figcaption><em>A woman in a call center, 출처: https://fortune.com/2025/05/09/klarna-ai-humans-return-on-investment/</em></figcaption>
</figure>


이 반전이 그래프 설계의 핵심 요소인 사람 승인 노드(HITL)의 사업적 근거다. 비가역·고위험 지점에서 사람이 끼어드는 게이트를 구조로 두면, 전면 자동화의 품질 실패를 피한다[[M-12]](https://github.com/langchain-ai/langgraph).

#### 도입 성과 vs 반전 (Klarna)

| 차원 | AI-first 초기(2024) | 조정 후(2025) | 시사점 |
|------|--------------------|--------------|--------|
| 자동화 범위 | 채팅 2/3 전면 | VIP는 사람 회귀 | 전면 자동화→선택적 자동화 |
| 평가 기준 | 비용 중심 | 품질 재강조 | 비용 최적화의 한계 |
| 인력 | 700명분 대체 | 프리미엄 재채용 | 사람 승인 노드 필요 |

**함의 (So what)**
- **[조직]** 자동화 범위를 전면이 아니라 위험도별로 나누고, 고위험 경로에 승인 게이트를 넣는다.
- **[산업]** Klarna·Uber·LinkedIn 등 레퍼런스가 쌓이며 그래프 도입이 실험에서 운영 기본기로 넘어갔다[[M-02]](https://www.langchain.com/built-with-langgraph).
- **[패러다임]** "에이전트가 사람을 전부 대체한다"는 가정이 "사람 승인을 구조에 넣는다"로 바뀌었다.

**지켜볼 것**: 후발 도입 기업이 Klarna의 품질 반전을 얼마나 초기 설계에 반영하는가.

### 2-4. 좌우 비교 — 직선 프로토타입에서 그래프 운영으로

| 차원 | 직선 프로토타입(과거) | 그래프 운영(현재) | Δ |
|------|---------------------|------------------|---|
| 실행 형태 | 순차 대기 | 병렬·분기·순환 | 지연 최대 -3.7배[[S-04]](https://arxiv.org/abs/2312.04511) |
| 실패 대응 | 처음부터 재실행 | 체크포인트 재개 | 복구 지점화 |
| 사람 개입 | 불가 | 승인 노드 삽입 | 품질 게이트 |
| 시장 위치 | 데모·PoC | 프로덕션 40% 전망 | 5%→40%[[M-03]](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |

**왜 진짜 중요한가**
수요·경쟁·도입이 따로 놀았다면 분기 단위 관찰 사항에 그쳤다. 세 신호가 같은 방향(직선→그래프)을 가리키기 때문에, 모델만 교체하는 데모형 접근은 프로덕션 품질 요구를 통과하지 못한다. 그래프 설계는 선택이 아니라 진입 조건이 됐다.

다음 섹션은 이 전환이 조직·산업·패러다임에 무엇을 의미하는지를 본다.

---

## 3. 인사이트 — 병목이 모델에서 구조로 옮겨갔다

이 섹션은 "이 전환이 우리 조직·시장·기술 가정에 무엇을 바꾸는가"에 답한다.

### 3-1. 조직 차원 — 리팩터링 예산과 승인 게이트를 먼저 확보한다

**[조직]** 직선 데모를 유지보수 가능한 그래프로 승격하는 리팩터링을 별도 예산으로 잡는다(PM 책임, 도입 첫 분기). **[조직]** 고위험·비가역 경로에는 사람 승인 노드를 넣어 Klarna식 품질 반전을 예방한다[[M-08]](https://www.bloomberg.com/news/articles/2025-05-08/klarna-turns-from-ai-to-real-person-customer-service). **[조직]** 프레임워크는 자사 스택과 stateful 요구를 기준으로 고르고, 벤더 수명주기 리스크를 계약에 반영한다[[M-16]](https://github.com/microsoft/autogen).

### 3-2. 산업 차원 — 경쟁축이 속도에서 운영 신뢰성으로 이동했다

**[산업]** LangGraph·CrewAI·OpenAI·Microsoft가 모두 그래프·상태·복구로 수렴하며, 경쟁축이 "얼마나 빨리 만드나"에서 "얼마나 안전하게 운영하나"로 옮겨갔다[[M-12]](https://github.com/langchain-ai/langgraph)[[M-14]](https://learn.microsoft.com/en-us/agent-framework/overview/). **[산업]** Gartner는 조직이 다단계 워크플로 오케스트레이션을 위해 단순 에이전트 클러스터 투자를 우선한다고 본다[[M-03]](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025). SCM 소프트웨어 내 agentic 지출만 2030년 $53B로 전망된다[[M-04]](https://www.gartner.com/en/newsroom/press-releases/2026-04-07-gartner-forecasts-supply-chain-management-software-with-agentic-ai-will-grow-to-53-billion-in-spend-by-2030).

### 3-3. 패러다임 차원 — 신뢰성의 병목이 모델에서 구조로 넘어갔다

**[패러다임]** 멀티에이전트 실패의 다수는 base-model 능력이 아니라 조정·검증 설계 결함에서 나온다[[S-09]](https://arxiv.org/abs/2503.13657). 병목이 모델에서 오케스트레이션 구조로 이동했다는 뜻이다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "더 좋은 모델이 품질을 해결한다" | "구조가 품질을 결정한다" |
| "에이전트를 직선 스크립트로 짠다" | "에이전트를 상태 기계로 짠다" |
| "전면 자동화가 목표다" | "사람 승인을 구조에 넣는다" |

### 3-4. 권위 인용 (Founder Quote)

> **Sebastian Siemiatkowski** (Klarna CEO) · 2025-05-08 · [Bloomberg](https://www.bloomberg.com/news/articles/2025-05-08/klarna-turns-from-ai-to-real-person-customer-service)
>
> "Cost unfortunately seems to have been a too predominant evaluation factor when organizing this, what you end up having is lower quality."
>
> *비용이 불행히도 이걸 설계할 때 지나치게 지배적인 평가 기준이 됐고, 그 결과 품질이 낮아졌다.*
>
> 컨텍스트: AI-first 응대를 가장 공격적으로 밀었던 CEO의 자기교정. 비용만 좇은 자동화의 한계와 사람 승인 구조의 필요를 시장에 각인했다.

**왜 진짜 중요한가**
조직·산업·패러다임 세 층이 한 결론을 가리킨다. 에이전트 경쟁이 모델 성능전에서 오케스트레이션 설계전으로 넘어갔다. 그래프를 다루는 팀이 품질·비용·복구를 동시에 잡고, 못 다루는 팀은 Klarna의 반전을 반복한다.

다음 섹션은 12~24개월 전망과 실무 도입 경로를 본다.

---

## 4. 향후 전망 — 표준 런타임 위에서 운영 역량이 승부를 가른다

이 섹션은 "앞으로 12~24개월 시장이 어떻게 움직이고 무엇을 준비할지"에 답한다.

### 4-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 프레임워크 선택이 스택별로 굳는다. Azure는 Agent Framework, OpenAI 네이티브는 Agents SDK로 갈린다 |
| H2 (중기) | 1~2년 | 관측·평가 스택이 그래프 런타임과 함께 번들된다. 품질 SLA가 도입 계약의 표준 항목이 된다 |
| H3 (장기) | 3~5년 | 그래프 자동 설계·최적화가 상용화되며, 사람은 승인 게이트와 정책 노드 설계에 집중한다 |

**[전망]** 2027-Q2까지 신규 엔터프라이즈 에이전트 프로젝트의 다수가 직선 체인이 아니라 그래프 런타임 위에서 출발한다(가능성 높음, >60%). 기각 조건: 주요 프레임워크가 그래프 프리미티브를 축소하거나, 단순 model-driven loop가 품질 우려를 해소하면 이 전망은 틀린다.

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 프레임워크 수명주기(AutoGen식 전환) | 높음 | 추상화 계층 분리·마이그레이션 경로 확보[[M-16]](https://github.com/microsoft/autogen) |
| 전면 자동화 품질 실패(Klarna식) | 높음 | 위험도별 사람 승인 노드 삽입[[M-08]](https://www.bloomberg.com/news/articles/2025-05-08/klarna-turns-from-ai-to-real-person-customer-service) |
| 프레임워크 공정 비교 부재 | 중간 | 자사 유스케이스 PoC로 직접 검증 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 시간 | 내용 |
|------|------|------|
| Now | 이번 분기 | 품질 SLA가 걸린 파이프 1개를 그래프로 재설계(PM 주도, 지연·복구율 측정) |
| Next | 3~6개월 | 스택 기준 프레임워크 확정 + 관측·평가 스택 병행 도입(엔지니어링 리드) |
| Later | 6개월+ | 그래프 자동 설계·정책 노드 표준화 모니터링(아키텍트) |

### 4-4. 행동 요청 (CTA)

직선 데모 한 개를 골라 재시도·병렬·승인 노드를 넣은 그래프로 이번 분기에 다시 짠다. 지연·복구율·품질 지표를 측정해 그래프 전환의 사업 효과를 수치로 남긴다.

### 4-5. 지난 분기 예측 회고

첫 발행이라 회고 표는 면제한다. 다음 발행(2026-Q4)에서 H1 전망(스택별 프레임워크 고착)과 프로덕션 비율 변화를 검증한다.

---

## Appendix — 방법론과 트랙 구분

- **트랙 구분**: 본 리포트는 마케팅(시장·도입·경쟁·비즈니스) 트랙이다. 메커니즘·벤치마크·한계의 기술 심층은 별도 기술 리서치 트랙(2026-08-09)에서 다뤘고, 여기서는 수요 신호의 근거로만 최소 인용했다.
- **소스 정책**: 정량·시장 주장은 공신력(allow) 출처만 채택했다. 콘텐츠팜·개인 블로그(medium·tistory 등)·시장조사 리스티클은 인용하지 않았다. 벤더 페이지는 제품 사실 서술과 자사 발표 케이스에만 링크하고, 성숙도·경쟁 판단은 교차 출처로 뒷받침했다.
- **미검증 제외**: "상태 관리 실패가 사고의 60%" 같은 미검증 수치는 1차 출처 확인 실패로 본문에서 제외했다.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| LLM | Large Language Model | 대규모 언어 모델 |
| HITL | Human-in-the-loop | 실행 중간에 사람이 승인·개입하는 지점 |
| SLA | Service Level Agreement | 서비스 수준 합의(품질·응답 기준) |
| SCM | Supply Chain Management | 공급망 관리 |
| MCP | Model Context Protocol | 모델·도구 연결 표준 프로토콜 |
| A2A | Agent-to-Agent | 에이전트 간 통신 프로토콜 |
| PoC | Proof of Concept | 개념 검증(소규모 시범) |
| pp | percentage point | 퍼센트포인트 |

## 출처

- [Gartner — 40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025)
- [Gartner — Agentic AI in SCM Software to $53B by 2030](https://www.gartner.com/en/newsroom/press-releases/2026-04-07-gartner-forecasts-supply-chain-management-software-with-agentic-ai-will-grow-to-53-billion-in-spend-by-2030)
- [LangChain — State of AI Agents Report](https://www.langchain.com/stateofaiagents)
- [LangChain — Built with LangGraph](https://www.langchain.com/built-with-langgraph)
- [LangGraph — GitHub](https://github.com/langchain-ai/langgraph)
- [OpenAI — Klarna's AI assistant does the work of 700 full-time agents](https://openai.com/index/klarna/)
- [Klarna — AI assistant handles two-thirds of customer service chats](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/)
- [Fortune — Klarna plans to hire humans again](https://fortune.com/2025/05/09/klarna-ai-humans-return-on-investment/)
- [Bloomberg — Klarna Turns From AI to Real Person Customer Service](https://www.bloomberg.com/news/articles/2025-05-08/klarna-turns-from-ai-to-real-person-customer-service)
- [TechCrunch — Klarna CEO says company will use humans for VIP customer service](https://techcrunch.com/2025/06/04/klarna-ceo-says-company-will-use-humans-to-offer-vip-customer-service/)
- [CNBC — Klarna CEO says AI helped shrink workforce by 40%](https://www.cnbc.com/2025/05/14/klarna-ceo-says-ai-helped-company-shrink-workforce-by-40percent.html)
- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [CrewAI — GitHub](https://github.com/crewAIInc/crewAI)
- [Microsoft Agent Framework — overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [OpenAI Agents SDK — docs](https://openai.github.io/openai-agents-python/)
- [Microsoft AutoGen — GitHub](https://github.com/microsoft/autogen)
- [LLMCompiler (arXiv 2312.04511)](https://arxiv.org/abs/2312.04511)
- [StateFlow (arXiv 2403.11322)](https://arxiv.org/abs/2403.11322)
- [MAST: Why Do Multi-Agent LLM Systems Fail? (arXiv 2503.13657)](https://arxiv.org/abs/2503.13657)
