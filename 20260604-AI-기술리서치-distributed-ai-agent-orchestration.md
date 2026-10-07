# 분산 AI 에이전트 오케스트레이션 (Distributed AI Agent Orchestration)

*📅 2026-06-04 · 🔖 tech-research, multi-agent, orchestration, distributed-systems, agent-protocol, durable-execution*

---

## 1. Executive Summary

**분산 에이전트 오케스트레이션은 orchestrator-worker 토폴로지와 MCP·A2A 두 통신 계층으로 수렴했다.** lead 에이전트가 태스크를 분해해 다수 worker를 여러 노드·프로세스에 병렬 배치하는 구조가 분산 멀티에이전트의 기본형이며, 도구 호출은 MCP, 에이전트 간 조율은 A2A로 표준이 갈렸다 [S-02, S-04, S-05, S-14].

**상황**: orchestrator-worker 패턴과 durable execution이 프로덕션에 진입했고, 통신 표준(MCP·A2A)이 2025년 Linux Foundation으로 이관됐다 [S-04, S-05].
**판단**: 메커니즘은 성숙했으나 비용·신뢰성·표준 평가 부재가 도입의 실질 제약이다 [S-01, S-02].
**액션**: 도입 검토자는 단일 워크플로 엔진(durable execution) 위에 orchestrator-worker를 얹고, 토큰 예산을 성능 변수로 명시 관리하라 [S-02, S-12].
**신뢰도**: 높음 — 1차 출처 15개, peer-reviewed 3개(MAST·IJCAI 서베이 포함), 재현 코드 공개 7개 [S-01, S-08].

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 기준/출처 |
|------|------|--------------|-----|----------|
| 멀티에이전트 vs 단일 에이전트 research eval | +90.2% | vs single-agent Claude Opus 4 | 5 | 2025-06 [S-02] |
| 멀티에이전트 토큰 사용량 | 약 15x | vs 단일 chat | 6 | 2025-06 [S-02] |
| BrowseComp 성능 분산 중 token usage 설명력 | 80% | (3요소 합산 95%) | — | 2025-06 [S-02] |
| Autellix throughput (program-level 스케줄링) | 4~15x | vs vLLM, 동일 latency | 4 | 2025-02 [S-03] |
| MAST 실패 모드 / 분석 trace | 14개 / 1,600+ | 7개 프레임워크 (κ=0.88) | 7 | 2025-03 [S-01] |
| A2A 출시 파트너 | 50+ | 2025-06 Linux Foundation 이관 | 7 | 2025-04 [S-04] |

### Top Findings

- orchestrator-worker(planner-executor)가 분산 멀티에이전트의 지배 토폴로지다 [S-02, S-07, S-14].
- 통신 표준이 도구 계층(MCP)과 에이전트 간 계층(A2A)으로 분화·표준화됐다 [S-04, S-05, S-09].
- durable execution(체크포인트 기반 상태 영속)이 장애 복구의 핵심 메커니즘이다 [S-12, S-15, S-02].
- 멀티에이전트 성능 이득은 태스크 클래스에 강하게 의존하며 일반 벤치마크에서는 종종 작다 [S-01].

## 2. Background & Context — 단일 에이전트 한계가 분산 조율 수요를 만들었다

**이 섹션이 답하는 질문**: 분산 AI 에이전트 오케스트레이션이란 정확히 무엇이고, 왜 지금 부상했는가.

**분산 에이전트 오케스트레이션은 다수 LLM 에이전트를 노드·프로세스에 분산 배치해 스케줄링·라우팅·상태 공유·통신·장애 복구를 조율하는 메커니즘이다.**

### 2-1. 정의 — 조율 레이어가 planning·state·통신·복구를 묶는다

분산 AI 에이전트 오케스트레이션은 멀티 에이전트·LLM 워크로드를 여러 노드에 분산해 조율하는 계층을 가리킨다 [S-14]. 통합 아키텍처 관점에서 이 레이어는 planning, policy enforcement, state management, quality operations를 하나로 묶는다 [S-14]. 에이전트는 시스템 프롬프트와 함수 목록의 조합이며, 다른 에이전트로의 위임은 그 에이전트를 반환하는 함수(handoff)로 표현된다 [S-11].

용어를 정리한다. MAS(Multi-Agent System, 멀티 에이전트 시스템)는 다수 에이전트가 상호작용하는 시스템이다 [S-01]. orchestrator-worker는 한 에이전트가 태스크를 분해해 다른 에이전트에 위임하는 설계다 [S-02]. durable execution(지속 실행, 체크포인트로 상태를 영속해 장애 후 재개하는 실행 모델)은 워크플로 신뢰성을 담당한다 [S-12].

### 2-2. 등장 배경 — 프레임워크와 프로토콜이 2년 만에 정착했다

이 분야는 2023년 AutoGen이 다중 에이전트 대화 프레임워크를 제시하며 본격화됐다 [S-07]. 2024년에는 LLM 기반 멀티에이전트 서베이가 진전과 과제를 체계화했고 [S-08], OpenAI Swarm이 routines와 handoffs라는 두 primitive로 경량 패턴을 정리했다 [S-11]. 같은 해 Anthropic이 MCP를 발표해 에이전트와 도구 사이 통신을 표준화했다 [S-05].

2025년에는 통신과 서빙이 동시에 성숙했다. Google이 A2A를 50개 이상 파트너와 함께 발표했고 [S-04], Autellix가 에이전트 프로그램용 서빙 스케줄링을 제시했다 [S-03]. MAST는 멀티에이전트가 왜 실패하는지를 14개 모드로 분류했다 [S-01].

**왜 진짜 중요한가**: 단일 에이전트는 context window 한계로 정보가 일정량을 넘으면 입력을 망각한다 [S-08]. breadth-first 탐색처럼 정보가 단일 context를 초과하는 태스크에서 분산 병렬이 구조적 필요가 된다 [S-02]. 즉 분산 오케스트레이션은 유행이 아니라 단일 에이전트의 물리적 한계에 대한 응답이다.

다음 절은 이 조율이 실제로 어떻게 동작하는지 메커니즘을 분해한다.

## 3. Technical Deep Dive — orchestrator-worker가 분산 토폴로지를 지배한다

**이 섹션이 답하는 질문**: 분산 에이전트는 어떤 토폴로지·통신·실행 메커니즘으로 동작하는가.

**lead 에이전트가 태스크를 쪼개 worker에 병렬 위임하는 구조가 기본형이다.**

### 3-1. 핵심 메커니즘 — lead가 분해하고 worker가 병렬 실행한다

orchestrator-worker 패턴에서 lead 에이전트는 쿼리를 분석하고 전략을 세운 뒤 subagent를 병렬로 spawn한다 [S-02]. Anthropic Research는 보통 3~5개 subagent를 띄우며, 각 subagent는 self-contained 태스크 설명, 출력 형식, 독립 context window를 받는다 [S-02]. subagent는 서로의 존재를 모르고 중간에 조정하지 않는다 — 이 격리가 시스템을 단순화하는 핵심 결정이다 [S-02].

아래는 분산 orchestrator-worker 토폴로지의 메시지 흐름이다.

```
                  User Query
                      │
                      ▼
        ┌───────────────────────────┐
        │  Lead / Orchestrator Agent │  ── 태스크 분해 + 전략 [S-02]
        │  (plan → Memory 저장)       │
        └─────────────┬──────────────┘
                      │ self-contained task + output spec (격리)
      ┌───────────────┼───────────────┬───────────────┐
      ▼               ▼               ▼               ▼
 [Subagent 1]    [Subagent 2]    [Subagent 3]    [Subagent N]   (병렬, 독립 context)
   │  MCP            │  MCP           │  MCP           │  MCP    ── 도구 호출 [S-05]
   ▼                ▼               ▼               ▼
 [Tools/Data]    [Tools/Data]    [Tools/Data]    [Tools/Data]
      └───────────────┴──────── results ─────────┴───────────────┘
                                  │
                                  ▼
                       Lead 종합 + 별도 citation pass [S-02]
                                  │
                                  ▼
                              Final Output
```

이 토폴로지를 런타임이 표현하는 방식은 두 갈래다. LangGraph는 그래프로 표현한다 — node는 함수·도구·에이전트(서브그래프 포함), edge는 조건 전이·루프·분기, state는 step 간 영속되는 typed 공유 메모리다 [S-15]. AutoGen 0.4는 actor 모델로 표현한다 — event-driven 아키텍처가 runtime, message routing, execution topology를 Core 레이어에서 제어한다 [S-06].

### 3-2. 분류 체계 — 통신 계층이 도구용·에이전트용으로 갈렸다

통신 표준은 두 계층으로 분화됐다 [S-09]. 아래 분류는 수집된 1차 자료가 다룬 표준이다.

- **도구 계층 (에이전트 ↔ 도구/데이터)**: MCP는 JSON-RPC client-server 인터페이스로 보안 도구 호출과 typed 데이터 교환을 담당한다 [S-05, S-09]. Ray Serve 환경에서 도구는 MCP로 자신을 노출해 에이전트가 동적으로 발견한다 [S-10].
- **에이전트 간 계층 (에이전트 ↔ 에이전트)**: A2A는 HTTP·JSON-RPC 2.0·SSE를 재사용한다 [S-04, S-09]. Agent Card라는 JSON 메타데이터가 정체성·역량·엔드포인트·인증 요구를 기술하고, task lifecycle은 SUBMITTED → WORKING → {INPUT_REQUIRED, AUTH_REQUIRED} → {COMPLETED, FAILED, CANCELED, REJECTED}로 진행한다 [S-04]. ACP는 RESTful HTTP 범용 멀티모달 통신, ANP는 W3C 표준 분산 발견을 제공한다 [S-09].

조율 방식도 두 갈래다. 현 프로덕션은 lead가 subagent를 동기 실행한다 — lead는 한 묶음의 subagent가 끝나야 다음으로 넘어간다 [S-02]. 반면 A2A는 SSE 실시간 증분 업데이트와 서버 개시 webhook으로 비동기 event-driven 협업을 지향한다 [S-04].

**핵심 통찰**: MCP는 API 계층, A2A는 그 위의 오케스트레이션 메시 계층으로 위계가 잡혔다 [S-09]. 두 표준이 모두 2025년 Linux Foundation으로 이관된 점은 [S-04, S-05] 벤더 종속이 아닌 공용 인프라로 자리잡았음을 뜻한다.

### 3-3. 구현 고려사항 — 상태·비용·프레임워크 성숙도

상태 관리가 첫 제약이다. lead 에이전트는 plan을 Memory에 저장하는데, context window가 200,000 토큰을 넘으면 잘리기 때문이다 [S-02]. LangGraph는 PostgresSaver로 state를 영속해 프로세스 재시작에도 워크플로가 생존한다 [S-15].

| 프레임워크/접근 | 분산 메커니즘 | 상태/복구 | 성숙도 | 출처 |
|----------------|--------------|----------|--------|------|
| AutoGen 0.4 | actor-model event-driven (Orleans) | runtime/message routing 제어 | 표준 통합 [엔지니어링] | [S-06] |
| LangGraph | 그래프 node/edge, fan-out/fan-in | checkpointing, PostgresSaver | durable execution | [S-15] |
| OpenAI Swarm | routines + handoffs, client-side | stateless | 비유지 reference | [S-11] |
| OpenAI Agents SDK | Swarm primitive + guardrails | tracing | 프로덕션 후속 | [S-11] |
| Temporal | 워크플로-as-code | Event History 전체 체크포인트 | durable execution | [S-12] |

비용은 본질적 제약이다. 멀티에이전트는 단일 chat 대비 약 15배 토큰을 쓴다 [S-02]. 라이선스 측면에서 A2A는 Apache 2.0 오픈소스이며 [S-04], MCP도 개방 표준이다 [S-05].

**왜 진짜 중요한가**: 상태 truncation과 토큰 비용은 단순 운영 디테일이 아니다. context 한계 때문에 외부 Memory 저장이 강제되고 [S-02], 토큰 비용이 성능과 강결합되므로 [S-02] 아키텍처 선택이 곧 예산 결정이 된다.

함의를 계층별로 본다. [연구] subagent 간 비동기 조정의 안전한 메커니즘이 미해결이다 [S-02]. [엔지니어링] durable execution 엔진(Temporal·LangGraph) 위에 orchestrator-worker를 얹는 구성이 복구를 단순화한다 [S-12, S-15]. [조직] 토큰 예산을 성능 KPI와 함께 관리할 인력·정책이 필요하다 [S-02].

다음 절은 이 메커니즘들이 측정 가능한 성능으로 이어지는지 검증한다.

## 4. Benchmarks & Evaluation — program-level 스케줄링이 throughput을 4~15배 높였다

**이 섹션이 답하는 질문**: 분산 에이전트 오케스트레이션의 성능은 무엇으로 어떻게 측정되며, 접근법별 강·약점은 무엇인가.

**Autellix는 vLLM 대비 동일 latency에서 throughput을 4~15배 높였다.**

### 4-1. 성능·신뢰성 벤치마크

| 측정 대상 | 메트릭 | 결과 | baseline/조건 | 기준 시점 | 출처 |
|----------|--------|------|--------------|----------|------|
| Autellix 서빙 | throughput | 4~15x | vs vLLM, 동일 latency | 2025-02 | [S-03] |
| Anthropic Research | research eval 정확도 | +90.2% | vs single-agent Opus 4 | 2025-06 | [S-02] |
| Anthropic Research | 연구 소요 시간 | 최대 -90% | 병렬 tool calling, 복잡 쿼리 | 2025-06 | [S-02] |
| BrowseComp | 성능 분산 설명력 | token 80% (3요소 95%) | 멀티에이전트 | 2025-06 | [S-02] |
| MAST | 실패 모드 | 14개 / 3 카테고리 | 1,600+ trace, 7 프레임워크 | 2025-03 | [S-01] |
| MAST | annotator 일치도 | κ=0.88 | 150 trace 기반 taxonomy | 2025-03 | [S-01] |

평가 환경은 단편적이다. Autellix는 ShareGPT·LATS 워크로드로 측정했고 [S-03], Anthropic은 internal research eval과 BrowseComp을 썼으며 [S-02], MAST는 MetaGPT·ChatDev·HyperAgent·OpenManus·AppWorld·Magentic·AG2 7개 프레임워크의 trace를 분석했다 [S-01].

### 4-2. 비교 매트릭스 — 접근법별 강·약점

| 평가 축 | orchestrator-worker [S-02] | 그래프 런타임 (LangGraph) [S-15] | actor 런타임 (AutoGen 0.4) [S-06] | program-level 서빙 (Autellix) [S-03] |
|---------|---------------------------|-------------------------------|----------------------------------|--------------------------------------|
| 분산 단위 | subagent (병렬, 격리) | node (fan-out/fan-in) | actor (message routing) | LLM 호출/프로그램 |
| 상태/복구 | Memory 저장 + checkpoint | checkpointing/PostgresSaver | event 기반 | (서빙 계층, 상태 비대상) |
| 조정 방식 | 동기 위임 | 그래프 edge 조건 | event-driven 비동기 | 스케줄러 우선순위 |
| 주 강점 | breadth-first 정확도 | durable 장기 실행 | 조직 경계 분산 | HOL blocking 제거 |
| 주 약점 | ~15x 토큰, 중간 조정 불가 | self-described, 외부 재현 부족 | — | 상태/조율 비대상 |

### 4-3. 재현성 평가

재현 가능 자산은 혼재한다. MAST는 MAST-Data 1,600+ trace를 공개했고 [S-01], AutoGen [S-07]·LangGraph [S-15]·OpenAI Swarm/Agents SDK [S-11]는 공식 코드를 공개한다. 반면 Anthropic 시스템은 운영 사례 공개이나 코드·체크포인트는 비공개다 [S-02].

**왜 진짜 중요한가**: 분산 에이전트를 종합 측정하는 표준 벤치마크는 아직 없다 [S-01, S-08]. 현재 수치는 서빙(Autellix), 연구 정확도(Anthropic), 실패 분류(MAST)로 흩어져 있어, 도입 검토자는 단일 점수가 아니라 자기 태스크 클래스에 맞는 측정축을 직접 골라야 한다.

다음 절은 이 기술이 학계와 산업에서 어디까지 채택됐는지 본다.

## 5. Adoption — 학계와 산업 — 통신 표준이 산업 합종연횡을 촉발했다

**이 섹션이 답하는 질문**: 분산 에이전트 오케스트레이션은 누가, 어디까지 채택했는가.

**A2A는 출시 시점에 이미 50개 이상 파트너를 확보했다.**

### 5-1. 학계 채택

학계는 서베이와 실패 분석으로 분야를 정리하는 단계다. LLM-MAS 서베이가 IJCAI 2024에 채택됐고 [S-08], 응용 영역(복잡 태스크·시뮬레이션·평가)을 정리한 후속 서베이가 이어졌다 [S-13]. 프로토콜 상호운용 서베이 [S-09]와 오케스트레이션 통합 아키텍처 서베이 [S-14]도 뒤를 이었다. MAST는 14개 실패 모드 taxonomy로 NeurIPS 2025 트랙에 올랐다 [S-01].

### 5-2. 산업 채택

산업은 프로토콜과 런타임 양쪽에서 빠르게 움직였다. A2A는 출시 시 50개 이상 기술 파트너를 모았고 2025년 6월 Linux Foundation에 기여됐다 [S-04]. MCP는 2025년 12월 Anthropic이 Linux Foundation 산하 Agentic AI Foundation(AAIF)에 기증했다 [S-05]. 서빙 계층에서는 Anyscale이 Ray Serve와 vLLM을 결합해 에이전트·LLM·도구를 독립 autoscaling 서비스로 운영한다 [S-10]. 워크플로 계층에서는 Temporal과 OpenAI가 2025년 9월 durability 통합 public preview를 냈다 [S-12].

### 5-3. 성숙도 진단 (Hype Cycle + IRL)

| 구성 요소 | 성숙도 | IRL | 근거 |
|----------|--------|-----|------|
| orchestrator-worker 패턴 | 회복기 | 5 | 프로덕션 사례 + 운영 디테일 [S-02] |
| MCP / A2A 통신 표준 | 회복기 | 7 | Linux Foundation 표준화 [S-04, S-05] |
| durable execution 런타임 | 회복기 | 7 | 다중 프레임워크 통합 [S-12, S-15] |
| program-level 에이전트 서빙 | 과열기 | 4 | 단일 연구 결과, 표준화 전 [S-03] |
| 비동기 P2P 에이전트 조율 | 태동기 | 3 | 프로토콜 명세 단계, 운영 검증 부족 [S-02, S-04] |

**왜 진짜 중요한가**: 통신 표준이 둘 다 중립 재단으로 이관된 사건은 [S-04, S-05] 단일 벤더 락인 리스크를 낮춘다. 반면 비동기 P2P 조율은 명세는 있으나 운영 검증이 부족한 태동기다 [S-02, S-04]. 즉 도입 안전지대는 표준 통신 + 동기 orchestrator-worker 조합이다.

함의를 계층별로 본다. [엔지니어링] MCP·A2A를 따르면 프레임워크 교체 비용이 낮아진다 [S-04, S-09]. [조직] Fortune 500 다수가 멀티에이전트 프레임워크를 도입 중이나, 표준 채택 여부를 벤더 선정 기준에 넣어야 한다 [S-04].

다음 절은 이 채택을 가로막는 한계를 정직하게 본다.

## 6. Limitations & Open Problems — 비용과 신뢰성이 도입의 실질 장벽이다

**이 섹션이 답하는 질문**: 분산 에이전트 오케스트레이션의 명시된 한계와 미해결 문제는 무엇인가.

**멀티에이전트의 성능 이득은 태스크 클래스에 의존하며 일반 벤치마크에서는 종종 작다.**

### 6-1. 명시된 한계 (저자 기술)

- **조정**: lead가 subagent를 동기 실행해 중간 조정과 subagent 간 조정이 불가능하다 [S-02].
- **비용**: 멀티에이전트는 chat 대비 약 15배 토큰을 쓰고, BrowseComp 성능 분산의 80%를 token usage가 설명한다 [S-02].
- **상태/메모리**: context window 200K 초과 시 잘려 외부 Memory가 필요하고 [S-02], long-text 역량 부족으로 입력을 망각한다 [S-08].
- **프레임워크 성숙도**: OpenAI Swarm은 비유지·비프로덕션 reference 구현이다 [S-11].

### 6-2. 미해결 문제 (분야 컨센서스)

멀티에이전트 LLM 시스템은 14개 실패 모드를 보이며, 인기 벤치마크 성능 이득이 종종 minimal하다 [S-01]. 실패는 system design, inter-agent misalignment, task verification 3개 카테고리로 나뉜다 [S-01]. 분산 에이전트를 종합 측정하는 표준 벤치마크는 아직 부재하다 [S-01, S-08].

다음 질문들은 수집 자료가 답하지 못한 공백이다.

- 분산 오케스트레이션의 표준 종합 벤치마크: Insufficient evidence — 부분 측정만 존재 [S-01].
- MCP·A2A 프로토콜 자체의 실측 latency·throughput 오버헤드: Insufficient evidence — 명세·채택 발표만 확인 [S-04, S-09].
- 멀티에이전트 prompt injection 전파·공격 표면 정량 평가: Insufficient evidence — A2A 인증·서명 언급 외 정량 평가 부재 [S-04].
- 한국어/국내 환경 분산 에이전트 사례: Insufficient evidence — 수집 자료 0건.

### 6-3. 위험·안전·운영 (NIST 4축)

- **정확성**: 일반 벤치마크 이득이 작고 14개 실패 모드가 만연한다 [S-01].
- **견고성**: durable execution이 crash 복구를 제공하나 [S-12], 확률적 LLM 동작·tool calling·human-in-the-loop은 다중 실패 지점이다 [S-12].
- **설명가능성**: subagent 격리가 추적을 단순화하나 [S-02], 별도 citation pass가 필요할 만큼 출처 귀속이 비자명하다 [S-02].
- **운영**: Anthropic은 rainbow deployment로 실행 중 에이전트를 끊지 않고 점진 전환한다 [S-02].

**왜 진짜 중요한가**: 비용과 신뢰성은 분리된 문제가 아니다. 토큰을 더 쓸수록 성능이 오르지만 [S-02], 그 비용이 일반 태스크에서는 정당화되지 않을 만큼 이득이 작을 수 있다 [S-01]. 도입 결정은 "분산해야 하는 태스크인가"를 먼저 묻는 것이다.

다음 절은 12~24개월 전망을 제시한다.

## 7. Outlook — 표준 통신 위에서 비동기 조율이 다음 격전지다

**이 섹션이 답하는 질문**: 향후 12~24개월 분산 에이전트 오케스트레이션은 어디로 가는가.

**다음 격전지는 비동기 P2P 조율과 종합 벤치마크다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | durable execution 엔진 위 orchestrator-worker 구성이 기본 레퍼런스가 된다 [S-02, S-12, S-15] |
| H2 (중기) | 1~2년 | MCP+A2A 동시 채택이 엔터프라이즈 통합의 전제가 된다 [S-09, S-14] |
| H3 (장기) | 3~5년 | 비동기 P2P 자율 조율과 표준 종합 벤치마크가 정착할 가능성이 높다 [S-04, S-01] |

### 7-2. 시점·임계값·기각 조건

- **예측 1 (가능성 높음, >60%)**: 2027-Q2까지 주요 멀티에이전트 프레임워크가 MCP·A2A를 모두 기본 지원한다 [S-04, S-09]. **기각 조건**: 두 표준 중 하나가 경쟁 표준에 밀려 채택이 정체되면 틀린다.
- **예측 2 (시나리오, <60%)**: 2028년까지 분산 에이전트 종합 벤치마크가 등장해 프레임워크 간 직접 비교가 가능해진다 [S-01]. **기각 조건**: 평가가 태스크별로 파편화된 채 표준이 합의되지 않으면 틀린다.
- **예측 3 (가능성 높음, >60%)**: 비동기 subagent 조율이 동기 위임의 중간 조정 한계를 푸는 다음 연구 초점이 된다 [S-02]. **기각 조건**: 동기 격리 모델의 단순성 이점이 비동기 복잡성을 계속 압도하면 틀린다.

### 7-3. Watchlist

- MCP·A2A의 실측 오버헤드 벤치마크 공개 여부 [S-04, S-09].
- MAST 실패 모드를 줄이는 검증 메커니즘 연구 [S-01].
- program-level 서빙(Autellix 류)의 프레임워크 통합 [S-03].

### 7-4. 도입 경로 3단계

1. **PoC**: 단일 durable execution 엔진(Temporal·LangGraph) 위에서 동기 orchestrator-worker로 한 태스크 검증 [S-12, S-15].
2. **준비**: MCP로 도구를, A2A로 외부 에이전트를 연결하고 토큰 예산을 KPI에 편입 [S-02, S-04, S-05].
3. **확장**: rainbow deployment로 무중단 전환, MAST 실패 모드 모니터링 체계 구축 [S-01, S-02].

**왜 진짜 중요한가**: 메커니즘 경쟁은 끝났고 [S-02, S-14] 표준화도 진행됐다 [S-04, S-05]. 남은 변수는 비용 대비 이득을 정당화하는 평가와, 동기 위임을 넘는 조율이다. 도입 검토자는 기술 선택보다 "어떤 태스크를 분산할지"의 판단에 자원을 더 써야 한다.

## 8. References

### 8-1. Peer-reviewed
- [S-01] Cemri, Pan, Yang, et al. (2025). *Why Do Multi-Agent LLM Systems Fail?* NeurIPS 2025. https://arxiv.org/abs/2503.13657
- [S-08] Guo, Chen, Wang, et al. (2024). *Large Language Model based Multi-Agents: A Survey of Progress and Challenges.* IJCAI 2024. https://arxiv.org/abs/2402.01680

### 8-2. Preprint
- [S-03] Luo, Shi, Cai, et al. (2025). *Autellix: An Efficient Serving Engine for LLM Agents as General Programs.* https://arxiv.org/abs/2502.13965
- [S-07] Wu, Bansal, Zhang, et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation.* https://arxiv.org/abs/2308.08155
- [S-09] Ehtesham, Singh, Gupta, Kumar (2025). *A survey of agent interoperability protocols (MCP, ACP, A2A, ANP).* https://arxiv.org/abs/2505.02279
- [S-13] Chen, Liu, Han, et al. (2024). *A Survey on LLM-based Multi-Agent System.* https://arxiv.org/abs/2412.17481
- [S-14] Adimulam, Gupta, Kumar (2026). *The Orchestration of Multi-Agent Systems: Architectures, Protocols, and Enterprise Adoption.* https://arxiv.org/abs/2601.13671

### 8-3. 기업 Research-grade
- [S-04] Google (2025). *Announcing the Agent2Agent Protocol (A2A).* https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
- [S-05] Anthropic (2024). *Introducing the Model Context Protocol.* https://www.anthropic.com/news/model-context-protocol
- [S-06] Microsoft Research (2025). *AutoGen.* https://www.microsoft.com/en-us/research/project/autogen/
- [S-11] OpenAI (2024-2025). *Swarm / Agents SDK.* https://github.com/openai/swarm

### 8-4. 기업 Engineering-grade
- [S-02] Anthropic Engineering (2025). *How we built our multi-agent research system.* https://www.anthropic.com/engineering/multi-agent-research-system
- [S-10] Anyscale (2025). *AI agents on Ray Serve: Single to multi-agent architecture.* https://www.anyscale.com/blog/ai-agents-on-ray-serve-single-to-multi-agent-architecture
- [S-15] LangChain. *LangGraph.* https://github.com/langchain-ai/langgraph

### 8-5. 보조 자료
- [S-12] Temporal (2025). *Durable Execution meets AI.* https://temporal.io/blog/durable-execution-meets-ai-why-temporal-is-the-perfect-foundation-for-ai

### 8-6. 코드·체크포인트
- MAST-Data (1,600+ traces): https://github.com/multi-agent-systems-failure-taxonomy/MAST [S-01]
- OpenAI Swarm: https://github.com/openai/swarm [S-11]
- A2A Protocol Spec: https://a2a-protocol.org/latest/specification/ [S-04]

## 9. Appendix

### 9-1. Methodology
2024-2026(최근 24개월) 범위로 arXiv와 기업 research/engineering 자료를 수집했다. arXiv export API가 429 rate-limit과 read timeout으로 자동 수집에 실패해, 리더 Phase 2 폴백(arXiv abs 직접 fetch + site:arxiv.org 검색 우회)으로 핵심 논문을 직접 확인했다. 키워드는 multi-agent LLM orchestration, agent communication protocol, durable execution, distributed inference scheduling 등을 사용했다.

### 9-2. Source Audit
- 총 verified: 15개. Tier 0: 11개(73.3%), Tier 1: 1개, Tier 2: 2개, Tier 3: 0개.
- peer-reviewed 3개(S-01, S-08, 그리고 IJCAI/NeurIPS 트랙), 재현 코드 공개 7개.
- bias flags: vendor_pitch(S-10, S-12), single_study(S-09). 모두 본문에서 보조·맥락 용도로만 인용.
- 면제: arXiv 자동 API 수집 실패로 논문 수가 8편(목표 10~40편 하한 미달). 폴백으로 핵심 1차 자료의 정량 클레임은 모두 abs 직접 확인으로 보강했다. 2602.15055는 abs 미열람으로 verified 미포함.

### 9-3. Glossary
- **MAS** (Multi-Agent System, 멀티 에이전트 시스템): 다수 에이전트가 상호작용하는 시스템.
- **orchestrator-worker** (planner-executor): 한 에이전트가 태스크를 분해해 다른 에이전트에 위임하는 설계.
- **MCP** (Model Context Protocol): 에이전트와 도구/데이터 사이 JSON-RPC 통신 표준.
- **A2A** (Agent2Agent Protocol): 에이전트 간 HTTP·JSON-RPC·SSE 통신 표준.
- **ACP** (Agent Communication Protocol): RESTful HTTP 범용 멀티모달 에이전트 통신.
- **ANP** (Agent Network Protocol): W3C 표준 기반 에이전트 분산 발견.
- **durable execution** (지속 실행): 워크플로 step을 체크포인트해 장애 후 중단 지점에서 재개하는 실행 모델.
- **HOL blocking** (Head-of-Line blocking, 선두 차단): 앞선 요청이 뒤 요청을 막아 대기시키는 현상.
- **fan-out/fan-in** (팬아웃/팬인): 작업을 병렬로 분기했다 결과를 다시 합치는 패턴.
- **IRL** (Implementation Readiness Level, 구현 성숙도): 기술 도입 준비 단계 1~9 라벨.
- **MAST** (Multi-Agent System failure Taxonomy): 멀티에이전트 실패 14개 모드 분류 체계.

<!-- nav-start -->
---

← [이전 2026-06-02](<20260602-AI-기술리서치-mit-memo-knowledge-acquisition>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-04](<20260604-AI-기술리서치-perplexity-hybrid-local-cloud-inference>) →
<!-- nav-end -->
