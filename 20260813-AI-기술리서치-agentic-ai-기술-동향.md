# Agentic AI 기술 동향 — 루프·프로토콜·메모리가 스택을 만들고, 신뢰성이 다음을 가른다

*📅 2026-08-13 · 🔖 agentic-ai, llm-agents, multi-agent, tool-use, mcp, a2a, agent-memory, benchmarks*

---

> 작성일: 2026-08-13 | 작성: AI 리서치팀

---

## 1. Executive Summary — 트렌드는 스택 표준화, 병목은 신뢰성이다

**Agentic AI는 단일 능력이 아니라 6층 기술 스택으로 굳어졌다.** 추론 루프·툴 유즈·오케스트레이션·메모리·평가·안전이 각각 별도 계층으로 분화했고, 컴퓨터 조작 능력은 OSWorld에서 12%에서 66.3%로 1년 만에 뛰었다 [S-30].

**상황**: 2024~2026년 사이 ReAct 루프·MCP·멀티에이전트 그래프가 사실상 표준으로 자리잡았다 [S-01, S-06, S-15].
**판단**: 능력은 급상승했으나 다회 일관성(pass^8 25% 미만)이 실전 도입의 실질 병목이다 [S-18].
**액션**: 고정 절차는 워크플로로, 검증 신호 있는 과제만 자율 에이전트로 분리 설계한다 [S-06].
**신뢰도**: 높음 — 1차 출처 38개, peer-reviewed 7개, 재현 코드/체크포인트 공개 18개.

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| 컴퓨터유즈 정확도 (OSWorld) | 66.3% | +54.3pp (vs 2024, 12%) | 6 | 2026, [S-30](https://hai.stanford.edu/ai-index/2026-ai-index-report) |
| 코딩 에이전트 (SWE-bench Verified) | 80.9% | +6.0pp (~6개월) | 7 | 2025, [S-22](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) |
| 다회 일관성 (τ-bench retail pass^8) | 25% 미만 | 신규 지표 | 4 | 2024-06, [S-18](https://arxiv.org/abs/2406.12045) |
| 멀티에이전트 리서치 성능 | +90.2% (vs 단일) | 토큰 약 15배 | 5 | 2025-06, [S-07](https://www.anthropic.com/engineering/multi-agent-research-system) |

### Top Findings

- **ReAct 루프가 에이전트의 기본 실행 단위다**: 추론과 도구 호출을 교차해 ALFWorld 성공률을 34pp 올렸다 [S-01].
- **MCP·A2A가 통합을 프로토콜로 대체한다**: MCP는 2024-11 JSON-RPC 2.0 표준으로 공개됐다 [S-15, S-16].
- **멀티에이전트는 성능을 사고 토큰을 지불한다**: 단일 대비 90.2% 우위, 토큰은 채팅의 15배다 [S-07].
- **메모리가 별도 계층으로 분화했다**: Mem0는 장기기억으로 지연을 91% 낮췄다 [S-10].
- **신뢰성이 최대 병목이다**: 최상위 에이전트도 τ-bench pass^8이 25% 미만이다 [S-18].

### Key Insights

- **[연구]** 다회 일관성(pass^k)과 장기 신뢰성의 표준 벤치마크 부재가 다음 연구의 1순위 공백이다 [S-18, S-35].
- **[엔지니어링]** 컨텍스트 창은 무한 자원이 아니라 관리 대상이다 — compaction·서브에이전트 요약이 기본기가 됐다 [S-08].
- **[조직]** 도입 결정은 "자율성 대 토큰·지연 비용" 트레이드오프의 명시적 선택이다 [S-06, S-07].

다음 섹션은 이 스택이 어떤 문제에서 등장했고 왜 지금 중요해졌는지 본다.

---

## 2. Background & Context — 언어모델이 "행동"을 얻으면서 에이전트가 열렸다

이 섹션은 "Agentic AI가 어떤 문제에서 등장했고 왜 2026년 지금 중요한가"에 답한다.

**핵심 한 줄**: 추론에 행동을 붙인 순간, LLM은 도구가 됐다.

### 2-1. 정의와 범위 (NIST 스타일 명세)

Agentic AI(자율 에이전트 AI)는 제한된 감독 아래 복잡한 목표를 추구하는 LLM 기반 시스템이다 [S-31]. 최근 문헌은 이를 둘로 나눈다. AI Agent는 모듈형·단일 과제 자동화이고, Agentic AI는 멀티에이전트 협업·동적 과제 분해·지속 메모리·조율된 자율성을 갖춘 상위 개념이다 [S-29].

실무에서 더 유용한 구분은 워크플로와 에이전트의 분리다 [S-06]. 워크플로는 LLM과 도구를 미리 정의된 코드 경로로 오케스트레이션한다 [S-06]. 에이전트는 LLM이 자기 과정과 도구 사용을 스스로 지시한다 [S-06]. 두 경우 모두 최소 빌딩블록은 augmented LLM(LLM에 검색·도구·메모리를 결합)이다 [S-06].

### 2-2. 등장 배경과 시간선

에이전트는 세 흐름이 합류하며 가능해졌다. 다단계 추론의 창발 [S-04], 추론과 행동의 결합 [S-01], 도구 사용의 학습화 [S-02]다.

```
2022-01  CoT       대형 모델 다단계 추론 창발            [S-04]
2022-10  ReAct     추론+행동 교차 패러다임               [S-01]
2023-02  Toolformer self-supervised 툴 유즈 (5종 API)   [S-02]
2023-03  Reflexion 언어적 자기강화 메모리               [S-03]
2023-05  ToT       사고 탐색 (BFS/DFS)                  [S-05]
2023-08  AutoGen   멀티에이전트 대화                    [S-11]
2023-10  MemGPT    OS식 계층 메모리                     [S-09]
2024-09  o1        RL 기반 test-time 추론               [S-37]
2024-10  computeruse GUI 조작 에이전트                  [S-23]
2024-11  MCP       툴 상호운용 표준                     [S-15]
2025-04  ADK / A2A 오케스트레이션·에이전트 간 프로토콜   [S-14, S-17]
2025-06  멀티에이전트 시스템 / SLM 주장                 [S-07, S-27]
2026     AI Index  능력 급상승·신뢰성 격차 병존          [S-30]
```

**왜 진짜 중요한가**

추론(CoT)만 있을 때 LLM은 생각은 해도 세상을 건드리지 못했다 [S-04]. ReAct가 추론에 행동을 붙이자 답변기가 실행기로 바뀌었다 [S-01]. 2024년 이후 쏟아진 프로토콜과 프레임워크는 이 실행기를 산업 규모로 이어붙이는 배관 공사에 가깝다 [S-15, S-17]. 지금의 트렌드는 새 알고리즘 발명이 아니라, 검증된 루프를 표준으로 굳히는 산업화다.

다음 섹션은 이 스택의 핵심 메커니즘과 계층 지도를 본다.

---

## 3. Technical Deep Dive — 6개 계층이 자율 에이전트를 구성한다

이 섹션은 "Agentic AI가 무엇으로 이루어졌고 정확히 어떻게 동작하는가"에 답한다. 특징·설명 2축의 핵심이다.

### 3-1. 핵심 메커니즘 — 특징(구성요소) + 설명(동작)

**핵심 한 줄**: 에이전트는 추론-행동-관찰 루프의 반복이다.

**특징 (구성요소 분해)**: 자율 에이전트 스택은 6개 계층으로 분해된다. (1) 추론·계획 — CoT(Chain-of-Thought, 사고 사슬)·ToT(Tree of Thoughts, 사고 트리)로 다음 행동을 결정한다 [S-04, S-05]. (2) 툴 유즈/함수호출 — 외부 API를 언제·어떻게 호출할지 결정한다 [S-02]. (3) 메모리 — 컨텍스트 창 밖 정보를 페이징·검색한다 [S-09]. (4) 오케스트레이션 — 여러 에이전트를 그래프·상태기계로 조율한다 [S-12]. (5) 상호운용 프로토콜 — MCP(Model Context Protocol)·A2A(Agent2Agent)로 도구·에이전트를 연결한다 [S-16, S-17]. (6) 평가·안전 — 벤치마크와 가드레일로 행동을 검증한다 [S-18, S-24]. 계층을 나눈 이유는 관심사 분리다. 추론 모델을 교체해도 오케스트레이션·메모리 계층은 재사용된다 [S-06].

**설명 (동작·데이터 흐름)**: 단일 에이전트의 한 스텝은 추론-행동-관찰 루프를 돈다. LLM이 추론 trace를 생성해 다음 도구 호출(action)을 선택하고 [S-01], 도구가 관찰(observation)을 반환해 다음 추론의 입력으로 컨텍스트에 쌓인다 [S-01]. 루프는 종료 조건(목표 달성·승인 대기)까지 반복된다 [S-13]. 과거 정보가 컨텍스트 창을 넘으면 메모리 계층이 외부 저장소에서 인출한다 [S-09].

```
                       [ Agentic AI 6-Layer Stack ]

  사용자 목표
      │
      ▼
┌───────────────────────────────────────────────┐
│ (1) 추론·계획   CoT / ToT / test-time RL       │  [S-04,S-05,S-37]
└───────────────┬───────────────────────────────┘
                │ 다음 action 결정
                ▼
┌───────────────────────────────────────────────┐
│ (2) 툴 유즈/함수호출   ── (5) MCP/A2A 프로토콜 ─┼──▶ 외부 도구·타 에이전트
└───────────────┬───────────────────────────────┘  [S-02,S-16,S-17]
                │ observation
                ▼
┌───────────────────────────────────────────────┐        ┌──────────────┐
│ (4) 오케스트레이션 (그래프/상태기계)            │◀──────▶│ (3) 메모리    │
│     orchestrator ─▶ worker A / worker B ...    │  상태   │  main/external│
└───────────────┬───────────────────────────────┘        └──────────────┘
                │                                          [S-09,S-12]
                ▼
┌───────────────────────────────────────────────┐
│ (6) 평가·안전  벤치마크 / 가드레일 / 인젝션 방어 │  [S-18,S-24]
└───────────────┬───────────────────────────────┘
                ▼
             최종 결과
```

멀티에이전트는 이 루프를 오케스트레이터-워커로 확장한다 [S-07]. 리드 에이전트가 서브에이전트를 병렬로 생성하고, 각 서브에이전트는 독립 컨텍스트 창에서 부분 과제를 수행한 뒤 요약을 반환한다 [S-07].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260813/20260813_tech-research_architecture_01.webp" alt="오케스트레이터-워커 멀티에이전트 워크플로 다이어그램 — 리드 에이전트가 서브에이전트를 생성해 병렬 탐색" />
<figcaption><em>오케스트레이터-워커 멀티에이전트 워크플로: 리드 에이전트가 서브에이전트를 생성해 병렬로 탐색한다. 출처: https://www.anthropic.com/engineering/multi-agent-research-system</em></figcaption>
</figure>

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260813/20260813_tech-research_architecture_02.webp" alt="멀티에이전트 아키텍처 동작 — 사용자 질의가 리드 에이전트를 거쳐 전문화된 서브에이전트로 분기" />
<figcaption><em>멀티에이전트 아키텍처의 동작: 사용자 질의가 리드 에이전트를 거쳐 서로 다른 측면을 담당하는 서브에이전트로 분기한다. 출처: https://www.anthropic.com/engineering/multi-agent-research-system</em></figcaption>
</figure>

### 3-2. 주요 변형 / 분류 체계 (taxonomy) — 차이점의 기반

에이전트 제어 흐름은 자율성 축으로 분류된다 [S-06]. 낮은 자율성부터 프롬프트 체이닝·라우팅·병렬화·오케스트레이터-워커·평가자-최적화기, 그리고 완전 자율 에이전트 순이다 [S-06]. 메모리는 원천 축으로 분류된다. 시행 내(inside-trial)·시행 간(cross-trial)·외부 지식으로 나뉘고, 읽기·쓰기·반성 연산을 갖는다 [S-38]. 이 분류가 §4-2 비교 매트릭스의 행이 된다.

### 3-3. 구현 고려사항

| 항목 | 요구/특성 | 출처 |
|------|----------|------|
| 오케스트레이션 프리미티브 | 노드+엣지+공유 상태, durable execution, checkpoint | [S-12] |
| 상호운용 | MCP(JSON-RPC 2.0, Host/Client/Server 3역할, LSP 영감) | [S-16] |
| 에이전트 간 통신 | A2A Agent Card, JSON-RPC 2.0 over HTTP, 에이전트 내부 비공개(opacity) | [S-17] |
| 컨텍스트 관리 | compaction·노트테이킹·JIT 검색, 서브에이전트 요약 1,000~2,000 토큰 | [S-08] |
| 종료·안전 | handoff·guardrail·승인 일시정지(agent 레벨) | [S-13] |

**함의 (So what)** — 3계층
- **[연구]** 계층 간 인터페이스 표준(특히 메모리-오케스트레이션)이 아직 미정립 공백이다 [S-38].
- **[엔지니어링]** 에이전트-컴퓨터 인터페이스(ACI) 설계에 사람용 UI만큼 투자해야 한다 [S-06].
- **[조직]** 프로토콜 채택(MCP/A2A)은 벤더 종속을 줄이는 아키텍처 결정이다 [S-15, S-17].

**왜 진짜 중요한가**

계층 분리는 단순한 정리 정돈이 아니다. 추론 모델이 매 분기 교체되는 환경에서, 오케스트레이션·메모리·프로토콜을 모델과 분리해야 재작성 비용을 줄인다 [S-06]. MCP·A2A가 빠르게 확산된 이유도 여기 있다. 개별 통합을 N×M에서 N+M으로 줄이는 배관 표준이기 때문이다 [S-15].

다음 섹션은 이 스택이 얼마나 잘 동작하는지 벤치마크로 본다.

---

## 4. Benchmarks & Evaluation — 능력은 올랐고 일관성은 낮다

이 섹션은 "이 기술이 얼마나 잘 동작하는가, 어떻게 측정했는가"에 답한다.

**핵심 한 줄**: pass@1은 올랐지만 pass^k는 여전히 무너진다.

### 4-1. 평가 셋·메트릭·SOTA 비교 표

| 벤치마크 | 대표 시스템 | 점수 | 인간/기준 | 기준 시점 | 출처 |
|---------|------------|------|----------|----------|------|
| GAIA (일반 어시스턴트) | GPT-4 + plugins | 15% | 인간 92% | 2023-11 | [S-19] |
| WebArena (웹 과제 812개) | GPT-4 agent | 14.41% | 인간 78.24% | 2023-07 | [S-20] |
| τ-bench retail (도구·정책) | gpt-4o | pass^1 50% 미만 / pass^8 25% 미만 | 단일 정답 | 2024-06 | [S-18] |
| SWE-bench Verified (코딩) | Claude 3.5 Sonnet | 33.4 → 49.0 | — | 2024-10 | [S-23] |
| SWE-bench Verified (코딩) | 프런티어 SOTA | 74.9 → 80.9 | — | 2025 | [S-22] |
| OSWorld (컴퓨터유즈) | Claude computer use | 14.9 → 66.3 | 인간 근접(6pp 차) | 2024-10 → 2026 | [S-23, S-30] |

여기서 SOTA(State-of-the-Art, 최고 성능)는 코딩·GUI 과제에서 빠르게 상승했다 [S-22, S-30]. 반면 다회 일관성 지표 pass^k(같은 과제 k회 반복 시 전부 성공할 확률)는 낮게 유지된다 [S-18].

### 4-2. 비교 매트릭스 (제어 흐름 접근 × 핵심 축)

comparison_targets는 시장 경쟁사가 아니라 에이전트 제어 흐름 접근이다. 다섯 접근을 다섯 축으로 비교한다.

| 접근 | 장기·다단계 정확도 | 지연·비용 | 토큰/메모리 오버헤드 | 구현 복잡도 | 오류 복구·신뢰성 | 출처 |
|------|------------------|-----------|---------------------|------------|-----------------|------|
| 결정형 프롬프트 체이닝 | 고정 경로에 안정·예측가능 | 낮음(고정 호출) | 낮음 | 낮음(코드 경로 명시) | 경로 밖 상황 처리 불가 | [S-06] |
| ReAct 단일 루프 | 단순 도구 과제 강함, 장기서 오류 누적 | 중간 | 중간 | 낮음(예시 1~2개) | 자기수정 있으나 검증자 없음 | [S-01, S-06] |
| Plan-and-Execute | 계획 분해로 장기 개선, 계획 오류 전파 | 중간~높음 | 중간 | 중간 | 재계획 가능, 계획-실행 불일치 | [S-05, S-28] |
| 멀티에이전트 오케스트레이터-워커 | 병렬 리서치 최고(단일 대비 90.2%) | 높음(토큰 15배) | 높음(서브에이전트별 독립 컨텍스트) | 높음(조정·상태관리) | 국소 실패 흡수, 누적오차 존재 | [S-07, S-35] |
| Reflection 자기비평 루프 | 검증가능 과제 강함(HumanEval 91%) | 높음(반복 시행) | 중간(반성 메모리) | 중간 | 언어적 자기강화로 개선 | [S-03] |

**왜 다른가**: 핵심 트레이드오프는 "자율성·병렬성이 오르면 토큰·지연·조정 비용이 오른다"이다 [S-06, S-07]. 멀티에이전트는 서브에이전트가 독립 컨텍스트를 쓰므로 폭넓은 탐색에 강하지만, 토큰이 채팅의 약 15배로 늘고 토큰량이 성능 분산의 80%를 설명한다 [S-07]. Reflection은 테스트 통과 같은 검증 신호가 있을 때만 자기개선이 수렴한다 [S-03].

**선택 기준**: 고정 절차 자동화는 체이닝 [S-06]. 단순 도구 질의는 단일 ReAct [S-01]. 검증가능한 코드·수학은 Reflection [S-03]. 폭넓은 병렬 비교·리서치는 비용을 감내할 때만 오케스트레이터-워커 [S-07].

### 4-3. 재현성 평가

| 자산 | 공개 여부 | 출처 |
|------|----------|------|
| ReAct / Reflexion / ToT 코드 | 공개 | [S-01, S-03, S-05] |
| τ-bench / WebArena / SWE-bench 하네스 | 공개(재현가능) | [S-18, S-20, S-21] |
| MemGPT(Letta) / Mem0 구현 | 공개 | [S-09, S-10] |
| LangGraph / ADK / OpenAI Agents SDK | 오픈소스 | [S-12, S-14, S-13] |
| MCP / A2A 스펙 | 오픈 표준 | [S-16, S-17] |

**왜 진짜 중요한가**

벤치마크 격차의 방향이 의사결정을 가른다. 코딩·GUI처럼 최종정답형 과제는 빠르게 포화하지만 [S-22], 정책 준수·다회 일관성은 여전히 낮다 [S-18]. 따라서 "에이전트가 되느냐"가 아니라 "우리 과제가 최종정답형이냐 다회 일관성형이냐"가 도입 성패를 결정한다 [S-18, S-22].

다음 섹션은 학계·산업이 이 스택을 어떻게 받아들이는지 본다.

---

## 5. Adoption — 학계와 산업 (최소화)

이 섹션은 "누가 어떻게 받아들이고 있는가"에 답한다.

**핵심 한 줄**: 프레임워크는 표준화됐고, 실전 배포는 아직 초입이다.

### 5-1. 학계·기술 채택

에이전트는 서베이가 폭증하며 분야로 정착했다. 광범위 서베이가 brain-perception-action 프레임을 정리했고 [S-28], 멀티에이전트 서베이는 125개 논문을 3개 응용 범주로 분류했다 [S-35]. 컨텍스트 엔지니어링 서베이는 1,400편 이상을 검토해 RAG·메모리를 하위 분야로 통합했고 [S-34], 에이전트형 RL 서베이는 500편 이상을 능력별로 정리했다 [S-26].

### 5-2. 산업 채택 (기술 통합 중심)

산업 채택은 프레임워크·프로토콜 통합으로 나타난다. LangGraph는 durable execution과 checkpoint를 제공하는 그래프 오케스트레이션으로 다수 기업 시스템에 통합됐다 [S-12]. Google ADK는 Sequential·Parallel·Loop 세 워크플로 에이전트 타입과 100개 이상 커넥터를 제공한다 [S-14]. OpenAI Agents SDK는 handoff·guardrail·agents-as-tools를 표준화했다 [S-13]. MCP는 2024-11 공개 후 도구 연결 표준으로, A2A는 2025-06 Linux Foundation에 기증되며 벤더 중립 표준으로 이동했다 [S-15, S-17].

### 5-3. 성숙도(Hype Cycle) + IRL 종합 진단

- **성숙도**: 회복기 (과열기의 기대를 지나 실측 벤치마크로 재조정 중) [S-30, S-18]
- **IRL**: 7 (LangGraph·ADK·SDK 등 표준 프레임워크 통합, 프로토콜 표준화) [S-12, S-13, S-14]
- **도입 시점**: 즉시 (오픈소스 프레임워크·프로토콜 공개) [S-12]

**함의 (So what)** — 3계층
- **[연구]** 그룹 행동의 객관적 평가 지표가 없어 멀티에이전트 우열 판정이 어렵다 [S-35].
- **[엔지니어링]** 프레임워크는 성숙했으나 관측성·비용 제어가 운영의 실질 과제다 [S-07].
- **[조직]** AI Index 2026 기준 실제 업무 배포는 대부분 기능에서 한 자릿수 퍼센트에 머문다 [S-30].

**왜 진짜 중요한가**

프레임워크 성숙(IRL 7)과 실전 배포 초입(한 자릿수 퍼센트) 사이의 간극이 현재 국면을 규정한다 [S-30]. 도구는 준비됐으나 신뢰성·비용·안전이 대규모 배포를 막는다 [S-07, S-18]. 이 간극이 곧 다음 12~24개월의 기회 지대다.

다음 섹션은 이 스택의 명시된 한계와 미해결 문제를 본다.

---

## 6. Limitations & Open Problems — 신뢰성·비용·보안이 3대 벽이다

이 섹션은 "이 기술의 한계와 아직 풀리지 않은 문제는 무엇인가"에 답한다.

**핵심 한 줄**: 에이전트는 똑똑해졌지만 아직 믿음직하지 않다.

### 6-1. 명시된 한계 (Author-stated)

- **신뢰성**: 다회 반복 일관성이 붕괴한다 — τ-bench retail pass^8이 25% 미만이다 [S-18].
- **비용/토큰**: 멀티에이전트는 채팅의 약 15배 토큰을 쓰고, 토큰량이 성능 분산의 80%를 설명한다 [S-07].
- **컨텍스트**: 토큰이 늘수록 recall이 떨어지는 context rot이 존재한다 [S-08].
- **누적오차**: 멀티에이전트 라운드 간 오차 누적과 효율 폭발이 보고된다 [S-35].
- **물리 접지**: 로봇 실세계 가사 과제 성공률이 12%에 그친다 [S-30].

### 6-2. 미해결 문제 (Open Problems)

- 멀티에이전트 그룹 행동의 객관적 평가 지표 부재 — 표준 벤치마크 없음 [S-35] [Insufficient evidence].
- 장기 신뢰성(누적오차)의 표준 정량 기준 미확립 — METR 시간지평은 유망하나 도메인 제한 [S-33] [Insufficient evidence].
- 한국어 기반 에이전트 벤치마크 사례 — 수집 자료에서 확인 0건 [Insufficient evidence].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 |
|------|------|------|
| 정확성 | 다회 일관성 붕괴, 환각 [S-18] | 검증 신호 있는 과제로 범위 제한 [S-03] |
| 견고성 | 간접 프롬프트 인젝션, RAG poisoning, 멀티에이전트 웜 [S-24] | 스포트라이팅·계층적 신뢰·인출 콘텐츠 샌드박싱 [S-24] |
| 설명가능성 | 자율 행동의 추적 어려움 [S-31] | 에이전트 고유 식별자·트레이싱 [S-13, S-31] |
| 운영 | 토큰·지연 비용 폭발 [S-07] | 승인 게이트·이종 소형모델 활용 [S-31, S-27] |

특히 에이전트 스킬·도구 콘텐츠 경유의 간접 인젝션이 트리비얼하게 악용 가능한 신흥 공격면으로 보고됐다 [S-25].

**왜 진짜 중요한가**

세 벽은 따로 놀지 않고 서로 맞물린다. 신뢰성을 높이려 멀티에이전트를 쓰면 비용이 뛰고 [S-07], 자율성을 키우면 인젝션 공격면이 넓어진다 [S-24]. 결국 한계는 개별 버그가 아니라 자율성·비용·안전이 이루는 구조적 트레이드오프다. 이 삼각형을 먼저 이해하는 것이 도입 설계의 출발점이다 [S-06].

다음 섹션은 앞으로 12~24개월 어떤 기술이 예측되는지 본다.

---

## 7. Outlook — 다음은 "신뢰성 엔지니어링"과 표준 전쟁이다

이 섹션은 "앞으로 12~24개월 어떻게 진화할지, 무엇을 준비할지"에 답한다.

**핵심 한 줄**: 능력 경쟁은 신뢰성·비용 경쟁으로 이동한다.

### 7-1. Three Horizons 전망 (예측 시점·임계값·기각 조건)

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| **H1 (단기)** | ~6개월 | 프로토콜 정착 — MCP가 도구 연결의 사실상 기본값이 된다 [전망, 근거 S-15, S-16]. (확률: 높음, 60% 초과) | 검증 시점 2026-Q4. 주요 프레임워크 3개 이상이 MCP를 기본 지원하지 않으면 기각 |
| **H2 (중기)** | 1~2년 | 신뢰성 지표 전환 — pass@1 중심 평가가 pass^k·정책 준수 중심으로 이동한다 [전망, 근거 S-18, S-22]. (확률: 높음) | 검증 시점 2027 상반기. 프런티어 릴리스가 pass^k/τ-bench류를 표준 보고하지 않으면 기각 |
| **H2 (중기)** | 1~2년 | 이종 모델 스택 확산 — 루틴 호출은 SLM, 개방형 추론은 대형모델로 분리된다 [전망, 근거 S-27, S-36]. (확률: 시나리오, 60% 미만) | 검증 시점 2027 하반기. 주요 프레임워크가 모델 라우팅을 1급 기능으로 넣지 않으면 약화 |
| **H3 (장기)** | 3~5년 | 장기 자율 — 시간지평 배가 추세가 유지되면 수시간 과제를 자율 수행한다 [전망, 근거 S-33]. DeepMind는 에이전트 능력과 결합한 AGI가 향후 수년 내 가능할 수 있다고 본다 [S-32]. (확률: 시나리오) | 7개월 배가 추세가 2회 연속 관측 실패 시 기각 [S-33] |

### 7-2. Watchlist (다음 분기 추적 지표)

- **다회 일관성 표준화**: τ-bench류 pass^k가 프런티어 릴리스 표준 지표가 되는가 [S-18].
- **프로토콜 채택률**: MCP·A2A의 프레임워크 기본 지원 확산 [S-16, S-17].
- **신뢰성 벤치마크 신설**: 그룹 행동·장기 과제의 표준 평가 등장 [S-35].
- **온디바이스 에이전트**: SLM 함수호출 정확도의 엣지 벤치마크 개선 [S-36].
- **인젝션 방어**: 간접 프롬프트 인젝션 성공률(ASR) 하락 추세 [S-24, S-25].

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | 결정형 워크플로로 단일 과제 자동화, 자율성 최소화 [S-06] | ~3개월 | 과제 성공률·비용/건 |
| **준비** | MCP로 도구 연결 표준화, 메모리·트레이싱 계층 도입 [S-15, S-13] | 3~6개월 | pass^k 일관성·관측성 |
| **확장** | 검증 신호 있는 과제만 멀티에이전트 전환, 비용 상한 설정 [S-07] | 6개월+ | 토큰/건·안전 사고율 |

### 7-4. 회고 (첫 발행 면제)

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

**왜 진짜 중요한가**

지난 2년의 경쟁이 "무엇을 할 수 있나"였다면, 다음 2년은 "얼마나 믿고 얼마에 할 수 있나"다 [S-18, S-07]. 능력은 이미 상당 부분 확보됐고 [S-30], 표준·신뢰성·비용이 승부처로 이동한다. 프로토콜 표준 전쟁과 신뢰성 엔지니어링을 함께 추적하는 조직이 다음 국면을 주도한다 [S-16, S-33].

---

## 8. References

> Tier 0 비율: 100% (절대 수 38개). Tier 3 비율: 0% (10% 이하 목표 충족). Reproducible(코드·체크포인트 공개) 18개.

### 8-1. Peer-reviewed
- **S-01** | Yao et al. | "ReAct: Synergizing Reasoning and Acting in Language Models" | ICLR 2023 | https://arxiv.org/abs/2210.03629 | 1.0 / Tier 0 / reproducible
- **S-02** | Schick et al. | "Toolformer: Language Models Can Teach Themselves to Use Tools" | NeurIPS 2023 | https://arxiv.org/abs/2302.04761 | 0.9 / Tier 0
- **S-03** | Shinn et al. | "Reflexion: Language Agents with Verbal Reinforcement Learning" | NeurIPS 2023 | https://arxiv.org/abs/2303.11366 | 0.95 / Tier 0 / reproducible
- **S-04** | Wei et al. | "Chain-of-Thought Prompting Elicits Reasoning in LLMs" | NeurIPS 2022 | https://arxiv.org/abs/2201.11903 | 0.95 / Tier 0
- **S-05** | Yao et al. | "Tree of Thoughts" | NeurIPS 2023 | https://arxiv.org/abs/2305.10601 | 0.9 / Tier 0 / reproducible
- **S-19** | Mialon et al. | "GAIA: a benchmark for General AI Assistants" | ICLR 2024 | https://arxiv.org/abs/2311.12983 | 0.85 / Tier 0 / reproducible
- **S-20** | Zhou et al. | "WebArena" | ICLR 2024 | https://arxiv.org/abs/2307.13854 | 0.83 / Tier 0 / reproducible

### 8-2. Preprint
- **S-09** | Packer et al. | "MemGPT: Towards LLMs as Operating Systems" | arXiv 2023 | https://arxiv.org/abs/2310.08560 | 0.8 / Tier 0 / reproducible
- **S-10** | Chhikara et al. | "Mem0" | arXiv 2025 | https://arxiv.org/abs/2504.19413 | 0.75 / Tier 0 / reproducible
- **S-11** | Wu et al. | "AutoGen" | arXiv 2023 | https://arxiv.org/abs/2308.08155 | 0.8 / Tier 0 / reproducible
- **S-18** | Yao et al. | "tau-bench" | arXiv 2024 | https://arxiv.org/abs/2406.12045 | 0.82 / Tier 0 / reproducible
- **S-25** | (2025) | "Agent Skills Enable Trivially Simple Prompt Injections" | arXiv 2025 | https://arxiv.org/abs/2510.26328 | 0.7 / Tier 0
- **S-26** | Zhang et al. | "The Landscape of Agentic RL for LLMs: A Survey" | arXiv 2025 | https://arxiv.org/abs/2509.02547 | 0.78 / Tier 0
- **S-28** | Xi et al. | "The Rise and Potential of LLM Based Agents: A Survey" | arXiv 2023 | https://arxiv.org/abs/2309.07864 | 0.8 / Tier 0
- **S-29** | Sapkota et al. | "AI Agents vs. Agentic AI: A Conceptual Taxonomy" | arXiv 2025 | https://arxiv.org/abs/2505.10468 | 0.75 / Tier 0
- **S-33** | Kwa et al. | "Measuring AI Ability to Complete Long Tasks" | arXiv 2025 (METR) | https://arxiv.org/abs/2503.14499 | 0.8 / Tier 0 / reproducible
- **S-34** | Mei et al. | "A Survey of Context Engineering for LLMs" | arXiv 2025 | https://arxiv.org/abs/2507.13334 | 0.75 / Tier 0
- **S-35** | (HIT) | "A Survey on LLM-based Multi-Agent System" | arXiv 2025 | https://arxiv.org/abs/2412.17481 | 0.75 / Tier 0
- **S-36** | Erdogan et al. | "TinyAgent: Function Calling at the Edge" | arXiv 2024 | https://arxiv.org/abs/2409.00608 | 0.75 / Tier 0 / reproducible
- **S-38** | Zhang et al. | "A Survey on the Memory Mechanism of LLM based Agents" | arXiv 2024 | https://arxiv.org/abs/2404.13501 | 0.75 / Tier 0

### 8-3. 기업 Research-grade
- **S-06** | Anthropic | "Building Effective AI Agents" | 2024-12 | https://www.anthropic.com/engineering/building-effective-agents | 0.85 / Tier 0
- **S-07** | Anthropic | "How we built our multi-agent research system" | 2025-06 | https://www.anthropic.com/engineering/multi-agent-research-system | 0.85 / Tier 0
- **S-08** | Anthropic | "Effective context engineering for AI agents" | 2025-09 | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | 0.8 / Tier 0
- **S-23** | Anthropic | "Introducing computer use, Claude 3.5 Sonnet/Haiku" | 2024-10 | https://www.anthropic.com/news/3-5-models-and-computer-use | 0.82 / Tier 0
- **S-30** | Stanford HAI | "The 2026 AI Index Report" | 2026 | https://hai.stanford.edu/ai-index/2026-ai-index-report | 0.88 / Tier 0
- **S-31** | OpenAI | "Practices for Governing Agentic AI Systems" | 2023-12 | https://openai.com/index/practices-for-governing-agentic-ai-systems/ | 0.78 / Tier 0
- **S-32** | Google DeepMind | "Taking a responsible path to AGI" | 2025-04 | https://deepmind.google/blog/taking-a-responsible-path-to-agi/ | 0.8 / Tier 0
- **S-37** | OpenAI | "Learning to Reason with LLMs (o1)" | 2024-09 | https://openai.com/index/learning-to-reason-with-llms/ | 0.78 / Tier 0
- **S-22** | OpenAI | "Why we no longer evaluate SWE-bench Verified" | 2025 | https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/ | 0.75 / Tier 0
- **S-24** | NIST | "Adversarial ML: Taxonomy and Terminology (AI 100-2e2025)" | 2025-03 | https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf | 0.9 / Tier 0
- **S-27** | NVIDIA (Belcak et al.) | "Small Language Models are the Future of Agentic AI" | arXiv 2025 | https://arxiv.org/abs/2506.02153 | 0.8 / Tier 0

### 8-4. 기업 Engineering-grade
- **S-12** | LangChain | "LangGraph (official repo)" | 2025 | https://github.com/langchain-ai/langgraph | 0.75 / Tier 0 / reproducible
- **S-13** | OpenAI | "OpenAI Agents SDK (docs)" | 2025 | https://developers.openai.com/api/docs/guides/agents | 0.75 / Tier 0 / reproducible
- **S-14** | Google | "Agent Development Kit (ADK) Python" | 2025-04 | https://github.com/google/adk-python | 0.75 / Tier 0 / reproducible
- **S-15** | Anthropic | "Introducing the Model Context Protocol" | 2024-11 | https://www.anthropic.com/news/model-context-protocol | 0.8 / Tier 0
- **S-16** | MCP Project | "Model Context Protocol Specification" | 2025-11 | https://github.com/modelcontextprotocol/modelcontextprotocol | 0.8 / Tier 0 / reproducible
- **S-17** | a2aproject | "A2A Protocol Specification" | 2025-06 | https://github.com/a2aproject/A2A | 0.78 / Tier 0 / reproducible
- **S-21** | Jimenez et al. | "SWE-bench (official repo)" | 2024 | https://github.com/swe-bench/SWE-bench | 0.82 / Tier 0 / reproducible

### 8-5. 보조 자료
- (없음 — 전 출처 Tier 0 1차 자료)

### 8-6. 코드·체크포인트·데이터셋
- https://github.com/langchain-ai/langgraph
- https://github.com/google/adk-python
- https://github.com/modelcontextprotocol/modelcontextprotocol
- https://github.com/a2aproject/A2A
- https://github.com/swe-bench/SWE-bench

---

## 9. Appendix

### 9-1. Methodology
- 검색 키워드: Agentic AI, LLM agents, tool use, function calling, multi-agent, agent memory, MCP, A2A, agentic RL, agent benchmarks
- 검색 시각: 2026-08-13
- 도구: arXiv + WebSearch + WebFetch
- 검증 절차: tech-source-credibility v1.1 프레임워크
- 종합 절차: tech-critical-synthesis v1.1 6단계

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 38 | 100% |
| Tier 1 | 0 | 0% |
| Tier 2 | 0 | 0% |
| Tier 3 | 0 | 0% |
| Reproducible | 18 | 47% |
| Peer-reviewed | 7 | 18% |
| Market-signal (기술·시장 분리) | 0 | 0% |

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| LLM | Large Language Model | 대형 언어 모델 |
| CoT | Chain-of-Thought | 사고 사슬(단계적 추론) |
| ToT | Tree of Thoughts | 사고 트리(탐색형 추론) |
| ReAct | Reasoning + Acting | 추론과 행동을 교차하는 루프 |
| RAG | Retrieval-Augmented Generation | 검색 증강 생성 |
| MCP | Model Context Protocol | 모델-도구 연결 오픈 표준 |
| A2A | Agent2Agent | 에이전트 간 통신 프로토콜 |
| RL | Reinforcement Learning | 강화 학습 |
| SLM | Small Language Model | 소형 언어 모델 |
| HITL | Human-in-the-Loop | 사람 개입 검수 |
| JIT | Just-in-Time | 필요 시점 인출 |
| GUI | Graphical User Interface | 그래픽 사용자 인터페이스 |
| ACI | Agent-Computer Interface | 에이전트-컴퓨터 인터페이스 |
| SOTA | State-of-the-Art | 최고 성능 |
| pass@k / pass^k | — | k회 중 1회 성공 / k회 모두 성공 |
| IRL | Implementation Readiness Level | 구현 성숙도 1~9 |
| LSP | Language Server Protocol | 언어 서버 프로토콜 |
| JSON-RPC | JSON Remote Procedure Call | JSON 기반 원격 호출 규약 |
| ASR | Attack Success Rate | 공격 성공률 |

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-08-13*

<!-- nav-start -->
---

← [이전 2026-08-09](<20260809-AI-기술리서치-graph-engineering-에이전트-오케스트레이션>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-08-28](<20260828-AI-기술리서치-claude-managed-agents-멀티채널-메신저-연동-아키텍처-vercel-chat>) →
<!-- nav-end -->
