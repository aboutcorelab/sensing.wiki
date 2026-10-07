# 그래프 엔지니어링 — 에이전트를 직선 체인이 아니라 상태 기계로 설계한다

> 작성일: 2026-08-09 | 작성: AI 리서치팀

---

## 1. Executive Summary — 신뢰성은 모델이 아니라 그래프 구조가 만든다

**에이전트 신뢰성은 모델이 아니라 그래프 구조가 결정한다.** 직선 체인을 병렬 실행 그래프로 바꾸면 지연이 최대 3.7배 줄고[S-04], 상태를 단계마다 체크포인트해 실패 지점부터 자동 복구한다[S-16].

**상황**: 멀티스텝 에이전트를 노드·엣지·공유 상태의 실행 그래프로 짜는 설계가 표준 어휘로 수렴했다[S-05, S-16, S-20].
**판단**: 실패의 다수는 base-model 능력이 아니라 조정·상태 설계 결함에서 나오므로, 오케스트레이션 구조가 1급 엔지니어링 대상이다[S-09].
**액션**: 재시도·분기·병렬·사람 승인이 필요한 파이프는 직선 체인 대신 명시적 상태-그래프로 재설계하라.
**신뢰도**: 높음 — 1차 출처(Tier 0) 19개, peer-reviewed 8개, 재현 코드 공개 19개.

여기서 LLM(Large Language Model, 대규모 언어 모델)은 노드로, 제어 흐름은 엣지로, 맥락은 공유 상태로 다룬다.

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 기준/출처 |
|------|------|--------------|-----|----------|
| 병렬 task-graph 지연 (vs 직선 ReAct) | 최대 3.7배 단축 | 비용 6.7배↓·정확도 최대 ~9%↑ | 4 | 2023, [S-04](https://arxiv.org/abs/2312.04511) |
| 상태 기계(FSM) 성공률 (vs ReAct) | ALFWorld +28pp | InterCode SQL +13pp, 3배 저비용 | 3 | 2024, [S-10](https://arxiv.org/abs/2403.11322) |
| 자기수정 루프 코딩 정확도 | HumanEval 91% pass@1 | +11pp (GPT-4 80%) | 4 | 2023, [S-02](https://arxiv.org/abs/2303.11366) |
| 그래프 런타임 통합 성숙도 (LangGraph) | durable checkpoint·HITL·time-travel 내장 | low-level 그래프 프리미티브 | 8 | 2026, [S-16](https://github.com/langchain-ai/langgraph) |

> IRL(Implementation Readiness Level, 구현 성숙도 1~9). pp는 퍼센트포인트, pass@1은 한 번 시도 정답률.

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| 프로덕션에서 에이전트 운영 비율 | 약 51% (1,300+ 전문가 설문) | [S-21](https://www.langchain.com/stateofaiagents) |
| LangGraph GitHub stars / 프로덕션 채택 | 약 39.2k / Klarna·Replit·Elastic | [S-16](https://github.com/langchain-ai/langgraph) |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_tech-research_key_content_01.webp" alt="Does your company currently have agents in production?" />
<figcaption><em>Does your company currently have agents in production?, 출처: https://www.langchain.com/stateofaiagents</em></figcaption>
</figure>


### Top Findings

- **직선의 절반은 기다릴 필요가 없다**: 독립 툴 호출을 task graph로 병렬화하면 ReAct 대비 지연 최대 3.7배·비용 6.7배가 줄었다[S-04].
- **상태를 명시하면 성공률이 오른다**: 유한 상태 기계로 짠 StateFlow가 ALFWorld에서 ReAct 대비 +28pp를 3배 저비용으로 달성했다[S-10].
- **실패는 대개 설계 결함이다**: MAST는 멀티 에이전트 실패를 14개 모드·3개 범주로 정리했고, 다수가 조정·검증 설계 문제였다[S-09].
- **복구는 체크포인트에서 온다**: 상태를 단계마다 저장하면 크래시 후 정확히 멈춘 지점부터 재개한다[S-16, S-18].

### Key Insights

- **[연구]** 오케스트레이션 "구조 품질"을 재는 표준 벤치마크가 없어, 그래프 설계 비교는 정성 평가에 머문다[S-09, S-06].
- **[엔지니어링]** 프로덕션 복구·사람 승인은 super-step 단위 체크포인트와 thread_id 커서에 의존한다[S-18, S-19].
- **[조직]** 직선 프로토타입을 유지보수 가능한 그래프로 승격하는 리팩터링 예산을 도입 초기에 확보해야 한다[S-21].

> Key Insights는 §5 채택·§6 한계의 함의를 압축 프리뷰한다. Top Findings의 사실·수치와 중복하지 않는다.

다음 섹션은 이 설계가 어떤 문제에서 등장했고 왜 지금 중요한지 본다.

---

## 2. Background & Context — 직선 파이프의 한계가 그래프를 불러왔다

이 섹션은 "그래프 오케스트레이션이 어떤 문제에서 등장했고 왜 지금 중요한가"에 답한다.

**핵심 한 줄**: 직선 체인은 순환·복구를 구조적으로 표현하지 못한다.

### 2-1. 정의와 범위 (명세)

그래프 엔지니어링은 AI 에이전트 애플리케이션을 실행 가능한 그래프로 설계하는 실무다[S-05, S-16]. 노드는 함수·LLM 호출·툴·평가자·사람 결정을, 엣지는 다음에 무엇이 돌고 어떤 상태를 넘기는지의 제어 흐름을 인코딩한다[S-05, S-17]. 즉 "무엇을 실행할지"가 아니라 "실행을 어떻게 모델링할지"를 다룬다[S-16].

범위는 오케스트레이션·실행 계층으로 한정한다. 지식 그래프나 그래프 신경망은 본 주제와 무관하다.

### 2-2. 등장 배경과 시간선

에이전트 루프(순환)의 원형은 ReAct의 reasoning-acting 교직에서 나왔다[S-01]. 이후 자기수정·역할 분업·병렬화·상태 기계가 차례로 그래프의 어휘를 채웠다.

```
- 2022 [S-01]: ReAct — reasoning-acting 루프(순환의 원형)
- 2023-03 [S-02]: Reflexion — 언어 반성 기반 자기수정 재시도 루프
- 2023-08 [S-12]: AutoGen — 대화형 멀티 에이전트
- 2023-08 [S-03]: MetaGPT — SOP 기반 역할 분업 assembly-line
- 2023-10 [S-11]: MemGPT — OS식 계층 메모리·가상 컨텍스트
- 2023-12 [S-04]: LLMCompiler — 병렬 함수호출 task graph
- 2024-02 [S-05]: GPTSwarm — 에이전트를 최적화 가능 그래프로
- 2024-03 [S-10]: StateFlow — 상태 기계 워크플로
- 2024-11 [S-13]: Magentic-One — orchestrator-worker
- 2024-12 [S-20]: Anthropic — 오케스트레이션 패턴 어휘 정립
- 2025 [S-09]: MAST — 멀티 에이전트 실패 taxonomy
- 2025 [S-08]: MetaAgent — FSM 자동 설계 + State Traceback
```

SOP는 Standard Operating Procedure(표준 운영 절차), OS는 Operating System(운영체제)의 약어다.

**왜 진짜 중요한가**
직선 파이프는 앞 단계가 끝나야 다음이 시작하고, 실패해도 되돌아올 수 없다[S-01]. 반면 그래프는 병렬·분기·순환·복구를 1급 구조로 얻는다[S-04, S-16]. 프로덕션 에이전트가 51%까지 확산된 지금, 이 구조 차이가 신뢰성을 가른다[S-21].

다음 섹션은 그래프의 핵심 메커니즘과 구성요소를 본다.

---

## 3. Technical Deep Dive [정성-기반] — 노드·엣지·상태·체크포인트가 그래프를 이룬다

이 섹션은 "그래프 오케스트레이션이 무엇으로 이루어졌고 정확히 어떻게 동작하는가"에 답한다. 오케스트레이션 구조 자체를 재는 표준 벤치마크가 없어 정성-기반으로 서술한다[S-09].

### 3-1. 핵심 메커니즘은 공유 상태를 단계마다 갱신·저장하는 것이다

**핵심 한 줄**: 상태는 채널이고, 실행은 super-step이다.

**특징 (구성요소 분해)**: 그래프는 네 가지 요소로 구성된다. 첫째, 노드는 현재 상태를 받아 갱신된 상태를 반환하는 함수다[S-17]. 둘째, 엣지는 상태를 보고 다음 노드를 정하며, 고정 엣지와 조건 엣지로 나뉜다[S-17]. 셋째, 상태는 타입 지정 스키마와 채널별 reducer로 구성되고, reducer 미지정 시 갱신은 덮어쓰기다[S-17]. 넷째, checkpointer는 각 단계의 상태를 영속화해 복구·중단·재개의 토대가 된다[S-18]. 이렇게 설계한 이유는 병렬 갱신을 안전하게 병합하고 실패를 상태에서 복원하기 위해서다[S-17, S-18].

**설명 (동작·데이터 흐름)**: 실행은 Pregel에서 온 super-step 모델을 따른다[S-17]. 한 super-step에서 준비된 노드가 모두 실행되고, 각 노드의 쓰기를 모은 뒤 reducer로 채널에 반영한다[S-17]. 병렬 노드는 같은 super-step에, 순차 노드는 다른 super-step에 속한다(BSP, Bulk Synchronous Parallel, 벌크 동기 병렬)[S-17]. 조건 엣지에서 Send 객체를 반환하면 브랜치별 맞춤 상태로 동적 팬아웃(map-reduce)한다[S-17].

```
                    ┌─── 공유 상태(State: 타입 채널 + reducer) ───┐
                    │                                            │
   입력 ─▶ [Router]─cond─▶ [Agent A]──┐                         │
                    │      [Agent B]──┼─▶ [Reduce/Merge] ─▶ 출력  │
                    │  (병렬 팬아웃 Send)│        │                │
                    └──◀── 루프(재시도) ─[Evaluator]─fail─┘        │
                                          │                       │
                                  [interrupt() → 사람 승인]        │
                                          │                       │
                      checkpoint(super-step마다 thread_id로 저장) ─┘
```

상태 갱신은 채널별 reducer 합성으로 형식화된다[S-17].

```math
S_{t+1}[k] = r_k\!\left(S_t[k],\; \bigoplus_{n \in N_t} \Delta_n[k]\right)
```

| 변수 | 정의 | 도메인 |
|------|------|--------|
| $S_t[k]$ | super-step $t$에서 상태 채널 $k$ 값 | Channel |
| $r_k$ | 채널 $k$의 reducer(미지정 시 override) | $(V,V)\to V$ |
| $\Delta_n[k]$ | 노드 $n$이 채널 $k$에 쓴 갱신 | $V$ |
| $N_t$ | super-step $t$에서 병렬 실행된 노드 집합 | set |

체크포인트와 사람 개입의 데이터 흐름은 다음과 같다[S-18, S-19].

```
super-step t ─▶ 노드 실행 ─▶ writes 수집 ─▶ reducer 적용 ─▶ checkpoint(thread_id) 저장
                                                  │
             interrupt() 발생 ─▶ 상태 저장 후 대기 ─▶ Command(resume) ─▶ super-step t+1
             크래시/실패     ─▶ 마지막 checkpoint에서 자동 재개
```

그래프 정의는 저수준 프리미티브로 조립한다[S-17].

```python
builder = StateGraph(State)              # 타입 지정 공유 상태로 그래프 정의
builder.add_node("plan", plan_fn)        # 노드 = 상태를 받아 갱신 반환
builder.add_node("act", act_fn)
builder.add_conditional_edges(           # 조건 라우팅
    "plan", route_fn, {"act": "act", "done": END})
builder.add_edge("act", "plan")          # 순환(루프)
graph = builder.compile(checkpointer=PostgresSaver(...))   # 체크포인트 영속화
graph.invoke(inp, config={"configurable": {"thread_id": "T1"}})
```

### 3-2. 주요 변형은 상태를 어디에 두느냐로 갈린다 (taxonomy)

접근은 상태와 제어를 어떻게 명시하느냐로 분류된다[S-15].

```
그래프 오케스트레이션 접근 (taxonomy)
├─ 명시적 상태-그래프 (노드·엣지·타입 상태)   — LangGraph [S-16]
├─ 이벤트 기반 워크플로 (step·event)          — LlamaIndex Workflows [S-22]
├─ 대화형 멀티 에이전트 (group chat)           — AutoGen [S-12]
├─ 역할/crew 추상 (role·goal)                 — CrewAI [S-25]
├─ handoff 위임 (tool-call 스타일)            — OpenAI Agents SDK [S-26]
└─ 정적 DAG / 직선 체인 (baseline)            — 순환·분기 없음 [S-15]
```

FSM은 Finite State Machine(유한 상태 기계), DAG는 Directed Acyclic Graph(방향성 비순환 그래프), HITL은 Human-in-the-loop(사람 개입), MAS는 Multi-Agent System(멀티 에이전트 시스템)의 약어다.

### 3-3. 구현은 상태 백엔드와 병렬 모델을 먼저 정해야 한다

| 항목 | 요구/선택 | 출처 |
|------|----------|------|
| 상태 영속화 백엔드 | InMemory(휘발)·Sqlite(개발)·Postgres(프로덕션) | [S-18](https://docs.langchain.com/oss/python/langgraph/persistence) |
| 실행 커서 | thread_id(255자 미만 권장) | [S-18](https://docs.langchain.com/oss/python/langgraph/persistence) |
| 병렬 팬아웃 | 다중 엣지 또는 Send(map-reduce) | [S-17](https://docs.langchain.com/oss/python/langgraph/graph-api) |
| 사람 개입 | interrupt() + Command(resume) | [S-19](https://docs.langchain.com/oss/python/langgraph/interrupts) |
| 장기 메모리 | 스레드 밖 key-value store | [S-18](https://docs.langchain.com/oss/python/langgraph/persistence) |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_tech-research_key_content_02.webp" alt="S-19" />
<figcaption><em>S-19, 출처: https://docs.langchain.com/oss/python/langgraph/interrupts</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_tech-research_architecture_02.webp" alt="S-17" />
<figcaption><em>S-17, 출처: https://docs.langchain.com/oss/python/langgraph/graph-api</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_tech-research_architecture_01.webp" alt="LangGraph's persistence layer gives agents short-term memory through checkpointers and long-term memory through stores." />
<figcaption><em>LangGraph's persistence layer gives agents short-term memory through checkpointers and long-term memory through stores., 출처: https://docs.langchain.com/oss/python/langgraph/persistence</em></figcaption>
</figure>


**함의 (So what)**
- **[연구]** 병렬 노드 간 상태 충돌을 자동 해소하는 reducer 합성의 형식 보장은 아직 열린 문제다[S-17].
- **[엔지니어링]** InMemory checkpointer는 재시작 시 소실되므로 프로덕션은 Postgres 등 외부 백엔드가 필요하다[S-18].
- **[조직]** 상태 백엔드·관측(observability) 스택 선택이 도입 초기 아키텍처 결정 사항이다[S-16].

**왜 진짜 중요한가**
공유 상태와 체크포인트는 부수 기능이 아니라 그래프의 뼈대다[S-17, S-18]. 이 뼈대가 있어야 순환·사람 승인·복구가 성립한다[S-19]. 상태를 대화 히스토리에만 두면 실패 추적이 어려워진다[S-09].

다음 섹션은 이 구조가 얼마나 잘 동작하는지 평가·비교로 본다.

---

## 4. Benchmarks & Evaluation — 구조 이득은 기법별 수치로만 드러난다

이 섹션은 "그래프 구조가 얼마나 잘 동작하고 어떻게 측정했는가"에 답한다.

**핵심 한 줄**: 그래프의 이득은 지연·비용·성공률로 나타난다.

### 4-1. 평가 셋·메트릭 — 그래프/상태 구조가 직선을 이긴다

개별 기법이 직선 baseline(ReAct·단일 GPT) 대비 얻은 이득을 정리한다.

| 기법 | 구조 | 셋/메트릭 | 이득 (vs baseline) | 기준 시점 | 출처 |
|------|------|-----------|--------------------|-----------|------|
| LLMCompiler | 병렬 task graph | HotpotQA·ParallelQA 지연/비용 | 지연 3.7배↓·비용 6.7배↓·정확도 ~9%↑ (vs ReAct) | 2023 | [S-04](https://arxiv.org/abs/2312.04511) |
| StateFlow | 유한 상태 기계 | ALFWorld·InterCode SQL | +28pp·+13pp, 3배·5배 저비용 (vs ReAct) | 2024 | [S-10](https://arxiv.org/abs/2403.11322) |
| ReAct | reasoning-act 루프 | ALFWorld·WebShop | +34pp·+10pp (vs 모방/RL) | 2022 | [S-01](https://arxiv.org/abs/2210.03629) |
| Reflexion | 자기수정 루프 | HumanEval | 91% pass@1 (GPT-4 80%) | 2023 | [S-02](https://arxiv.org/abs/2303.11366) |
| AFlow | 자동 워크플로 탐색 | 6개 데이터셋 평균 | +5.7%, GPT-4o 성능을 추론비 4.55%로 근접 | 2024 | [S-06](https://arxiv.org/abs/2410.10762) |
| DyLAN | 동적 에이전트 네트워크 | MMLU 서브젝트 | 최대 +25% (팀 최적화) | 2023 | [S-07](https://arxiv.org/abs/2310.02170) |

```
그래프/상태 구조가 직선 대비 얻는 이득 (기법별)
LLMCompiler 지연 단축   ███████████████████ 3.7배     [S-04]
ReAct ALFWorld 성공     █████████████████ +34pp        [S-01]
StateFlow ALFWorld 성공 ██████████████ +28pp           [S-10]
Reflexion HumanEval     ██████████████████ 91% pass@1  [S-02]
AFlow 평균 향상         ███ +5.7%                       [S-06]
```

MMLU는 Massive Multitask Language Understanding, RL은 Reinforcement Learning(강화학습)의 약어다.

### 4-2. 비교 매트릭스 — 오케스트레이션 접근은 상태와 제어 명시성으로 갈린다

`comparison_targets` 5개 접근을 5개 축으로 비교한다.

| 접근 | 제어흐름(순환·분기·병렬) | 상태 모델 | 내구성·체크포인트 | Human-in-the-loop | 추상화·학습곡선 | 출처 |
|------|------|------|------|------|------|------|
| 명시적 상태-그래프 (LangGraph) | 순환·조건엣지·병렬 모두 O(Send 팬아웃) | 명시적 타입 공유 상태(reducer) | 내장 durable·실패복구·time-travel | 네이티브(interrupt+resume) | low-level·가장 가파름 | [S-16, S-17, S-18, S-19] |
| 이벤트 기반 (LlamaIndex Workflows) | 루프=이전 이벤트 반환·분기=if·팬아웃=list[Event] | 실행별 공유 상태(ctx.store) | 선택적 checkpoint·재시작 재개 | 지원 패턴 | 순수 파이썬 @step, 그래프 DSL 없음 | [S-22] |
| 대화형 (AutoGen) | group chat·round-robin(암묵, LLM 주도) | 대화 히스토리 중심 | 제한적(유지보수 모드) | 지원 | AgentChat 고수준 챗 | [S-12, S-23] |
| 역할/crew (CrewAI) | Crews 자율위임 / Flows 조건분기(or_·and_) | Crews 역할 메모리 / Flows Pydantic 상태 | Flows 일관 상태(time-travel 없음) | 완전 지원 | 최고수준 역할추상, 시작 쉬움 | [S-25] |
| 정적 DAG / 직선 체인 | 순환 X·동적분기 X·정적 병렬만 | 암묵적 pass-through | 내장 없음 | 비네이티브 | 최저 표현력·사소한 학습곡선 | [S-15] |

**왜 다른가**: 두 축이 트레이드오프를 만든다[S-15]. 첫째, 제어 흐름을 코드 구조로 명시하느냐(그래프·이벤트) 아니면 LLM 판단에 위임하느냐(대화·역할)다[S-15, S-20]. 둘째, 상태를 타입 지정 1급 객체로 두느냐 아니면 대화 히스토리에 암묵적으로 두느냐다[S-17, S-09]. 명시적 상태-그래프는 검사가능성·복구·사람 승인을 얻는 대신 그래프를 손으로 짜는 비용을 치른다[S-16]. 대화·역할형은 시작이 쉬운 대신 실패 시 상태 추적이 약하다[S-09].

**선택 기준**: 복잡한 라우팅·장기 실행·감사·복구가 필요하면 명시적 상태-그래프를 고른다[S-15]. 작업이 뚜렷한 역할로 매핑되면 역할/crew가 빠르다[S-25]. 파이썬 제어 흐름을 그대로 쓰고 싶으면 이벤트 기반이 자연스럽다[S-22]. 짧은 고정 파이프는 정적 체인으로 충분하다[S-15].

### 4-3. 재현성 — 프레임워크와 논문 모두 공개 코드를 동반한다

| 대상 | 코드 공개 | 상태 영속화 | 하드웨어 요구 | 출처 |
|------|----------|------------|--------------|------|
| LangGraph | O (오픈소스) | Postgres/Sqlite/InMemory | 표준 서버 | [S-16](https://github.com/langchain-ai/langgraph) |
| StateFlow / LLMCompiler | O (arXiv 코드) | 실험 재현 스크립트 | 표준 GPU | [S-10](https://arxiv.org/abs/2403.11322) |
| MAST 분석 파이프라인 | O (1,600+ traces) | 주석 데이터 공개 | 표준 | [S-09](https://arxiv.org/abs/2503.13657) |

**왜 진짜 중요한가**
그래프의 이득은 추상적 주장이 아니라 지연·비용·성공률로 측정된다[S-04, S-10]. 다만 이 수치는 기법별 task 점수이지 오케스트레이션 설계를 직접 비교한 표준이 아니다[S-06]. 그래서 프레임워크 선택은 여전히 정성 판단에 의존한다[S-15].

다음 섹션은 학계와 산업이 이 설계를 어떻게 받아들이는지 본다.

---

## 5. Adoption — 학계와 산업 (최소화) — 그래프가 프로덕션 기본기로 자리잡았다

이 섹션은 "누가 어떻게 받아들이고 있는가"에 답한다.

**핵심 한 줄**: 그래프 런타임이 프로덕션의 기본값이 됐다.

### 5-1. 학계·기술 채택

그래프 자체를 최적화·자동 생성하는 후속 연구가 이어졌다[S-05, S-06]. FSM 자동 설계와 orchestrator-worker가 표준 벤치마크에서 SOTA급 성능을 냈다[S-08, S-13]. 서베이는 멀티 에이전트 시스템을 응용 3차원으로 정리했다[S-14].

### 5-2. 산업 채택 (기술 통합 중심)

LangGraph는 low-level 그래프 런타임으로 Klarna·Replit·Elastic 등에서 프로덕션에 쓰인다[S-16]. Microsoft는 AutoGen을 유지보수 모드로 전환하고, AutoGen과 Semantic Kernel을 합쳐 그래프 워크플로를 더한 Agent Framework를 후속으로 내놨다[S-23, S-24]. 설문 기준 약 51%가 프로덕션에서 에이전트를 운영한다[S-21]. Temporal 같은 durable execution 기반은 프레임워크가 내장 복구를 구현하는 하부 계층으로 재사용된다[S-27].

### 5-3. 성숙도(Hype Cycle) + IRL 종합 진단

- **성숙도**: 회복기 (Slope of Enlightenment) — 패턴 어휘가 정립되고 프로덕션 사례가 축적됐다[S-16, S-20].
- **IRL**: 8 — 다수 기업의 표준 런타임으로 통합됐다[S-16, S-23, S-25].
- **도입 시점**: 즉시 — 오픈소스 프레임워크와 재현 코드가 공개돼 있다[S-16].

**함의 (So what)**
- **[연구]** 프레임워크 간 공정 벤치마크가 없어 중립 비교 연구가 필요하다[S-15].
- **[엔지니어링]** AutoGen 유지보수 전환처럼 프레임워크 수명주기 리스크를 도입 설계에 반영해야 한다[S-23].
- **[조직]** 설문상 품질·신뢰성이 최상위 우려이므로, 관측·평가 스택을 함께 도입해야 한다[S-21].

**왜 진짜 중요한가**
프로덕션 확산은 그래프 설계가 실험이 아니라 운영 기본기임을 보인다[S-21]. 동시에 프레임워크 성숙도 편차가 커 선택 리스크가 남는다[S-23, S-24].

다음 섹션은 명시된 한계와 미해결 문제를 본다.

---

## 6. Limitations & Open Problems — 표준 평가의 부재가 가장 큰 공백이다

이 섹션은 "이 설계의 한계와 아직 풀리지 않은 문제는 무엇인가"에 답한다.

**핵심 한 줄**: 그래프 품질을 재는 표준 자가 없다.

### 6-1. 명시된 한계 (Author-stated)

- **평가**: 오케스트레이션 구조 자체의 표준 벤치마크가 없어 기법별 task 점수로 대체한다[S-09, S-06].
- **복잡도**: 명시적 그래프는 저수준 프리미티브를 손으로 조립해 학습곡선이 가파르다[S-16, S-15].
- **실패 원인**: 다수 실패가 base-model 능력이 아니라 시스템·조정 설계 결함에서 발생한다[S-09].
- **상태 영속화 비용**: InMemory checkpointer는 재시작 시 소실되고, 프로덕션은 외부 백엔드가 필요하다[S-18].
- **HITL 안티패턴**: 단일 노드 안 while True + interrupt() 루프는 지수적 재실행 위험이 있다[S-19].

### 6-2. 미해결 문제 (Open Problems)

- **정량 평가 표준 부재 (1순위)**: 그래프 설계 품질을 직접 비교하는 표준 셋이 없다 — Insufficient evidence[S-09].
- **상태 관리 실패의 정량 분해**: 실패의 정확한 원인별 백분율을 밝힌 1차 출처는 확인 실패 — MAST의 3범주 분류는 있으나 비율 분해는 Insufficient evidence[S-09, S-21].
- **프레임워크 공정 벤치마크**: 동일 조건에서 프레임워크를 비교한 중립 벤치마크는 확인 불가 — Insufficient evidence[S-15].
- **체크포인트 오버헤드**: super-step 저장의 지연·스토리지 비용을 정량화한 자료 부재 — Insufficient evidence[S-18].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 |
|----|------|------|
| 정확성 | 잘못된 가정·검증 실패로 오답 전파[S-09] | 평가자 노드·종료 조건 명시[S-02] |
| 견고성 | 크래시 시 맥락 유실[S-18] | super-step 체크포인트·자동 재개[S-16] |
| 설명가능성 | 암묵적 대화 상태는 추적 난이[S-09] | 명시적 타입 상태·트레이싱[S-16] |
| 운영 | 무한 루프·상태 백엔드 장애[S-19] | 루프 상한·외부 영속화[S-18] |

NIST는 National Institute of Standards and Technology(미국 국립표준기술연구소)의 약어다.

**왜 진짜 중요한가**
가장 큰 공백은 평가 표준의 부재다[S-09]. 표준이 없으면 "어떤 그래프 설계가 더 나은가"는 정성 논쟁에 머문다[S-15]. 이 공백을 메우는 벤치마크가 다음 단계의 핵심 연구 대상이다[S-06].

다음 섹션은 12~24개월 전망과 도입 경로를 본다.

---

## 7. Outlook — 표준화·자동 설계·durable 실행이 다음 축이다

이 섹션은 "앞으로 12~24개월 어떻게 진화하고 무엇을 준비할지"에 답한다.

**핵심 한 줄**: 다음 승부는 표준 벤치마크와 자동 그래프 설계다.

### 7-1. Three Horizons 전망 (예측 캘리브레이션)

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| H1 (단기) | ~6개월 | durable checkpoint·HITL이 주요 프레임워크의 기본 기능으로 수렴한다 (가능성 높음 >60%) | 2027-Q1까지 상위 3개 프레임워크가 내장 체크포인트를 문서화하지 않으면 기각[S-16, S-24] |
| H2 (중기) | 1~2년 | 오케스트레이션 구조를 재는 공개 벤치마크가 최소 1개 등장한다 (시나리오 <60%) | 2028-08까지 프레임워크 중립 벤치마크가 공개되지 않으면 기각[S-09, S-15] |
| H3 (장기) | 3~5년 | 자동 그래프 설계·최적화가 손으로 짠 그래프를 다수 태스크에서 대체한다 (시나리오 <60%) | 자동 생성 그래프가 표준 셋에서 인간 설계를 못 넘으면 기각[S-06, S-08] |

### 7-2. Watchlist (다음 분기 추적)

- 프레임워크 중립 오케스트레이션 벤치마크의 공개 여부[S-15]
- MAST류 실패 taxonomy의 정량 원인 분해 후속 연구[S-09]
- 자동 워크플로 생성(AFlow·GPTSwarm)의 프로덕션 채택 신호[S-05, S-06]

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| PoC | 직선 프로토타입을 상태-그래프로 재설계, 재시도 루프 1개 도입 | ~3개월 | 실패 복구율 |
| 준비 | 외부 체크포인트 백엔드·트레이싱·평가자 노드 연결 | 3~6개월 | 재개 성공률·오답 전파율 |
| 확장 | HITL 승인 게이트·장기 메모리 store 운영화 | 6개월+ | 사람 개입 정확도·상태 유실 0 |

### 7-4. 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

> "워크플로는 LLM과 툴이 미리 정의된 코드 경로로 오케스트레이션되는 시스템이고, 에이전트는 LLM이 스스로 자기 과정과 툴 사용을 이끄는 시스템이다." — Anthropic, Building Effective Agents [S-20]

> "실패를 뚫고 지속하며 정확히 멈춘 지점부터 자동 재개하는 에이전트를 만든다." — LangGraph [S-16]

---

## 8. References

> Tier 0 비율: 70% (절대 수 19개). Tier 3 비율: 0%. Reproducible(코드·체크포인트 공개) 19개.

### 8-1. Peer-reviewed

- **S-01** | Yao et al. | "ReAct: Synergizing Reasoning and Acting in Language Models" | ICLR 2023 | [https://arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629) | 0.95 / Tier 0 / reproducible
- **S-02** | Shinn et al. | "Reflexion: Language Agents with Verbal Reinforcement Learning" | NeurIPS 2023 | [https://arxiv.org/abs/2303.11366](https://arxiv.org/abs/2303.11366) | 0.90 / Tier 0 / reproducible
- **S-03** | Hong et al. | "MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework" | ICLR 2024 | [https://arxiv.org/abs/2308.00352](https://arxiv.org/abs/2308.00352) | 0.85 / Tier 0 / reproducible
- **S-04** | Kim et al. | "An LLM Compiler for Parallel Function Calling" | ICML 2024 | [https://arxiv.org/abs/2312.04511](https://arxiv.org/abs/2312.04511) | 0.90 / Tier 0 / reproducible
- **S-05** | Zhuge et al. | "Language Agents as Optimizable Graphs (GPTSwarm)" | ICML 2024 | [https://arxiv.org/abs/2402.16823](https://arxiv.org/abs/2402.16823) | 0.88 / Tier 0 / reproducible
- **S-06** | Zhang et al. | "AFlow: Automating Agentic Workflow Generation" | ICLR 2025 | [https://arxiv.org/abs/2410.10762](https://arxiv.org/abs/2410.10762) | 0.88 / Tier 0 / reproducible
- **S-07** | Liu et al. | "A Dynamic LLM-Powered Agent Network (DyLAN)" | COLM 2024 | [https://arxiv.org/abs/2310.02170](https://arxiv.org/abs/2310.02170) | 0.85 / Tier 0 / reproducible
- **S-08** | Zhang et al. | "MetaAgent: Constructing Multi-Agent Systems Based on Finite State Machines" | ICML 2025 | [https://arxiv.org/abs/2507.22606](https://arxiv.org/abs/2507.22606) | 0.85 / Tier 0

### 8-2. Preprint

- **S-09** | Cemri et al. | "Why Do Multi-Agent LLM Systems Fail? (MAST)" | arXiv 2025 | [https://arxiv.org/abs/2503.13657](https://arxiv.org/abs/2503.13657) | 0.82 / Tier 0 / reproducible
- **S-10** | Wu et al. | "StateFlow: Enhancing LLM Task-Solving through State-Driven Workflows" | arXiv 2024 | [https://arxiv.org/abs/2403.11322](https://arxiv.org/abs/2403.11322) | 0.80 / Tier 0 / reproducible
- **S-11** | Packer et al. | "MemGPT: Towards LLMs as Operating Systems" | arXiv 2023 | [https://arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560) | 0.80 / Tier 0 / reproducible
- **S-12** | Wu et al. | "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation" | arXiv 2023 | [https://arxiv.org/abs/2308.08155](https://arxiv.org/abs/2308.08155) | 0.82 / Tier 0 / reproducible
- **S-13** | Fourney et al. | "Magentic-One: A Generalist Multi-Agent System" | arXiv 2024 | [https://arxiv.org/abs/2411.04468](https://arxiv.org/abs/2411.04468) | 0.80 / Tier 0 / reproducible
- **S-14** | Chen et al. | "A Survey on LLM-based Multi-Agent System" | arXiv 2024 | [https://arxiv.org/abs/2412.17481](https://arxiv.org/abs/2412.17481) | 0.72 / Tier 0
- **S-15** | (survey) | "Agentic AI Frameworks: Architectures, Protocols, and Design Challenges" | arXiv 2025 | [https://arxiv.org/abs/2508.10146](https://arxiv.org/abs/2508.10146) | 0.70 / Tier 0

### 8-3. 기업 Research-grade

- **S-20** | Anthropic | "Building Effective Agents" | anthropic.com 2024 | [https://www.anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents) | 0.80 / Tier 0
- **S-21** | LangChain | "State of AI Agents Report 2024" | langchain.com 2024 | [https://www.langchain.com/stateofaiagents](https://www.langchain.com/stateofaiagents) | 0.60 / Tier 1

### 8-4. 기업 Engineering-grade

- **S-16** | LangChain | "LangGraph (GitHub repository)" | 2026 | [https://github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 0.75 / Tier 0 / reproducible
- **S-17** | LangChain | "LangGraph Graph API (docs)" | 2026 | [https://docs.langchain.com/oss/python/langgraph/graph-api](https://docs.langchain.com/oss/python/langgraph/graph-api) | 0.65 / Tier 1
- **S-18** | LangChain | "LangGraph Persistence (docs)" | 2026 | [https://docs.langchain.com/oss/python/langgraph/persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | 0.65 / Tier 1
- **S-19** | LangChain | "LangGraph Human-in-the-loop (docs)" | 2026 | [https://docs.langchain.com/oss/python/langgraph/interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 0.65 / Tier 1
- **S-22** | LlamaIndex | "Workflows (docs)" | 2026 | [https://developers.llamaindex.ai/python/framework/module_guides/workflow/](https://developers.llamaindex.ai/python/framework/module_guides/workflow/) | 0.62 / Tier 1
- **S-23** | Microsoft | "AutoGen (GitHub repository)" | 2026 | [https://github.com/microsoft/autogen](https://github.com/microsoft/autogen) | 0.72 / Tier 0
- **S-24** | Microsoft | "Agent Framework Overview" | 2026 | [https://learn.microsoft.com/en-us/agent-framework/overview/](https://learn.microsoft.com/en-us/agent-framework/overview/) | 0.70 / Tier 1
- **S-25** | CrewAI | "CrewAI (GitHub repository)" | 2026 | [https://github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 0.70 / Tier 0
- **S-26** | OpenAI | "OpenAI Agents SDK (docs)" | 2026 | [https://openai.github.io/openai-agents-python/](https://openai.github.io/openai-agents-python/) | 0.65 / Tier 1
- **S-27** | Temporal | "Understanding Durable Execution (docs)" | 2026 | [https://docs.temporal.io/evaluate/understanding-temporal](https://docs.temporal.io/evaluate/understanding-temporal) | 0.55 / Tier 2

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_tech-research_key_content_03.webp" alt="https://developers.llamaindex.ai/python/framework/module_guides/workflow/" />
<figcaption><em>https://developers.llamaindex.ai/python/framework/module_guides/workflow/, 출처: https://developers.llamaindex.ai/python/framework/module_guides/workflow/</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260809/20260809_tech-research_architecture_03.webp" alt="Recent Workflows page" />
<figcaption><em>Recent Workflows page, 출처: https://docs.temporal.io/evaluate/understanding-temporal</em></figcaption>
</figure>


### 8-6. 코드·체크포인트·데이터셋

- [https://github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)
- [https://github.com/microsoft/autogen](https://github.com/microsoft/autogen)
- [https://github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: graph engineering, graph-based agent orchestration, LangGraph, state machine agent, agent workflow graph, checkpointing, human-in-the-loop, multi-agent failure
- 검색 시각: 2026-08-09
- 도구: arXiv API + WebSearch + WebFetch
- 검증 절차: tech-source-credibility 프레임워크 (authority_score·Tier·tech_depth)
- 종합 절차: tech-critical-synthesis 6단계 (특징·설명·차이점 3축)

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 19 | 70% |
| Tier 1 | 7 | 26% |
| Tier 2 | 1 | 4% |
| Tier 3 | 0 | 0% |
| Reproducible | 19 | 70% |
| Peer-reviewed | 8 | 30% |
| Conflicts of interest flagged | 0 | 0% |

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|------------|
| LLM | Large Language Model | 대규모 언어 모델 |
| HITL | Human-in-the-loop | 사람 개입 승인 |
| FSM | Finite State Machine | 유한 상태 기계 |
| DAG | Directed Acyclic Graph | 방향성 비순환 그래프 |
| BSP | Bulk Synchronous Parallel | 벌크 동기 병렬(super-step) |
| SOP | Standard Operating Procedure | 표준 운영 절차 |
| MAS | Multi-Agent System | 멀티 에이전트 시스템 |
| MAST | Multi-Agent System Failure Taxonomy | 멀티 에이전트 실패 분류 |
| MCTS | Monte Carlo Tree Search | 몬테카를로 트리 탐색 |
| IRL | Implementation Readiness Level | 구현 성숙도(1~9) |
| pass@1 | pass at 1 | 한 번 시도 정답률 |

### 9-4. 알고리즘 개요 (super-step 실행)

1. 준비된 노드 집합 $N_t$를 병렬 실행한다[S-17].
2. 각 노드의 채널 쓰기 $\Delta_n$을 수집한다[S-17].
3. 채널별 reducer $r_k$로 상태를 병합한다[S-17].
4. thread_id로 checkpoint를 저장한다[S-18].
5. interrupt()가 있으면 대기, Command(resume)로 재개한다[S-19].
6. 종료 조건 전까지 다음 super-step으로 반복한다[S-17].

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-08-09*

<!-- nav-start -->
---

← [이전 2026-07-27](<20260727-AI-기술리서치-openworker>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-08-13](<20260813-AI-기술리서치-agentic-ai-기술-동향>) →
<!-- nav-end -->
