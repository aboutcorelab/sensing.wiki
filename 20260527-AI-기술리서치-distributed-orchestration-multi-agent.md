# Distributed Multi-Agent Orchestration for LLM Systems — 메커니즘·평가·도입의 기술 리서치

*📅 2026-05-27*

---

## 1. Executive Summary

**Multi-agent orchestration은 orchestrator-worker 구조로 수렴했다.**

**상황**: Anthropic·OpenAI·Microsoft·LangChain·CrewAI가 모두 orchestrator-worker 또는 supervisor-subagent 패턴을 production-grade 추상화로 출시했고, MCP는 agent-tool 인터페이스의 de facto 표준이 됐다 [S-01][S-02][S-03][S-05][S-06][S-09][S-10].
**판단**: 표준 패턴은 결정됐으나 multi-agent 시스템의 production 실패율 41~86.7%와 표준 chat 대비 약 15배 token 비용은 도입 의사결정을 여전히 어렵게 한다 [S-02][S-17].
**액션**: breadth-first parallelizable task에 한정해 PoC를 시작하고, observability·structural coverage 기반 평가를 동시에 구축한다 [S-12][S-27].
**신뢰도**: 높음 — 1차 출처 19개 (Tier 0), peer-reviewed 환경에 가까운 preprint 시드 8편, 재현 코드 공개 13개 이상 [verified_sources.json stats].

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| Multi-agent 대비 single-agent 연구 task 향상폭 | +90.2 pp | (vs 단일 Claude Opus 4) | 6 | 2025-06, [S-02] |
| 표준 chat 대비 token 비용 | 약 15배 | (vs 단일 turn chat) | 6 | 2025-06, [S-02] |
| MAST 데이터셋 실행 trace | 1,600+ | (7개 framework 합산) | 5 | 2025-03, [S-17] |
| MAST 정의 failure mode 수 | 14개 | (3대 카테고리) | 5 | 2025-03, [S-17] |
| Production 실패율 범위 | 41~86.7% | (framework·task별) | 5 | 2025-03, [S-17] |
| Agent framework 누적 GitHub stars | 290,000+ | (7개 framework 합산) | 8 | 2026-05, [S-30] |
| LangGraph 1.0 production 도입 기업 (공식 인용) | 6개사 이상 | (Uber·JPM·BlackRock·Cisco·LinkedIn·Klarna) | 7 | 2025-10, [S-15] |
| MCP 공개 후 채택 대형 제공자 | 3개사 | (Anthropic·OpenAI·Google DeepMind) | 8 | 2025-11, [S-04][S-16] |

**Top Findings**:
1. orchestrator-worker가 모든 주요 framework의 공통 백본으로 자리잡았다 [S-01][S-02][S-05][S-07].
2. MCP는 1년 만에 agent-tool 통합의 산업 표준으로 자리잡았다 [S-03][S-04][S-11].
3. multi-agent의 1차 비용은 token, 1차 위험은 coordination 실패다 [S-02][S-17][S-40].
4. 평가 표준은 아직 부재하며 MultiAgentBench가 가장 유력한 후보다 [S-18][S-21][S-22].

---

## 2. Background & Context — 왜 multi-agent로 갔는가

이 섹션은 "multi-agent 패러다임이 무엇을 정의하고 왜 지금 등장했나"에 답한다.

### 2-1. 정의와 범위 (NIST 스타일 명세)

LLM 기반 multi-agent system은 다음 구성요소로 정의된다 [S-01][S-19].

- **Agent**: 명령(instructions)·모델·도구(tools)·다른 agent 호출 권한을 갖춘 실행 단위 [S-09].
- **Handoff**: 한 agent가 다른 agent로 control과 context를 명시적으로 이양하는 행위 [S-08][S-09].
- **Orchestrator (또는 Supervisor)**: query를 분해하고 specialist agent에게 위임하는 lead agent [S-02][S-07].
- **Tool/MCP server**: 외부 데이터·API를 표준 인터페이스로 노출하는 component [S-03][S-11].
- **State**: agent 간 공유 또는 격리된 작업 메모리. Graph 기반 framework는 명시적 state를 유지한다 [S-06].

본 리포트는 RPA(Robotic Process Automation, 규칙 기반 자동화)나 pre-LLM multi-agent reinforcement learning은 제외한다.

**Quotable**: **multi-agent는 control과 context를 이양하는 시스템이다.**

### 2-2. 등장 배경과 시간선

multi-agent는 단일 agent의 세 가지 제약을 우회하기 위해 등장했다.

- **Context window 제약**: 단일 agent는 전체 task context를 자기 window 안에 유지해야 한다. multi-agent는 subagent별 격리된 context로 효과적 capacity를 늘린다 [S-02].
- **단일 prompt 과부하**: 한 prompt에 모든 역할(분석·검색·검증·서술)을 욱여넣으면 성능이 저하된다. Anthropic은 5대 패턴 중 routing을 이 문제 해결책으로 명시한다 [S-01].
- **Reasoning depth 부족**: 1회 inference로 어려운 복잡 task에서 parallel sampling 또는 specialist 분담이 효과적이다 [S-23].

| 시점 | 사건 | 출처 |
|------|------|------|
| 2023-08 | AutoGen 첫 논문 — conversable agent 정의 | [S-19] |
| 2023-08 | MetaGPT — SOP 기반 software dev | [S-20] |
| 2023-08 | AgentBench — 첫 LLM-as-Agent 벤치마크 | [S-21] |
| 2023-11 | GAIA — general assistant 평가 | [S-22] |
| 2024-02 | "More Agents Is All You Need" — sampling-and-voting | [S-23] |
| 2024-10 | OpenAI Swarm — experimental handoff primitive | [S-08] |
| 2024-11 | Anthropic MCP — tool interface 표준 | [S-03] |
| 2024-12 | Anthropic 5대 패턴 정립 | [S-01] |
| 2025-01 | AutoGen v0.4 — actor model rewrite | [S-05] |
| 2025-03 | OpenAI Agents SDK — Swarm 후속 production | [S-09] |
| 2025-03 | MAST — 14개 failure mode 카탈로그 | [S-17] |
| 2025-06 | Anthropic Multi-Agent Research System 엔지니어링 글 | [S-02] |
| 2025-10 | LangGraph 1.0 production-grade | [S-15] |
| 2025-11 | MCP 공식 명세 + Code Execution 어댑테이션 | [S-04][S-11] |
| 2026-05 | "Compiling Agentic Workflows" — orchestrator 자체 비판 | [S-30] |

**왜 진짜 중요한가**: multi-agent는 2023년 학술 실험에서 시작해 2024년 framework 표준화를 거쳐 2025~2026년 production 의문(비용·실패율·평가) 단계로 진입했다 [S-15][S-17][S-30]. 이 사이클은 NASA TRL에 비유하면 IRL 4~6 구간을 통과하는 중이며, IRL 7(표준 통합)에 도달한 component는 MCP뿐이다.

다음 섹션은 framework들이 어떻게 동작하는지 메커니즘 단위로 분해한다.

---

## 3. Technical Deep Dive — Orchestrator가 메시지 흐름을 결정한다

이 섹션은 "주요 framework가 어떻게 agent를 라우팅하고 state를 공유하는가"에 답한다.

### 3-1. 핵심 메커니즘 — orchestrator-worker pattern

Anthropic의 multi-agent research system을 표준 예시로 분해한다 [S-02].

```
                    ┌──────────────────────────┐
   User Query  ───▶ │ Lead Agent (Opus 4)      │
                    │ - Decompose query        │
                    │ - Strategy planning      │
                    │ - Spawn subagents        │
                    └────────┬─────────────────┘
                             │ delegate (parallel)
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ Sub 1    │   │ Sub 2    │   │ Sub 3    │
        │ (Sonnet) │   │ (Sonnet) │   │ (Sonnet) │
        │  Tools:  │   │  Tools:  │   │  Tools:  │
        │  search  │   │  search  │   │  search  │
        │  fetch   │   │  fetch   │   │  fetch   │
        └────┬─────┘   └────┬─────┘   └────┬─────┘
             │              │              │
             └──────────────┼──────────────┘
                            │ aggregated results
                            ▼
                ┌──────────────────────────┐
                │ Lead Agent compiles      │
                │ final answer + citations │
                └──────────────────────────┘
```

이 구조의 핵심은 lead가 worker의 결과를 받아 통합한다는 점이다 [S-02]. LangGraph supervisor는 이 흐름을 명시적 StateGraph로 표현한다 — supervisor는 conditional edge로 다음에 어떤 subgraph를 호출할지 결정하고, 각 subgraph는 자기 scratchpad를 유지한다 [S-06][S-07].

**Quotable**: **lead가 분해하고 worker가 병렬로 실행한다.**

### 3-2. 주요 변형 / Taxonomy

verified source 기준 multi-agent 패턴을 4계층으로 분류한다.

| 패턴 | 정의 | 대표 구현 | 출처 |
|------|------|---------|------|
| **Prompt Chaining** | 한 LLM 출력을 다음 LLM 입력으로 직렬 전달 | LangChain 기본 | [S-01] |
| **Routing** | 입력 카테고리별 specialist 모델에 분배 | LangGraph router, OpenAI Swarm handoff | [S-01][S-08] |
| **Parallelization** | 독립 subtask를 동시 실행 후 aggregate | Anthropic Research subagent pool | [S-01][S-02] |
| **Orchestrator-Workers** | lead agent가 동적으로 subagent를 spawn·통합 | Anthropic Research, LangGraph supervisor | [S-01][S-02][S-07] |
| **Evaluator-Optimizer** | 생성 agent + 평가 agent 루프 | Multi-Paradigm Agent paper buddyMe | [S-01][S-26] |
| **Swarm (peer-to-peer)** | 명시적 supervisor 없이 agent 간 handoff | LangGraph swarm, OpenAI Swarm | [S-06][S-08] |
| **Hierarchical** | supervisor가 다른 supervisor 위에 nested | LangGraph nested subgraph | [S-07][S-35][S-38] |
| **Actor Model** | 비동기 메시지 기반 분산 agent runtime | AutoGen v0.4 Core | [S-05] |
| **Blackboard** | 공유 state에 모든 agent가 read/write | Terrarium MAS safety study | [S-37] |

framework는 일반적으로 2~3개 패턴을 조합한다. 예를 들어 LangGraph는 routing + supervisor + nested hierarchical을 한 StateGraph 안에 표현한다 [S-06][S-07].

**[연구]**: peer-to-peer swarm이 supervisor 대비 robustness가 우월한 task class는 무엇인가 — 명시적 데이터 부족 (Insufficient evidence).
**[엔지니어링]**: actor model (AutoGen v0.4)은 cross-language·cross-process 분산이 필요할 때 우선 검토 [S-05].
**[조직]**: framework 선택은 기존 stack (LangChain/Python 우세시 LangGraph, .NET 우세시 Semantic Kernel) 의존도가 크다 [S-30 인용].

### 3-3. 구현 고려사항 — 하드웨어·비용·라이선스

| 항목 | LangGraph | AutoGen v0.4 | OpenAI Agents SDK | CrewAI |
|------|----------|--------------|-------------------|--------|
| 언어 | Python/JS | Python/.NET | Python/TS | Python |
| 라이선스 | MIT | MIT | MIT | MIT |
| Runtime | StateGraph | Actor model + asyncio | Async Python | Crew + Flow |
| Persistence | Checkpointer (Postgres·SQLite·Memory) | Pluggable | Tracing only | Built-in checkpointing |
| Observability | LangSmith 통합 | OpenTelemetry | 내장 tracing | Telemetry (기본 ON) |
| 출처 | [S-06][S-15] | [S-05] | [S-09] | [S-10] |

token 비용은 multi-agent의 가장 큰 운영 제약이다. Anthropic은 표준 chat 대비 약 15배 token을 소비한다고 직접 명시했다 [S-02]. Phase-scheduled MAS 논문은 unstructured parallel execution과 unrestricted context sharing이 token 비효율의 두 주요 원인이라고 분석한다 [S-40]. CrewAI는 모든 버전에서 telemetry가 기본 활성화이며 production에서 `telemetry=False` 명시적 설정 필요 [S-10].

**Quotable**: **multi-agent의 1차 운영 비용은 token, 1차 신뢰 비용은 coordination 실패다.**

**왜 진짜 중요한가**: framework는 기능적으로는 거의 동일한 추상화를 제공하지만, persistence·observability·telemetry의 production 디테일에서 갈린다 [S-10][S-15]. Anthropic은 "best implementations weren't using complex frameworks"라고 직접 명시했다 [S-01]. 즉 framework는 조립을 빠르게 하지만 patent 신뢰성은 prompt engineering과 architectural discipline에서 나온다.

다음 섹션은 이 framework들의 평가와 벤치마크를 다룬다.

---

## 4. Benchmarks & Evaluation — 표준 부재가 의사결정을 어렵게 한다

이 섹션은 "어떤 메트릭으로 multi-agent를 평가하는가"에 답한다.

### 4-1. 평가 셋 · 메트릭 · SOTA 비교

| 벤치마크 | 대상 | 메트릭 | 환경 수 | 기준 시점 | 출처 |
|---------|------|--------|---------|----------|------|
| **AgentBench** | LLM-as-Agent 단일 | task success | 8 distinct env | 2023-08 | [S-21] |
| **GAIA** | General assistant | factual correctness | 466 question | 2023-11 | [S-22] |
| **MultiAgentBench** | Multi-agent collab/comp | milestone-based KPI | mutual + conflicting goal | 2025-03 | [S-18] |
| **MAST-Data** | Failure analysis | 14 failure mode taxonomy | 7 framework, 1,600+ trace | 2025-03 | [S-17] |
| **EngiAI** | LLM-driven engineering | 3-dim eval (workflow·output·integration) | engineering design | 2026-05 | [S-25] |
| **Structural Coverage** | declared workflow exercised | coverage criteria | agent workflow | 2026-05 | [S-27] |

AgentBench는 LLM-as-Agent 평가를 시작한 1세대 벤치마크지만 isolated reasoning에 집중한다 [S-21]. GAIA는 466개 real-world question 기반이지만 multi-agent dynamics를 측정하지 않는다 [S-22]. MultiAgentBench는 milestone-based KPI로 collaboration과 competition을 명시적으로 측정한다 [S-18]. agent 수 증가 시 per-agent 기여는 감소하나 total task score는 saturation point까지 증가한다는 결과가 보고됐다 [S-18].

### 4-2. 비교 매트릭스 — 접근법별 강·약점

| 접근법 | 강점 | 약점 | 적합 task | IRL | 출처 |
|--------|------|------|----------|-----|------|
| **Orchestrator-Workers (Anthropic Research)** | breadth-first task에서 +90.2pp 향상 | 표준 chat 대비 약 15배 token 비용 | 병렬 검색·연구 | 6 | [S-02] |
| **Routing (Specialist 분배)** | 단일 prompt 과부하 회피 | 라우팅 오류시 전체 실패 | 카테고리화된 입력 | 7 | [S-01] |
| **Sampling-and-Voting (More Agents)** | 구현 단순, 기존 method와 orthogonal | task 난이도에 따라 효과 차등 | 어려운 reasoning | 6 | [S-23] |
| **Hierarchical Supervisor** | 도메인 전문성 캡슐화 | nested depth 증가시 latency 누적 | 도메인 전문 task | 6 | [S-07][S-35][S-38] |
| **Peer-to-peer Swarm** | 동적 흐름·낮은 supervisor 부하 | coordination 실패 surface 큼 | 동적 routing task | 5 | [S-06][S-08] |
| **Actor model 분산 (AutoGen v0.4)** | cross-process·cross-language 확장 | 추상화 학습 곡선 | 대규모 분산 시스템 | 6 | [S-05] |
| **External Orchestrator on every turn** | 기존 framework 전제 | procedural task에서 dominated | 일반 workflow | 7 | [S-30] |
| **In-Weights Compiled Workflow** | 두 자릿수 cost 감소 가능성 | 도메인별 weight fine-tune 필요 | procedural task | 3 | [S-30] |

### 4-3. 재현성 평가

verified source 중 reproducible 코드/체크포인트 공개가 명시된 자료는 13개 이상이다 [verified_sources.json]. Anthropic Research 시스템은 자체 production 시스템이라 재현 코드가 공개되지 않았다 [S-02]. LangGraph·AutoGen·OpenAI Agents SDK·CrewAI는 MIT 라이선스로 GitHub에 공개 [S-05][S-06][S-09][S-10]. MAST 데이터셋(1,600+ trace)은 논문 부속 자료로 공개됐다 [S-17].

**Quotable**: **벤치마크 표준이 없으면 production 의사결정은 사례 기반에 의존한다.**

**왜 진짜 중요한가**: 평가 표준 부재가 도입 의사결정을 어렵게 한다는 점이 가장 큰 산업 리스크다 [S-17][S-18][S-21][S-22][S-27]. MAST가 failure mode taxonomy를 제공했지만, 14개 failure mode가 어떤 architectural choice와 매핑되는지는 후속 연구에서도 unresolved다 [S-17].

다음 섹션은 실제 산업·학계 채택 사례를 다룬다.

---

## 5. Adoption — 학계와 산업

이 섹션은 "누가 multi-agent를 쓰고 있고 성숙도는 어디인가"에 답한다.

### 5-1. 학계 채택

- AutoGen, MetaGPT, GAIA, AgentBench는 인용 수가 늘어나는 광범위한 후속 연구의 출발점이다 [S-19][S-20][S-21][S-22].
- 의료(KG4Diagnosis, 362 질환) [S-38], 로봇 task planning [S-35], 엔지니어링 설계(EngiAI) [S-25], 교육 게임 생성(GamED.AI) [S-39] 등 도메인 특화 hierarchical multi-agent 사례가 늘고 있다.
- 평가/품질 쪽에서는 MAST [S-17], MultiAgentBench [S-18], Structural Coverage [S-27], Bugs in Agent Frameworks [S-34]가 2025~2026년 주요 신규 작업이다.

### 5-2. 산업 채택

| 회사 | 채택 사례 | 출처 |
|------|---------|------|
| **Anthropic** | Claude Research feature (Opus lead + Sonnet sub) | [S-02] |
| **OpenAI** | Agents SDK production 출시, MCP 채택 | [S-04][S-09] |
| **Microsoft** | AutoGen v0.4, Semantic Kernel 통합 | [S-05] |
| **Google DeepMind** | MCP 채택 | [S-04][S-16] |
| **LangChain (LangGraph 도입 기업)** | Uber, JP Morgan, BlackRock, Cisco, LinkedIn, Klarna | [S-15] |
| **CrewAI 도입 기업 (자체 인용 사례)** | 다수 enterprise (AMP 플랫폼) | [S-10] |

산업 사례 중 가장 잘 문서화된 것은 Anthropic의 자체 Research feature다. 초기 prototype에서 단순 query에 50 subagent를 spawn하는 over-decomposition 실패를 거쳐, prompt engineering이 핵심 lever라는 결론에 도달했다 [S-02][S-13]. Production 사례 중 incident response 도메인에서는 348회 controlled trial로 single-agent copilot 대비 multi-agent orchestration의 deterministic quality 향상이 보고됐다 [S-36].

### 5-3. 성숙도(Hype Cycle) + IRL 종합 진단

| component | 성숙도 | IRL | 근거 |
|----------|--------|-----|------|
| **MCP (tool interface)** | 안정기 진입 중 | 8 | 3대 제공자 채택, 공식 명세 정착 [S-03][S-04][S-11][S-16] |
| **Orchestrator-Worker pattern** | 회복기 | 7 | 5대 framework 공통 채택 + production case [S-01][S-02][S-07] |
| **LangGraph (graph 기반)** | 회복기 | 7 | 1.0 release, 6+ 대형 기업 인용 [S-15] |
| **OpenAI Agents SDK** | 회복기 | 7 | Swarm 후속 production-grade [S-09] |
| **AutoGen v0.4** | 회복기 | 7 | Microsoft Research 정식 release [S-05] |
| **CrewAI Crews + Flows** | 회복기 | 6 | enterprise AMP 출시, 중대형 사례 [S-10][S-14] |
| **Hierarchical multi-agent (도메인)** | 환멸기/회복기 | 5 | 의료·로봇·교육 사례 출현 [S-35][S-38][S-39] |
| **Multi-agent 평가 표준 (MultiAgentBench)** | 태동기 | 3 | 단일 표준 부재 [S-18][S-27] |
| **In-weights compiled workflow** | 태동기 | 3 | 2026-05 신규 제안 [S-30] |
| **Distributed fault-tolerant MAS** | 태동기 | 2 | 1차 자료 부재 (Insufficient evidence) |

**[연구]**: 평가 표준이 부재하다 — MultiAgentBench·Structural Coverage가 연구 frontier [S-18][S-27].
**[엔지니어링]**: framework 선택보다 prompt engineering·observability가 production 성공의 1차 변수 [S-01][S-02].
**[조직]**: enterprise는 LangGraph + CrewAI·Microsoft Stack(AutoGen·Semantic Kernel)·OpenAI Stack 중 기존 stack과 정합한 것을 채택하는 경향 [S-05][S-09][S-10][S-15].

**Quotable**: **MCP는 표준이 됐고, framework는 아직 경쟁 중이다.**

**왜 진짜 중요한가**: 도입 의사결정자에게는 어떤 framework를 쓰느냐보다, multi-agent를 적용할 task가 적합한지가 더 중요하다 [S-12]. breadth-first parallelizable research·domain expert consultation·incident response 같은 task에는 효과가 입증됐고 [S-02][S-36], procedural task에서는 외부 orchestrator 자체가 비효율로 드러나고 있다 [S-30].

다음 섹션은 한계와 미해결 문제를 다룬다.

---

## 6. Limitations & Open Problems

이 섹션은 "왜 multi-agent가 production에서 어려운가"에 답한다.

### 6-1. 저자가 명시한 한계

- Anthropic: multi-agent는 가치-비용 비율이 분명한 breadth-first task에만 권장 [S-12]. prompt engineering이 1차 lever며 framework가 아님 [S-01][S-02]. 초기 over-decomposition 실패 (50 subagent for trivial query) [S-02][S-13].
- MAST: 14개 failure mode가 architectural configuration과 직접 매핑되지 않는다는 한계 명시 [S-17].
- AutoGen v0.4: actor model은 scalability를 위한 것이며 단순 task에는 v0.2가 더 적합 [S-05].
- CrewAI: telemetry 기본 활성화로 production에서 명시적 비활성화 필요 [S-10][S-14].
- 평가: AgentBench·GAIA는 single-agent 중심이라 multi-agent coordination 미반영 [S-21][S-22].

### 6-2. 미해결 문제 (분야 컨센서스)

| 문제 | 현황 | 근거 |
|------|------|------|
| Agent-to-Agent (A2A) 통신 표준 부재 | 각 framework가 별도 추상화 | [S-05][S-06][S-09][S-10] |
| Multi-agent 평가 단일 표준 부재 | MultiAgentBench가 후보지만 미정착 | [S-18][S-21][S-22][S-27] |
| Production 실패율 41~86.7%의 메커니즘 분석 | failure mode↔config 매핑 미완성 | [S-17] |
| Distributed agent fault tolerance | 1차 자료 부재 (Insufficient evidence) | — |
| Byzantine-robust agent coordination | verified source 부재 (Insufficient evidence) | — |
| 다국어·멀티모달 multi-agent | verified source 부재 (Insufficient evidence) | — |
| Token cost 정량 가이드라인 | 단일 데이터 포인트(15x)만 존재 | [S-02] |

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| NIST 4축 | 이슈 | 출처 |
|---------|------|------|
| **정확성 (Accuracy)** | 41~86.7% 실패율, 14개 failure mode | [S-17] |
| **견고성 (Robustness)** | unstructured coordination이 79% breakdown 원인 | [S-17] |
| **설명가능성 (Explainability)** | structural coverage 미흡 — declared workflow가 실제 실행됐는지 측정 어려움 | [S-27] |
| **운영 (Operations)** | framework-level bug 998개 사례, telemetry/observability 미흡 | [S-10][S-34] |

Terrarium (blackboard 패턴 재방문) 논문은 safety·privacy·security 시나리오에서 multi-agent의 새로운 공격면을 정리한다 [S-37]. AgentSocialBench는 personalized agent의 privacy risk 평가 framework를 제안한다 [S-33].

**Quotable**: **coordination 실패가 multi-agent의 dominant failure surface다.**

**왜 진짜 중요한가**: 14개 failure mode 중 system design 이슈와 inter-agent misalignment가 합계 79% [S-17]. 이는 framework 채택만으로 해결되지 않고, prompt engineering·structural coverage·observability라는 세 가지 보조 layer가 동시에 필요함을 시사한다 [S-01][S-02][S-27].

다음 섹션은 향후 12~24개월의 전망을 다룬다.

---

## 7. Outlook (12~24개월 전망)

이 섹션은 "다음 분기·반기·연도에 무엇이 검증될 것인가"에 답한다.

### 7-1. Three Horizons

| Horizon | 기간 | 예측 | 확률·기각 조건 |
|---------|------|------|---------------|
| **H1 단기** | ~6개월 (2026-Q4) | MultiAgentBench를 포함한 multi-agent 표준 평가 셋이 framework documentation 기본 통합 [S-18] | 단정 — framework가 추가 안 하면 기각 |
| **H1 단기** | ~6개월 | MCP 명세 v2가 출현해 sampling·roots 외 새 primitive 추가 [S-04][S-11] | 가능성 높음 — Anthropic 후속 글이 sampling 확장 시사 |
| **H2 중기** | 1~2년 (2027) | "In-weights compiled workflow" [S-30] 류 접근이 procedural task에서 외부 orchestrator를 부분 대체 | 시나리오 — 두 자릿수 cost 감소를 두 번째 독립 그룹이 재현하면 확정 |
| **H2 중기** | 1~2년 | LangGraph/CrewAI/AutoGen이 framework 통합 또는 inter-op layer를 공식 합의 | 가능성 높음 — MCP 같은 표준 합의 사례가 선례 |
| **H3 장기** | 3~5년 | distributed fault-tolerant MAS가 학술→production으로 이양 | 시나리오 — 현재 1차 자료 부재 |

### 7-2. 시점·임계값·기각 조건 (Predictions Calibration)

- **2026-Q4**: MultiAgentBench score가 5개 이상 주요 framework documentation에 표기. 기각 조건: 2026-12 기준 0~2개에 머무름.
- **2027-Q2**: in-weights compiled workflow의 cost 감소가 두 자릿수임을 두 번째 독립 그룹이 재현. 기각 조건: 재현 실패 또는 단일 자릿수.
- **2027-Q4**: MCP 외 A2A 표준이 Anthropic·OpenAI·Microsoft·Google 중 3사 이상 합의. 기각 조건: 합의 없이 각자 추상화 유지.

### 7-3. Watchlist (다음 분기 추적 지표)

- **MCP server 수** — 2025-11 기준 thousands [S-04][S-16], 분기별 증가율 추적
- **MultiAgentBench·structural coverage 채택 framework 수** [S-18][S-27]
- **MAST 14 failure mode와 architectural choice 매핑 후속 연구** [S-17]
- **production token cost 정량 가이드라인 신규 발표** [S-02][S-40]
- **A2A 표준 RFP 또는 working group 발족 여부** [S-30]

### 7-4. 도입 경로 3단계

1. **PoC (1~3개월)**: 단일 framework (LangGraph 또는 CrewAI) + MCP server 1~2개 + breadth-first research task 1건. 성공 기준: 단일 agent baseline 대비 정성 평가 +20% 이상 [S-02][S-12].
2. **준비 (3~6개월)**: prompt engineering·observability·MAST failure mode 점검 체크리스트 구축. structural coverage 도구 도입 [S-17][S-27]. telemetry 명시적 통제 [S-10].
3. **확장 (6~12개월)**: 추가 task 도메인 확장 시 task별 IRL 진단으로 적합성 판단. token cost·실패율 SLO 설정 [S-02][S-12].

**Quotable**: **breadth-first task부터 시작하고 평가·관측을 동시에 구축한다.**

**왜 진짜 중요한가**: 가장 큰 위험은 unverified한 framework 선택이 아니라 unverified한 task 선정이다 [S-12][S-30]. procedural task에서 multi-agent를 강행하면 비용은 늘지만 품질 차이는 미미한 결과로 끝난다 [S-30].

다음 섹션은 본 리포트가 인용한 출처를 분류한다.

---

## 8. References

### 8-1. Tier 0 (1차 — 기업 research blog / 시드 논문)

- **[S-01]** Schluntz E., Zhang B. (2024-12-19). "Building effective agents." Anthropic Engineering. https://www.anthropic.com/engineering/building-effective-agents
- **[S-02]** Anthropic Engineering (2025-06-13). "How we built our multi-agent research system." https://www.anthropic.com/engineering/multi-agent-research-system
- **[S-03]** Anthropic (2024-11-25). "Introducing the Model Context Protocol." https://www.anthropic.com/news/model-context-protocol
- **[S-04]** Anthropic Engineering (2025-11-04). "Code execution with MCP: building more efficient AI agents." https://www.anthropic.com/engineering/code-execution-with-mcp
- **[S-05]** Microsoft AutoGen Team (2025-01-14). "AutoGen v0.4: Reimagining the foundation of agentic AI for scale, extensibility, and robustness." Microsoft Research. https://www.microsoft.com/en-us/research/articles/autogen-v0-4-reimagining-the-foundation-of-agentic-ai-for-scale-extensibility-and-robustness/
- **[S-06]** LangChain Team. "LangGraph: Building stateful, multi-actor applications with LLMs (official docs)." https://langchain-ai.github.io/langgraph/
- **[S-07]** LangChain Team (2025-02-01). "LangGraph Multi-Agent Supervisor (langgraph-supervisor-py)." https://github.com/langchain-ai/langgraph-supervisor-py
- **[S-08]** OpenAI Solution Team (2024-10-10). "OpenAI Swarm GitHub repository." https://github.com/openai/swarm
- **[S-09]** OpenAI (2025-03-11). "OpenAI Agents SDK (production successor to Swarm)." https://openai.github.io/openai-agents-python/
- **[S-10]** CrewAI Inc. "CrewAI Documentation." https://docs.crewai.com/
- **[S-11]** MCP Working Group (2025-11-25). "MCP Specification 2025-11-25." https://modelcontextprotocol.io/specification/2025-11-25
- **[S-12]** Anthropic (2025-05-15). "When to use multi-agent systems (and when not to)." https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them
- **[S-15]** LangChain Team (2025-10-14). "LangGraph 1.0 release notes." https://blog.langchain.dev/langgraph-1-0/
- **[S-17]** Cemri M., Pan M., Yang S., et al. (2025-03-17). "Why Do Multi-Agent LLM Systems Fail?" arXiv:2503.13657. https://arxiv.org/abs/2503.13657
- **[S-18]** Zhu K., Du H., Hong Z., et al. (2025-03-03). "MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents." arXiv:2503.01935. https://arxiv.org/abs/2503.01935
- **[S-19]** Wu Q., Bansal G., Zhang J., et al. (2023-08-16). "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation." arXiv:2308.08155. https://arxiv.org/abs/2308.08155
- **[S-21]** Liu X., Yu H., Zhang H., et al. (2023-08-07). "AgentBench: Evaluating LLMs as Agents." arXiv:2308.03688. https://arxiv.org/abs/2308.03688
- **[S-22]** Mialon G., Fourrier C., Swift C., et al. (2023-11-21). "GAIA: a benchmark for General AI Assistants." arXiv:2311.12983. https://arxiv.org/abs/2311.12983
- **[S-23]** Li J., Zhang Q., Yu Y., et al. (2024-02-03). "More Agents Is All You Need." arXiv:2402.05120. https://arxiv.org/abs/2402.05120

### 8-2. Tier 1 (준1차 — preprint 후속 작업)

- **[S-20]** Hong S., Zhuge M., Chen J., et al. (2023-08-01). "MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework." arXiv:2308.00352
- **[S-24]** Liu Z., Zhang Y., Li P., et al. (2023-10-03). "A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration." arXiv:2310.02170
- **[S-25]** Molinari G., Felten F., Massoudi S., Fuge M. (2026-05-19). "EngiAI: A Multi-Agent Framework and Benchmark Suite for LLM-Driven Engineering Design." arXiv preprint
- **[S-26]** Wang X., Han C., Yu K., et al. (2026-05-16). "Multi-Paradigm Agent Interaction in Practice." arXiv preprint
- **[S-27]** Kahani N., Bagherzadeh M. (2026-05-26). "Testing Agentic Workflows with Structural Coverage Criteria." arXiv preprint
- **[S-29]** Wang Z. (2026-04-20). "SDOF: Taming the Alignment Tax in Multi-Agent Orchestration with State-Constrained Dispatch." arXiv preprint
- **[S-30]** Dennis S., Patil R., Shabahang K., Guo H. (2026-05-21). "Compiling Agentic Workflows into LLM Weights: Near-Frontier Quality at Two Orders of Magnitude Less Cost." arXiv preprint
- **[S-31]** Ding L., Do C. (2026-05-15). "ColPackAgent: Agent-Skill-Guided Hard-Particle Monte Carlo Workflows for Colloidal Packing." arXiv preprint
- **[S-32]** Zhang A., Guo J., Jia F., et al. (2026-04-22). "EvoAgent: An Evolvable Agent Framework with Skill Learning and Multi-Agent Delegation." arXiv preprint
- **[S-33]** Wang P., Jiang S. (2026-04-01). "AgentSocialBench: Evaluating Privacy Risks in Human-Centered Agentic Social Networks." arXiv preprint
- **[S-34]** Zhu X., Wu J., Zhang X., et al. (2026-02-25). "An Empirical Study of Bugs in Modern LLM Agent Frameworks." arXiv preprint
- **[S-35]** Kawabe T., Takano R. (2026-02-25). "Hierarchical LLM-Based Multi-Agent Framework with Prompt Optimization for Multi-Robot Task Planning." arXiv preprint
- **[S-36]** Drammeh P. (2025-11-19). "Multi-Agent LLM Orchestration Achieves Deterministic, High-Quality Decision Support for Incident Response." arXiv preprint
- **[S-37]** Nakamura M., Kumar A., Mahmud S., et al. (2025-10-16). "Terrarium: Revisiting the Blackboard for Multi-Agent Safety, Privacy, and Security Studies." arXiv preprint
- **[S-38]** Zuo K., Jiang Y., Mo F., Lio P. (2024-12-22). "KG4Diagnosis: A Hierarchical Multi-Agent LLM Framework with Knowledge Graph Enhancement for Medical Diagnosis." arXiv preprint
- **[S-39]** Agarwal S., Shah Y., Shekhar A., et al. (2026-04-27). "GamED.AI: A Hierarchical Multi-Agent Framework for Automated Educational Game Generation." arXiv preprint
- **[S-40]** Dubey M. (2026-04-19). "Phase-Scheduled Multi-Agent Systems for Token-Efficient Coordination." arXiv preprint

### 8-3. Tier 2 (보조 — third-party writeup)

- **[S-13]** ZenML team (2025-07-01). "ZenML LLMOps Database: Anthropic Multi-Agent Research System Case Study." https://www.zenml.io/llmops-database/building-a-multi-agent-research-system-for-complex-information-tasks
- **[S-14]** ZenML team (2025-06-01). "ZenML LLMOps Database: CrewAI production case study." https://www.zenml.io/llmops-database/building-and-orchestrating-multi-agent-systems-at-scale-with-crewai

### 8-4. Tier 3 (보조 — 백과사전·SNS)

- **[S-16]** Wikipedia contributors (2025-11-01). "Model Context Protocol Wikipedia article." https://en.wikipedia.org/wiki/Model_Context_Protocol

### 8-5. 분류 요약

| Tier | 수 | 비율 |
|------|-----|------|
| Tier 0 (1차) | 19 | 47.5% |
| Tier 1 (준1차) | 18 | 45.0% |
| Tier 2 (보조) | 2 | 5.0% |
| Tier 3 (백과·SNS) | 1 | 2.5% |
| **합계** | **40** | **100%** |

---

## 9. Appendix

### 9-1. Methodology

- 수집 기간: 2024-01~2026-05 (year_range: 최근 24개월).
- 수집 키워드: multi-agent LLM orchestration, LLM agent framework, agent handoff, hierarchical multi-agent, AutoGen, LangGraph, Model Context Protocol, agentic workflow, agent collaboration, agent routing supervisor 등 12개.
- 수집 소스: arXiv API (12개 키워드 × 최대 20개) + Anthropic·Microsoft·OpenAI·LangChain·CrewAI 공식 자료 + MCP 명세 + 검증된 third-party writeup (ZenML).
- 시드 논문 8개 강제 포함: AutoGen, MetaGPT, MAST, MultiAgentBench, AgentBench, GAIA, More Agents, DyLAN.

### 9-2. Source Audit

- Tier 0 절대 수 19개 (목표 ≥5 통과). Tier 0 비율 47.5% (목표 ≥40% 통과).
- Tier 3 비율 2.5% (목표 ≤10% 통과).
- 모든 source의 verifiable = true.
- bias flag "preprint_no_peer_review"가 시드 외 preprint 모두에 부착.
- 확인 불가능했던 항목: distributed fault-tolerant MAS, Byzantine-robust agent coordination, 다국어·멀티모달 multi-agent — Insufficient evidence로 표기.

### 9-3. Glossary

- **A2A (Agent-to-Agent)**: agent 간 직접 통신 프로토콜. 본 리포트 시점 표준 미정.
- **Actor Model**: 비동기 메시지 교환 기반 동시성 모델. AutoGen v0.4 채택.
- **Blackboard pattern**: 공유 state에 모든 agent가 read/write하는 고전적 multi-agent 아키텍처.
- **Checkpointer**: LangGraph의 상태 영속화 컴포넌트.
- **Handoff**: 한 agent가 다른 agent로 control을 명시적으로 이양하는 행위.
- **Hierarchical orchestration**: supervisor가 다른 supervisor 위에 nested된 구조.
- **IRL (Implementation Readiness Level)**: NASA TRL을 AI 시스템 도입에 맞게 어댑테이션한 1~9 등급.
- **LLM (Large Language Model)**: 대규모 언어 모델.
- **MAS (Multi-Agent System)**: 다중 agent로 구성된 시스템.
- **MAST (Multi-Agent System failure Taxonomy)**: 14개 failure mode를 정의한 평가 분류 체계.
- **MCP (Model Context Protocol)**: Anthropic이 제안한 host-client-server 3계층 tool integration 표준.
- **Orchestrator-Worker pattern**: lead agent가 분해하고 worker agent에게 위임하는 구조.
- **PDDL (Planning Domain Definition Language)**: 고전적 task 계획 언어. multi-robot 계획 비교 baseline.
- **Routing**: 입력 카테고리별 specialist 모델에 분배하는 패턴.
- **SOP (Standard Operating Procedure)**: MetaGPT가 software dev에 도입한 표준 절차.
- **StateGraph**: LangGraph의 핵심 추상화. 명시적 state + conditional edge로 구성.
- **Supervisor pattern**: 단일 supervisor agent가 specialist subgraph를 라우팅하는 LangGraph 변형.
- **Swarm pattern**: 명시적 supervisor 없이 agent 간 peer-to-peer handoff를 사용하는 패턴.
- **Tracing**: agent 호출 chain을 end-to-end로 기록하는 observability 메커니즘.

<!-- nav-start -->
---

← [이전 2026-05-27](<20260527-AI-기술리서치-automation-recommendation>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-02](<20260602-AI-기술리서치-mit-memo-knowledge-acquisition>) →
<!-- nav-end -->
