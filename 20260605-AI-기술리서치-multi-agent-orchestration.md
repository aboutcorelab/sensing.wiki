# LLM 멀티에이전트 협업·오케스트레이션 시스템 — 단일 에이전트의 한계를 팀 구조로 넘는 법

*📅 2026-06-05*

---

## 1. Executive Summary

**멀티에이전트는 정확도를 올리는 대신 토큰을 15배 쓴다.**

**상황**: orchestrator-worker와 역할 기반 협업이 2025년 프로덕션 표준으로 자리잡았다 [S-05][S-17].
**판단**: 멀티에이전트는 만능이 아니라 비용-효익이 task에 따라 갈리는 조건부 선택지다 [S-05][S-01].
**액션**: 토큰 예산과 실패 모드를 먼저 측정하고 단일 에이전트 baseline과 비교한 뒤 도입을 결정한다.
**신뢰도**: 높음 — 1차 출처 13개(Tier 0), peer-reviewed 7개, 재현 코드 공개 9개.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 기준/출처 |
|------|------|---------------|-----|----------|
| 멀티에이전트 정확도 우위 | +90.2% | vs 단일 Claude Opus 4 | 6 | 2025-06, [S-05] |
| 토큰 소비 배율 | 약 15배 | vs 일반 chat | 6 | 2025-06, [S-05] |
| 성능 분산 설명력 (토큰) | 80% | BrowseComp 기준 | 6 | 2025-06, [S-05] |
| MetaGPT 코드생성 Pass@1 | 85.9~87.7% | vs 단일 에이전트 baseline | 5 | 2024, [S-03] |
| MAST 실패 모드 | 14개 / 3범주 | 7개 프레임워크 200+ task | 4 | 2025, [S-01] |
| 산업 채택 (CrewAI) | Fortune 500의 60% | 2024-10 대비 확대 | 7 | 2025, [S-17] |

IRL = Implementation Readiness Level (구현 성숙도 1~9). AutoGen·MetaGPT·CrewAI 등 오픈소스 구현과 표준 라이브러리 통합은 IRL 7, 프로덕션 사례가 누적된 orchestrator-worker는 IRL 6 수준이다.

### Top Findings

1. 협업 구조는 중앙형 orchestrator-worker와 분산형 대화 두 축으로 수렴했다 [S-02][S-05][S-11].
2. 역할 분담(role-based)이 협업 전략의 사실상 표준이 됐다 [S-03][S-06][S-17].
3. 멀티에이전트는 정확도를 올리지만 토큰 비용이 비선형으로 증가한다 [S-05].
4. 평가가 단일 에이전트에서 협업 품질 측정으로 이동 중이다 [S-07][S-08].
5. 상호운용 표준이 MCP(vertical)·A2A(horizontal) 2층으로 표준화되고 있다 [S-13][S-14].

### Key Insights

- **[연구]** 멀티에이전트 실패의 다수가 모델 능력이 아니라 시스템 설계·에이전트 간 정렬에서 발생한다 [S-01].
- **[엔지니어링]** 토큰 예산이 성능을 좌우하므로 비용 상한을 먼저 설계해야 한다 [S-05].
- **[조직]** 도입 결정은 단일 에이전트 baseline 비교 없이는 정당화하기 어렵다 [S-05][S-01].

---

## 2. Background & Context — 단일 에이전트의 컨텍스트 한계가 팀 구조를 불렀다

이 섹션은 "왜 지금 멀티에이전트인가"에 답한다.

**한 에이전트가 다 못 하는 일을 팀으로 쪼갠다.**

### 2-1. 정의와 범위

LLM 멀티에이전트 시스템(MAS, Multi-Agent System)은 복수의 LLM 기반 에이전트가 조정·협업해 단일 task를 집합적으로 푸는 시스템이다 [S-04]. 협업 메커니즘은 다섯 축으로 명세된다 [S-04].

- actors: 참여 에이전트
- types: cooperation, competition, coopetition
- structures: peer-to-peer, centralized, distributed
- strategies: role-based, model-based
- coordination protocols: 조정 규약

오케스트레이션(orchestration)은 이 중 누가 언제 무엇을 하는지 결정하는 조정 계층을 가리킨다 [S-11]. 에이전트(agent)는 OpenAI Agents SDK 정의로 system prompt와 함수 목록의 묶음이며, handoff는 다른 에이전트를 반환하는 함수로 제어권을 넘긴다 [S-11].

### 2-2. 등장 배경과 시간선

분야의 출발점은 2023년 소프트웨어 개발 협업이었다. ChatDev가 chat chain으로 waterfall(설계·코딩·테스트·문서)을 구현했고 [S-06], MetaGPT가 SOP를 prompt sequence로 인코딩했으며 [S-03], AutoGen이 대화형 멀티에이전트 추상화를 정립했다 [S-02]. 같은 시기 AgentBench가 단일 에이전트 평가 표준을 제시했다 [S-08].

2024년에는 서베이가 분야를 정리하며 memory·alignment·orchestration·evaluation을 도전 과제로 지목했다 [S-10][S-09]. 표준화도 시작돼 MCP가 2024-11 도입됐다 [S-14]. 2025년에는 OpenAI Agents SDK가 프로덕션용으로 공개되고 [S-11], A2A가 50+ 파트너와 함께 발표됐으며 [S-13], Anthropic이 orchestrator-worker 프로덕션 사례를 공개했다 [S-05].

**왜 진짜 중요한가**: 멀티에이전트는 모델을 키우는 대신 시스템을 구조화해 능력을 확장하는 접근이다. 단일 모델의 컨텍스트·도구 한계를 역할 분담과 병렬화로 우회한다 [S-05][S-03]. 이 전환은 "더 큰 모델"에서 "더 나은 조정"으로 경쟁 축을 옮긴다.

다음 섹션은 이 조정이 내부에서 어떻게 동작하는지 본다.

---

## 3. Technical Deep Dive — orchestrator-worker가 협업의 기본 골격이 됐다

이 섹션은 "멀티에이전트가 내부에서 어떻게 조정되는가"에 답한다.

**lead가 쪼개고, worker가 병렬로 푼다.**

### 3-1. 핵심 메커니즘: orchestrator-worker와 handoff

대표 패턴은 lead agent가 쿼리를 분석해 전략을 세우고 subagent를 병렬 spawn하는 orchestrator-worker다 [S-05]. 각 subagent가 독립적으로 도구를 쓰고 결과를 lead에게 반환하면 lead가 종합한다 [S-05]. Anthropic 시스템은 단순 사실 확인에 1 에이전트, 직접 비교에 2~4 subagent, 복잡 research에 10+ subagent를 배정하는 effort scaling 가이드를 둔다 [S-05].

```
                  User Query
                      │
                      ▼
        ┌──────────────────────────┐
        │   Lead Agent (Orchestr.) │  ── 전략 수립·task 분해
        └────────────┬─────────────┘
                     │ spawn (병렬 3~5)
        ┌────────────┼─────────────┬───────────┐
        ▼            ▼             ▼           ▼
   [Subagent 1] [Subagent 2]  [Subagent 3] ... [Subagent N]
   tool×3 동시   tool×3 동시    tool×3 동시
        │            │             │           │
        └────────────┴──── results ┴───────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │   Lead Agent (Synthesis) │  ── 종합·최종 응답
        └──────────────────────────┘
```

조정의 다른 축은 명시적 handoff다. OpenAI Agents SDK에서 handoff는 다른 에이전트를 반환하는 함수이고, 호출 시 전체 메시지 히스토리가 새 에이전트로 전달돼 맥락이 유지된다 [S-11]. 이 SDK는 Swarm의 두 primitive(Agent, handoff)를 계승하고 guardrails·tracing·TypeScript를 더해 프로덕션화했다 [S-11][S-12]. AutoGen은 또 다른 방식으로, 중앙 Group Chat Manager가 다음 화자를 선택하는 대화형 조정을 쓴다 [S-18].

### 3-2. 분류 체계 (taxonomy)

협업 구조는 structures 축으로 centralized, peer-to-peer, distributed로 나뉜다 [S-04]. 통신 방식은 프레임워크마다 다르다. MetaGPT는 자연어 대화 대신 구조화 문서·다이어그램으로 통신하고 [S-03], ChatDev는 chat chain으로 무엇을 통신할지, communicative dehallucination으로 어떻게 통신할지를 규정한다 [S-06]. 전략 축에서는 역할 기반(role-based)이 다수 프레임워크의 공통 설계로, MetaGPT의 SOP 역할, ChatDev의 waterfall 역할, CrewAI의 Crews가 모두 여기에 속한다 [S-03][S-06][S-17][S-04].

- **[연구]** 최적 통신 형식(자연어 대화 vs 구조화 문서)이 task별로 갈리며 일반 해법은 미정이다 [S-03][S-06].
- **[엔지니어링]** 역할 분담은 프롬프트 설계 문제로 환원되므로 SOP·역할 명세 품질이 결과를 좌우한다 [S-03].

### 3-3. 구현 고려사항: 토큰·상호운용·라이선스

가장 큰 구현 변수는 토큰 경제성이다. 멀티에이전트는 일반 chat 대비 약 15배 토큰을 소비하며, 이 비용이 성능 분산의 80%를 설명한다 [S-05]. 따라서 병렬화와 도구 효율이 직접 비용에 연결된다. 병렬 실행(subagent 3~5 + subagent당 도구 3+ 동시)이 복잡 쿼리 research 시간을 최대 90% 단축했고, tool description을 다시 쓰는 것만으로 task 완료 시간이 40% 줄었다 [S-05].

상호운용은 2층으로 표준화된다. MCP(Model Context Protocol)는 단일 에이전트를 외부 도구·데이터에 연결하는 vertical 표준이고 [S-14], A2A(Agent2Agent)는 에이전트끼리 능력을 발견·위임하는 horizontal 표준이다 [S-13]. 둘은 상호 보완해 상호운용 스택을 구성한다 [S-13][S-14][S-15].

| 구현 변수 | 고려사항 | 출처 |
|----------|----------|------|
| 토큰 예산 | chat 대비 약 15배, 성능 분산 80% 설명 | [S-05] |
| 병렬화 | subagent 3~5 + 도구 3+ 동시 → 시간 90% 단축 | [S-05] |
| 도구 명세 | tool description 재작성으로 완료 40% 단축 | [S-05] |
| 상호운용 | MCP(vertical) + A2A(horizontal) | [S-13][S-14] |
| 라이선스 | AutoGen·MetaGPT·ChatDev·Swarm 오픈소스 코드 공개 | [S-02][S-03][S-06][S-12] |

**왜 진짜 중요한가**: orchestrator-worker는 "더 똑똑한 한 모델"이 아니라 "잘 조정된 여러 호출"로 능력을 끌어올린다. 그 대가가 토큰이며, 비용 구조를 이해하지 못한 도입은 효익 없이 지출만 키운다 [S-05].

다음 섹션은 이 구조가 벤치마크에서 실제로 무엇을 보이는지 본다.

---

## 4. Benchmarks & Evaluation — 평가가 단일에서 협업 품질로 이동했다

이 섹션은 "멀티에이전트를 어떻게 측정하는가"에 답한다.

**graph 구조가 협업 토폴로지에서 앞섰다.**

### 4-1. SOTA 비교 표

| 시스템 / 벤치 | 메트릭 | 점수 | 기준 시점 | 출처 |
|---------------|--------|------|----------|------|
| Anthropic orchestrator-worker | 단일 대비 우위 | +90.2% | 2025-06 | [S-05] |
| Anthropic orchestrator-worker | 토큰 분산 설명력 | 80% | 2025-06 | [S-05] |
| MetaGPT | 코드생성 Pass@1 | 85.9 / 87.7% | 2024 | [S-03] |
| MultiAgentBench | 최적 토폴로지 | graph | 2025-03 | [S-07] |
| MultiAgentBench | cognitive planning 효과 | +3pp milestone | 2025-03 | [S-07] |
| AgentBench | 평가 환경 수 | 8 / 27+ LLM | 2024 | [S-08] |

### 4-2. 비교 매트릭스 — 프레임워크별 조정·통신·상태

| 프레임워크 | 조정 방식 | 통신 형식 | 상태 | 라이선스 | 출처 |
|-----------|-----------|----------|------|----------|------|
| AutoGen | 중앙 Group Chat Manager | 자연어 대화 | 대화 히스토리 | 오픈소스 | [S-02][S-18] |
| MetaGPT | SOP 역할 파이프라인 | 구조화 문서·다이어그램 | 문서 기반 | 오픈소스 | [S-03] |
| ChatDev | waterfall chat chain | 자연어 대화 | 단계별 | 오픈소스 | [S-06] |
| OpenAI Agents SDK | handoff / agents-as-tools | 메시지 히스토리 전달 | stateful | 프로덕션 SDK | [S-11] |
| OpenAI Swarm | handoff | 함수 반환 | stateless | 오픈소스(교육용) | [S-12] |
| CrewAI | 역할 기반 Crews + Flows | 역할 메시지 | 이벤트 기반 | 상용+오픈 | [S-17] |
| LangGraph | graph 상태형 워크플로 | 그래프 노드 | stateful | 오픈소스 | [S-18] |

### 4-3. 재현성 평가

평가 자산의 공개 수준은 양호하다. MAST는 1,600+ 주석 trace의 MAST-Data와 LLM-as-a-Judge 파이프라인을 공개했고 [S-01], MultiAgentBench는 코드·데이터를 공개했다 [S-07]. AutoGen·MetaGPT·ChatDev·AgentBench·Swarm은 코드를 공개해 재현 기반을 제공한다 [S-02][S-03][S-06][S-08][S-12]. 다만 프레임워크 횡단으로 동일 task·동일 메트릭의 직접 정량 비교는 아직 표준화되지 않았다 — 이 부분은 Insufficient evidence.

**왜 진짜 중요한가**: 평가가 "에이전트가 task를 풀었는가"에서 "에이전트들이 잘 협업했는가"로 넘어갔다 [S-07]. milestone KPI와 실패 taxonomy는 협업 품질을 분해 가능한 신호로 만들어, 디버깅 대상을 모델에서 시스템 설계로 옮긴다 [S-01][S-07].

다음 섹션은 이 기술이 학계와 산업에서 어디까지 채택됐는지 본다.

---

## 5. Adoption — 학계와 산업이 함께 끌어올렸다

이 섹션은 "누가 얼마나 쓰는가"에 답한다.

**CrewAI는 Fortune 500의 60%가 쓴다고 보고됐다.**

### 5-1. 학계 채택

서베이가 빠르게 누적됐다. 협업 메커니즘 5축 taxonomy [S-04], 통신 중심 서베이 [S-16], 진척·도전 서베이 [S-10]가 2024~2025년에 분야 지형을 정리했다. 평가 쪽은 단일(AgentBench) [S-08]에서 협업(MultiAgentBench) [S-07], 실패 분석(MAST) [S-01]으로 확장됐고, MAST는 NeurIPS 2025 spotlight로 채택됐다 [S-01].

### 5-2. 산업 채택

프레임워크와 표준은 산업에 거의 동시에 들어왔다. CrewAI는 seed와 Series A 합산 1,800만 달러를 조달했고(Insight Partners 리드) Fortune 500의 60% 채택으로 보도됐다 [S-17]. LangGraph는 LinkedIn·Uber 등 400+ 프로덕션에서 사용되고, Microsoft는 AutoGen과 Semantic Kernel을 통합했다 [S-18]. 상호운용 표준 A2A에는 Atlassian·Salesforce·SAP·ServiceNow 등 50+ 기술 파트너가 참여했다 [S-13]. Anthropic은 자사 research 제품에 orchestrator-worker를 프로덕션 적용했다 [S-05].

- **[조직]** 도입 경로는 단일 프레임워크 표준화로 단순해지는 중이다(Microsoft 통합, LangGraph 추천) [S-18].
- **[엔지니어링]** 표준 프로토콜(MCP·A2A) 채택은 벤더 종속을 줄이는 결정이 된다 [S-13][S-14].

### 5-3. 성숙도(Hype Cycle) + IRL 종합

성숙도는 회복기에 진입했다. 오픈소스 구현과 표준 라이브러리 통합(AutoGen·CrewAI·LangGraph)은 IRL 7이고 [S-02][S-17][S-18], 프로덕션 사례가 누적된 orchestrator-worker는 IRL 6이다 [S-05]. 실패 taxonomy [S-01]와 표준 프로토콜 [S-13][S-14]의 등장은 과열기를 지나 운영 가능성을 검증하는 회복기의 신호다.

**왜 진짜 중요한가**: 산업 채택 수치 중 일부(60% Fortune 500, 400+ 프로덕션)는 벤더·요약 매체 출처라 1차 검증에 한계가 있다 [S-17][S-18]. 그러나 표준 프로토콜과 대형 벤더 통합은 1차 출처로 확인되며, 이는 분야가 실험을 넘어 인프라화 단계에 들어섰음을 가리킨다 [S-13][S-14].

다음 섹션은 이 채택을 가로막는 한계를 본다.

---

## 6. Limitations & Open Problems — 실패의 다수는 모델이 아니라 시스템 설계다

이 섹션은 "무엇이 아직 안 되는가"에 답한다.

**14개 실패 모드의 뿌리는 조정에 있다.**

### 6-1. 명시된 한계

MAST는 7개 프레임워크·200+ task 분석에서 14개 실패 모드를 3범주로 정리했다 [S-01]. 범주는 system design issues, inter-agent misalignment, task verification이며, 다수 실패가 모델 능력이 아니라 시스템 설계와 에이전트 간 정렬에서 발생한다 [S-01]. AgentBench는 단일 에이전트 평가에 한정돼 협업 동역학을 담지 못한다 [S-08].

### 6-2. 미해결 문제

서베이가 공통으로 지목하는 미해결 문제는 task allocation 최적화, iterative debate를 통한 robust reasoning, layered context 관리, memory다 [S-09]. 더 넓게는 memory·alignment·orchestration·evaluation이 분야 도전 과제로 남는다 [S-10]. 장기 메모리·상태 지속성의 표준 해법은 문제로만 지목됐을 뿐 검증된 해법은 Insufficient evidence다 [S-09][S-10].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

- 정확성: 멀티에이전트 우위는 조건부이며, 토큰이 부족하거나 설계가 부실하면 실패가 광범위하게 발생한다 [S-01][S-05].
- 견고성: inter-agent misalignment가 14개 실패 모드의 한 범주를 차지한다 [S-01].
- 설명가능성: milestone KPI·실패 taxonomy가 협업 품질을 분해 가능하게 만들지만 아직 표준화 초기다 [S-07][S-01].
- 운영: 약 15배 토큰 비용은 운영 경제성의 핵심 제약이다 [S-05]. 멀티에이전트 보안·prompt injection 전파의 정량 데이터는 본 수집 범위에서 Insufficient evidence.

**왜 진짜 중요한가**: 실패가 모델이 아니라 시스템 설계에서 나온다는 발견은 투자 방향을 바꾼다 [S-01]. 더 큰 모델이 아니라 더 나은 조정·검증·명세가 다음 개선 여지다.

다음 섹션은 향후 12~24개월 전망을 본다.

---

## 7. Outlook — 조정·표준·비용이 다음 경쟁 축이다

이 섹션은 "다음에 무엇이 올까"에 답한다.

**상호운용 표준이 프레임워크 경쟁을 재편한다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 프레임워크 통합·표준화 지속, MCP·A2A 채택 확대 [S-13][S-18] |
| H2 (중기) | 1~2년 | 협업 품질 벤치마크 표준화, 실패 taxonomy 기반 디버깅 도구화 [S-07][S-01] |
| H3 (장기) | 3~5년 | 비용-효익 곡선 정립, 자율 조정 학습으로 수동 오케스트레이션 일부 대체(시나리오) |

### 7-2. 예측 (시점·임계값·기각 조건)

- 예측 1(가능성 높음, >60%): 2026-Q4까지 MCP·A2A 중 하나 이상이 주요 멀티에이전트 프레임워크의 기본 상호운용 레이어로 채택된다. 기각 조건: 두 표준 모두 주요 프레임워크 기본값에 들지 못하면 틀린 것 [S-13][S-14].
- 예측 2(시나리오, <60%): 2027-Q2까지 프레임워크 횡단 동일 task·동일 메트릭 표준 벤치마크가 공개돼 정량 비교가 가능해진다. 기각 조건: 표준 벤치마크가 부재하면 틀린 것 [S-07].
- 검증 시점: 2026-Q4, 2027-Q2.

### 7-3. Watchlist

- 프레임워크 횡단 토큰 비용-정확도 표준 곡선의 등장 여부 [S-05].
- MAST류 실패 taxonomy의 도구화·자동 진단 통합 [S-01].
- MCP·A2A 채택률과 벤더 종속 완화 효과 [S-13][S-14].

### 7-4. 도입 경로 3단계

1. PoC: 단일 에이전트 baseline을 먼저 측정하고 토큰 예산을 설정한다 [S-05].
2. 준비: 역할·SOP·도구 명세를 설계하고 실패 모드를 MAST로 점검한다 [S-03][S-01].
3. 확장: orchestrator-worker로 병렬화하고 MCP·A2A로 상호운용을 표준화한다 [S-05][S-13][S-14].

회고: 본 리포트는 해당 주제 첫 발행으로 회고 대상 이전 예측이 없다. 다음 재방문 시 7-2 예측을 회고 표로 검증한다.

**왜 진짜 중요한가**: 경쟁 축이 "어떤 프레임워크인가"에서 "어떤 표준 위에 올리는가"로 이동한다 [S-13][S-18]. 표준을 일찍 정하는 조직이 전환 비용을 줄인다.

---

## 8. References

### 8-1. Peer-reviewed
- [S-01] Cemri et al. "Why Do Multi-Agent LLM Systems Fail?" NeurIPS 2025 D&B (spotlight). https://arxiv.org/abs/2503.13657
- [S-02] Wu et al. "AutoGen." COLM 2024. https://arxiv.org/abs/2308.08155
- [S-03] Hong et al. "MetaGPT." ICLR 2024. https://arxiv.org/abs/2308.00352
- [S-06] Qian et al. "ChatDev." ACL 2024. https://arxiv.org/abs/2307.07924
- [S-07] Zhu et al. "MultiAgentBench." ACL 2025. https://arxiv.org/abs/2503.01935
- [S-08] Liu et al. "AgentBench." ICLR 2024. https://arxiv.org/abs/2308.03688
- [S-10] Guo et al. "LLM based Multi-Agents: Progress and Challenges." IJCAI 2024. https://arxiv.org/abs/2402.01680

### 8-2. Preprint
- [S-04] Tran et al. "Multi-Agent Collaboration Mechanisms: A Survey of LLMs." https://arxiv.org/abs/2501.06322
- [S-09] Han et al. "LLM Multi-Agent Systems: Challenges and Open Problems." https://arxiv.org/abs/2402.03578
- [S-15] Ehtesham et al. "From Glue-Code to Protocols: A2A and MCP Integration." https://arxiv.org/abs/2505.03864
- [S-16] Yan et al. "Beyond Self-Talk: Communication-Centric Survey." https://arxiv.org/abs/2502.14321

### 8-3. 기업 Research-grade
- [S-05] Anthropic Engineering. "How we built our multi-agent research system." 2025-06-13. https://www.anthropic.com/engineering/multi-agent-research-system
- [S-11] OpenAI. "Orchestration and handoffs — Agents SDK." 2025-03. https://developers.openai.com/api/docs/guides/agents/orchestration
- [S-13] Google Developers. "Announcing the Agent2Agent Protocol (A2A)." 2025-04-09. https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
- [S-14] Anthropic. "Introducing the Model Context Protocol." 2024-11-25. https://www.anthropic.com/news/model-context-protocol

### 8-4. 기업 Engineering-grade / 보조
- [S-17] SiliconANGLE. "CrewAI closes $18M funding round." 2024-10-22. https://siliconangle.com/2024/10/22/agentic-ai-startup-crewai-closes-18m-funding-round/
- [S-18] langcopilot. "Top Multi-Agent AI Frameworks 2025-2026." 2025-11-01. https://langcopilot.com/posts/2025-11-01-top-multi-agent-ai-frameworks-2024-guide

### 8-5. 코드·체크포인트
- [S-12] OpenAI. "openai/swarm." https://github.com/openai/swarm
- [S-01] MAST 데이터셋·코드. https://github.com/multi-agent-systems-failure-taxonomy/MAST

---

## 9. Appendix

### 9-1. Methodology
키워드 트리(primary: LLM Multi-Agent System, Agent Orchestration, Multi-Agent Collaboration, Agentic Workflow; year_range 2023~2026)로 arXiv와 기업 기술 자료를 수집했다. arXiv API가 수집 시점 rate-limit(429/503)으로 응답 불가해, 오류 처리 절차에 따라 WebSearch 기반 arXiv 탐색으로 폴백하고 각 논문의 arxiv_id·제목·연도·venue·핵심 수치를 검색 결과와 URL GET으로 교차 검증했다. 총 18개 출처를 verifiable·tier·authority_score·reproducible로 평가했다.

### 9-2. Source Audit
- Tier 분포: Tier 0 = 13개(72%), Tier 1 = 0, Tier 2 = 2개, Tier 3 = 1개.
- source_type: peer_reviewed 7, preprint 4, research_blog 4, engineering_blog 2, unknown 1.
- reproducible: 9개.
- conflicts of interest: 산업 채택 수치([S-17][S-18])는 벤더·요약 매체 출처로 1차 검증 제한. bias_flags: [S-08] selection_bias, [S-18] single_study.
- 면제 사유: 프레임워크 횡단 동일 조건 정량 비교는 표준 부재로 Insufficient evidence 처리.

### 9-3. Glossary
- LLM (Large Language Model, 대규모 언어 모델): 대규모 텍스트로 학습한 언어 모델.
- MAS (Multi-Agent System, 멀티에이전트 시스템): 복수 에이전트가 협업해 task를 푸는 시스템.
- orchestration (오케스트레이션): 누가 언제 무엇을 할지 결정하는 조정 계층.
- handoff (핸드오프): 한 에이전트가 다른 에이전트에게 제어권을 넘기는 함수.
- SOP (Standardized Operating Procedure, 표준 운영 절차): 역할별 작업 순서를 명문화한 절차.
- MCP (Model Context Protocol): 에이전트-도구 연결 vertical 표준.
- A2A (Agent2Agent Protocol): 에이전트 간 협업 horizontal 표준.
- IRL (Implementation Readiness Level, 구현 성숙도): 도입 성숙도 1~9 라벨.
- MAST (Multi-Agent System Failure Taxonomy): 멀티에이전트 실패 분류 체계.
- Pass@1: 첫 시도 정답 비율 코드생성 메트릭.
- milestone KPI: 협업 단계별 달성도를 측정하는 핵심 성과 지표.

<!-- nav-start -->
---

← [이전 2026-06-05](<20260605-AI-기술리서치-claude-agent-teams>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-06](<20260606-AI-기술리서치-agent-team-self-organizing-distributed-orchestration>) →
<!-- nav-end -->
