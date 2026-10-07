# 에이전트 팀 구성 기술 — 자기조직화와 분산 오케스트레이션

*📅 2026-06-06 · 🔖 multi-agent, orchestration, self-organization, distributed-coordination, agent-team*

---

> 다수의 자율 에이전트를 하나의 협업 팀으로 묶는 메커니즘·아키텍처·역할 분배·통신·조정 기법에 대한 상세 기술 리서치. 단일 에이전트 능력이 아니라 "팀을 구성하는 기술" 자체를 다룬다.

## 1. Executive Summary

**에이전트 팀 구성의 본질은 모델 선택이 아니라 조정 메커니즘 선택이다.**

**상황**: 중앙 오케스트레이터형(orchestrator-worker)이 프로덕션 사례로 안착했고, 분산 합의·희소 통신 토폴로지가 2026년 들어 정밀 연구 단계로 진입했다 [S-01][S-09][S-11].
**판단**: 팀 구성 기술은 정확성을 주는 중앙 집중과 자율성을 주는 분산 사이의 트레이드오프 공간이며, 단일 정답 아키텍처는 없다 [S-08][S-12].
**액션**: 도입 검토자는 태스크의 의존성 구조와 추적 요구를 먼저 정의한 뒤 조정 토폴로지를 역으로 선택하라.
**신뢰도**: 중간 — 1차 출처 9개(Tier 0), peer-reviewed 4개, 재현 코드 공개 6개. 단 조정 메커니즘 자체의 표준 벤치마크는 부재 [S-08].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| 멀티 에이전트 vs 단일 에이전트 내부 리서치 평가 | +90.2% | 신규 운영 보고 (vs single-agent Opus 4) | 6 | 2025-06, [S-01] |
| 토큰 사용량 (멀티 에이전트 vs 단일 챗) | 약 15배 | 비용 상한 신호 | 6 | 2025-06, [S-01] |
| Multiagent Debate 추론 정확도 (MMLU) | 63.9 → 71.1 | +7.2 pp (vs 단일 에이전트) | 4 | 2023-05, [S-07] |
| MetaGPT 코드 생성 (HumanEval Pass@1) | 85.9% | SOP 조립라인 (vs chat 기반 MAS) | 4 | 2023-08, [S-06] |
| Fully-connected 통신 비용 증가 | 약 O(N²) | 희소 토폴로지로 완화 대상 | 4 | 2026-06, [S-11] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| A2A 프로토콜 지지 조직 수 | 150+ (2026-04 기준) | [S-15] |

### Key Insights

- **[연구]** 조정 메커니즘 자체를 직접 평가하는 표준 벤치마크가 없어, 통신 효율·역할 분배 품질·내결함성은 여전히 간접 측정에 머문다 [S-08].
- **[엔지니어링]** 통신 비용이 fully-connected에서 약 제곱으로 늘어나므로, 토폴로지 희소화가 팀 규모 확장의 1차 레버다 [S-11].
- **[조직]** 멀티 에이전트는 토큰을 약 15배 쓰므로, 고가치 태스크에 한정해 도입 경계를 그어야 한다 [S-01].

**Top Findings**

- 동작 흐름은 태스크 분해 → 역할/에이전트 할당 → 통신 → 조정·합의 → 결과 통합의 5단계로 일반화된다 [S-01][S-05][S-06].
- 중앙 집중은 추적·정확성에서, 분산은 지연·자율성에서 우위다. 하나의 축으로 환원되지 않는다 [S-12][S-13].
- 에이전트를 더 넣을수록 좋아진다는 가정은 거짓이다. 비단조 스케일링이며 보편 최적 팀 크기는 없다 [S-08].
- 구조화된 통신(공유 메시지 풀·Agent Card)이 자유 대화보다 정보 열화가 작다 [S-02][S-06].

## 2. Background & Context

이 섹션은 "에이전트 팀이란 정확히 무엇이고, 왜 지금 다시 중요해졌는가"에 답한다.

**팀을 만드는 기술은 40년 된 분산 AI 문제의 LLM 재림이다.**

### 2-1. 정의와 범위

에이전트 팀(agent team)은 각자 도구·상태·목표를 가진 다수의 자율 에이전트를 단일 협업 단위로 묶는 시스템이다 [S-05][S-12]. 본 리포트의 초점은 개별 에이전트의 추론 능력이 아니라, 이들을 "팀"으로 만드는 **구성 기술** — 역할 분배(role allocation), 통신(communication), 조정·합의(coordination·consensus) — 에 있다 [S-01][S-06].

두 핵심 용어를 NIST 스타일로 명세한다. **자기조직화(self-organization)** 는 중앙의 사전 설계 없이 역할·구조가 런타임에 결정되거나 창발하는 성질이다 [S-01]. **분산 오케스트레이션(distributed orchestration)** 은 단일 중앙 컨트롤러에 의존하지 않고 조정·라우팅·합의를 수행하는 제어 방식이다 [S-12]. 현재의 LLM 에이전트 팀 다수는 lead agent가 하위 에이전트를 동적으로 생성하는 "약한 자기조직화" 수준이며, 중앙 lead 없는 완전 분산 창발은 연구 단계다 [S-01][S-09].

약어: MAS (Multi-Agent System, 멀티 에이전트 시스템) · SOP (Standard Operating Procedure, 표준 운영 절차) · A2A (Agent2Agent, 에이전트 간 통신 프로토콜) · MCP (Model Context Protocol, 모델-도구 연결 프로토콜) · LLM (Large Language Model, 대규모 언어 모델) · pub-sub (publish-subscribe, 발행-구독).

### 2-2. 등장 배경과 시간선

**팀 구성 기법의 토대는 1980년대 분산 인공지능에서 이미 정립됐다.** Contract Net Protocol(1980)은 노드들이 announcement-bid-award 협상으로 태스크를 분산 할당하는 시초였고 [S-03], Blackboard Architecture(1985)는 독립 지식원이 공유 메모리를 기회주의적으로 읽고 쓰는 조정 모델을 정의했다 [S-04]. 이 두 패러다임 — 시장 기반 입찰과 공유 메모리 — 은 오늘날 LLM 에이전트 팀의 직접 조상이다.

LLM이 도구 사용·계획 능력을 갖추면서 이 문제가 재점화됐다. 2023년 Multiagent Debate(합의·토론) [S-07], AutoGen(대화형 조정) [S-05], MetaGPT(SOP 조립라인) [S-06]가 연달아 등장했다. 2025년에는 Google A2A 프로토콜이 크로스벤더 분산 상호운용을 표준화하려 했고 [S-02], Anthropic이 orchestrator-worker를 프로덕션 리서치 시스템으로 보고했다 [S-01]. 2026년 들어 연구는 토폴로지·메모리·스케일링·희소 통신을 정밀하게 해부하는 단계로 이동했다 [S-08][S-09][S-10][S-11].

**왜 진짜 중요한가**: 단일 에이전트의 컨텍스트·도구 한계가 드러났다. 능력 확장의 다음 레버는 "더 큰 모델"에서 "더 나은 팀 구성"으로 옮겨가는 중이다. 그러나 그 토대는 새 발명이 아니라 40년 된 분산 AI 문제의 재해석이며, 과거 교훈(통신 비용·합의 난점)이 그대로 재발한다 [S-03][S-11]. 다음 섹션은 이 팀 구성이 실제로 어떻게 동작하는지 분해한다.

## 3. Technical Deep Dive [정성-기반] — 조정 토폴로지가 팀의 모든 성질을 결정한다

이 섹션은 "에이전트 팀이 내부적으로 어떻게 동작하며, 어떤 구성요소로 이루어지는가"에 답한다. 본 주제는 조정 메커니즘 자체를 정량화하는 표준 벤치마크가 부재하므로 [정성-기반]으로 다루되, 특징(구성요소 분해)·설명(동작 흐름)·차이점(접근 비교) 3축 깊이는 그대로 강제한다.

**팀의 정확성·지연·내결함성은 전부 통신 토폴로지에서 갈린다.**

### 3-1. 팀 구성의 5대 구성요소는 분해와 통신에서 결판난다

에이전트 팀의 동작은 다섯 구성요소로 분해된다 [S-01][S-05][S-06][S-12].

- **태스크 분해 (task decomposition)**: 단일 목표를 하위 태스크로 쪼갠다. Anthropic lead agent는 쿼리를 분석해 전략을 세우고 하위 태스크를 정의한다 [S-01]. MetaGPT는 PRD → 시스템 설계 → 구현 → 테스트의 SOP 단계로 고정 분해한다 [S-06].
- **역할/에이전트 할당 (role allocation)**: 하위 태스크를 에이전트에 매핑한다. 정적 SOP 역할(Product Manager·Architect·Engineer·QA) [S-06]부터 lead agent의 런타임 동적 spawn [S-01], 입찰 기반 할당 [S-03]까지 스펙트럼이 넓다.
- **통신 (communication)**: 에이전트 간 정보 교환 채널이다. 공유 메시지 풀의 pub-sub [S-06], 그래프 공유 상태 [S-12], Agent Card 기반 원격 호출 [S-02]이 대표적이다.
- **조정·합의 (coordination·consensus)**: 충돌·중복을 해소하고 의견을 수렴한다. 중앙 라우팅 [S-01], 직접 handoff [S-13], 다중 라운드 토론 투표 [S-07]가 있다.
- **결과 통합 (result aggregation)**: 부분 산출물을 최종 결과로 합친다. lead agent가 하위 에이전트 결과를 모아 종합한다 [S-01].

각 구성요소의 설계 선택이 누적되어 팀의 성질을 만든다. 동작 흐름을 중앙 집중형(orchestrator-worker)으로 시각화하면 다음과 같다 [S-01].

```
                User Query
                    │
                    ▼
        ┌───────────────────────┐
        │   Lead Agent           │  ── 태스크 분해 + 전략 수립
        │   (Orchestrator)       │
        └───────────┬───────────┘
        spawn │ task spec  │ (objective, format, tools, boundary)
       ┌──────┼──────┬──────┼──────┐
       ▼      ▼      ▼      ▼      ▼
   [Sub 1][Sub 2][Sub 3]  ...  [Sub N]   ── 병렬 실행 (synchronous)
       │      │      │      │      │
       └──────┴── results ─┴──────┘
                    │  (external memory / filesystem 경유)
                    ▼
        ┌───────────────────────┐
        │   Lead Agent           │  ── 결과 통합 → 최종 답
        └───────────────────────┘
```

이 흐름의 핵심 특징은 **동기 실행(synchronous)** 이다. lead agent가 하위 에이전트 코호트의 완료를 기다린 뒤 진행하므로 조정이 단순해지지만 병목이 생긴다 [S-01]. 토큰 비용을 줄이려 결과를 외부 메모리·파일시스템으로 흘려보내는 점도 특징적이다 [S-01].

분산 합의형의 동작은 시퀀스로 표현된다 [S-07][S-09].

```
Round 0:  Agent A ─답안 a0    Agent B ─답안 b0    Agent C ─답안 c0
              │                  │                  │
              └──── 토폴로지 따라 이웃 답안 교환 ────┘
Round 1:  A: (b0,c0 보고 갱신)→a1   B:→b1   C:→c1
              │                  │                  │
              └──── 다시 교환 (희소 토폴로지면 일부만) ────┘
Round k:  수렴(consensus) 또는 분열(fragment/polarize)
              │
              ▼
        다수결 / 신뢰 가중 집계 → 최종 답
```

여기서 결정적 변수는 **누가 누구와 통신하는가(토폴로지)** 와 **얼마나 기억하는가(memory depth)** 다. 두 변수는 독립이 아니라 함께 설계해야 한다 [S-09].

**왜 진짜 중요한가**: 다섯 구성요소 중 정확성·지연·내결함성을 실제로 가르는 것은 통신과 조정이다. 같은 에이전트·같은 모델이라도 통신 토폴로지를 바꾸면 수렴할 팀이 분열한다 [S-09]. "어떤 모델을 쓸까"보다 "어떻게 연결할까"가 먼저 와야 한다. 다음 절은 이 연결 방식의 분류 체계를 세운다.

### 3-2. 조정 방식은 여섯 접근으로 분류된다

팀 구성 기술은 조정 방식 기준으로 여섯 접근으로 분류된다. 이 taxonomy가 §4-2 비교의 기반이다.

- **(1) Orchestrator-worker**: 중앙 lead가 분해·할당·통합을 전담하고 worker는 병렬 실행한다 [S-01][S-12]. 추적 가능성과 정확성이 강점.
- **(2) Blackboard**: 독립 에이전트가 공유 메모리(blackboard)를 기회주의적으로 읽고 쓰며, 제어 컴포넌트가 기여 순서를 스케줄한다 [S-04]. 느슨한 결합이 강점.
- **(3) Contract-net / market-based**: 매니저가 태스크를 공고하면 에이전트가 입찰하고 낙찰자가 수행한다 [S-03]. 부하 분산과 동적 할당이 강점.
- **(4) Hierarchical role-based (SOP)**: 인간 조직의 표준 절차를 역할 트리로 박아 넣는다. MetaGPT의 PM-Architect-Engineer-QA 조립라인이 대표 [S-06]. 예측 가능성이 강점.
- **(5) Swarm / handoff**: 중앙 없이 에이전트가 직접 제어권을 넘긴다(Command handoff) [S-13]. 지연과 LLM 호출 수가 강점.
- **(6) Consensus / debate**: 동료 에이전트가 독립 답을 내고 다중 라운드로 비판·수렴한다 [S-07]. 사실성·추론 견고성이 강점.

이 여섯은 배타적이지 않다. LangGraph의 hierarchical 패턴은 supervisor의 supervisor로 (1)과 (4)를 합성하고 [S-12], A2A는 (2)·(3)을 가능케 하는 통신 기판을 제공한다 [S-02].

**왜 진짜 중요한가**: 자기조직화·분산이라는 단어는 흔히 (5)·(6)만 가리키는 것으로 오해되지만, 실제 분산성은 6개 접근의 연속 스펙트럼이다. 완전 중앙(1)에서 완전 분산(5)까지 어디에 설 것인가가 설계의 첫 결정이다 [S-12]. 다음 절은 이 선택이 하드웨어·비용·라이선스에 어떻게 번역되는지 본다.

### 3-3. 구현 고려사항은 토큰 비용과 통신 복잡도가 지배한다

구현 단계의 제약은 모델 가중치가 아니라 토큰·통신·표준에서 온다.

| 고려사항 | 핵심 제약 | 근거 |
|----------|----------|------|
| 토큰 비용 | 멀티 에이전트 약 15배, 단일 에이전트도 챗 대비 약 4배 | [S-01] |
| 통신 복잡도 | fully-connected 메시지 비용 약 O(N²) | [S-11] |
| 성능 변동 | 웹 브라우징 태스크 변동의 약 80%를 토큰 사용량이 설명 | [S-01] |
| 상호운용 | A2A는 HTTP·SSE·JSON-RPC 위에 구축, OAuth 2.0/JWT 인증 | [S-02][S-15] |
| 라이선스 | A2A Apache 2.0 (Linux Foundation) | [S-15] |

토큰 비용이 도입 경계를 사실상 결정한다. 멀티 에이전트의 약 15배 토큰은 고가치 태스크에서만 경제성을 갖는다 [S-01]. 통신 복잡도는 팀 규모의 상한을 정한다. fully-connected에서 메시지가 약 제곱으로 늘기 때문에, 대규모 팀은 희소 토폴로지(DySCo)나 다중 차수 통신(MOC) 같은 통신 절감이 사실상 필수다 [S-10][S-11].

- **[엔지니어링]** worker 결과를 외부 메모리·파일시스템에 적재해 컨텍스트 토큰을 줄이는 패턴이 비용 통제의 1차 수단이다 [S-01].
- **[조직]** 약 15배 토큰 비용은 도입 ROI 계산의 출발점이며, 저가치 반복 태스크에는 단일 에이전트가 합리적이다 [S-01].

**왜 진짜 중요한가**: 팀 구성 기술의 병목은 추론 품질이 아니라 운영 비용과 통신 확장성이다. 모델이 더 똑똑해져도 토큰 15배·통신 제곱 비용은 그대로 남으므로, 구현 성패는 통신 절감 설계에 달려 있다 [S-01][S-11]. 다음 섹션은 이 접근들이 평가에서 어떻게 갈리는지 본다.

## 4. Benchmarks & Evaluation

이 섹션은 "이 팀 구성 기법들이 무엇으로, 어떻게 평가되며, 접근 간 차이는 무엇인가"에 답한다.

**조정 메커니즘 자체의 표준 벤치마크는 없고, 태스크 산출물로 간접 측정된다.**

### 4-1. 평가는 태스크 산출물 정확도로 우회한다

조정 메커니즘을 직접 재는 공인 벤치마크가 없으므로, 연구는 코딩·추론 태스크의 산출물 정확도로 팀 구성을 간접 평가한다 [S-06][S-07][S-08].

| 접근/시스템 | 태스크 | 메트릭 | 수치 | 기준 시점 | 출처 |
|------------|--------|--------|------|----------|------|
| MetaGPT (SOP 계층) | 코드 생성 | HumanEval Pass@1 | 85.9% | 2023-08 | [S-06] |
| MetaGPT (SOP 계층) | 코드 생성 | MBPP Pass@1 | 87.7% | 2023-08 | [S-06] |
| Multiagent Debate (3 agents/2 rounds) | 산술 | Accuracy | 67.0 → 81.8 (+14.8) | 2023-05 | [S-07] |
| Multiagent Debate | GSM8K | Accuracy | 77.0 → 85.0 (+8.0) | 2023-05 | [S-07] |
| Multiagent Debate | MMLU | Accuracy | 63.9 → 71.1 (+7.2) | 2023-05 | [S-07] |
| Orchestrator-worker (Opus 4 lead) | 내부 리서치 평가 | Win rate | +90.2% vs single-agent | 2025-06 | [S-01] |

이 표의 한계는 분명하다. 각 수치는 서로 다른 태스크·셋·모델에서 측정되어 직접 비교가 불가능하다. "조정 메커니즘 A가 B보다 낫다"는 통제된 비교는 거의 없다 [S-08]. 스케일링 연구는 오히려 에이전트 수 증가가 비단조적이며 coordination overhead가 synergy를 상쇄한다고 보고한다 [S-08].

### 4-2. 비교 매트릭스 — 여섯 접근은 조정·확장·내결함성에서 갈린다

[정성-기반] 비교다. 표준 정량 벤치마크가 부재하므로(§6 1순위 한계), 각 셀은 동작 특성·통신 복잡도·구조적 근거로 채운다.

| 접근 | 조정 방식 | 확장성 (N 증가 시) | 통신 오버헤드 | 내결함성 / 단일 장애점 | 구현 복잡도 | 출처 |
|------|----------|-------------------|--------------|----------------------|------------|------|
| Orchestrator-worker | 중앙 lead가 분해·라우팅·통합 | 중간 — lead 병목, 동기 실행 | 낮음 — 별 형태, lead-worker만 | 약함 — lead가 단일 장애점 | 낮음 — 추적·디버깅 용이 | [S-01][S-12] |
| Blackboard | 공유 메모리 기회주의 읽기/쓰기 + 제어 스케줄러 | 중간 — 공유 메모리 경합 | 중간 — 중앙 메모리 접근 | 중간 — 메모리·스케줄러 의존 | 중간 — 제어 로직 설계 부담 | [S-04] |
| Contract-net / market | 공고-입찰-낙찰 분산 협상 | 높음 — 동적 부하 분산 | 중간~높음 — 입찰 라운드 메시지 | 높음 — 노드 실패 시 재입찰 | 높음 — 입찰·평가 기준 설계 | [S-03] |
| Hierarchical SOP | 역할 트리 + 구조화 산출물 핸드오프 | 중간 — 깊이 증가 시 지연 | 낮음 — pub-sub 관심 기반 필터 | 중간 — 상위 역할 실패 전파 | 중간 — SOP 정의 필요 | [S-06] |
| Swarm / handoff | 중앙 없이 직접 제어권 이양 | 높음 — 중개 없음 | 낮음 — 핸드오프 시점만 | 중간 — 라우팅 오류 누적 | 중간 — 제어 흐름 추적 난해 | [S-13] |
| Consensus / debate | 동료 다중 라운드 비판·투표 | 낮음 — 라운드×에이전트 비용 | 높음 — fully-connected ≈ O(N²) | 높음 — 다수결로 단일 실패 흡수 | 중간 — 합의 규칙·종료 조건 | [S-07][S-11] |

**왜 다른가**: 차이의 근원은 "제어권이 어디에 있는가"와 "통신이 누구를 향하는가" 두 변수다. 중앙 집중(orchestrator·SOP)은 별·트리 형태라 통신이 적고 추적이 쉽지만 중앙이 단일 장애점이 된다 [S-01]. 분산(swarm·debate)은 단일 장애점을 분산 흡수하지만, fully-connected debate에서 통신이 약 제곱으로 늘어 확장성이 무너진다 [S-11]. 더 미묘한 점은 합의다. 토폴로지 연구는 중앙 집중이 competing conventions를 더 많이 보존해 system-wide 합의가 아니라 분열된 plateau에 빨리 고착될 수 있다고 본다 [S-09]. 즉 중앙 집중은 "정확한 실행"에 강하지만 "진짜 의견 수렴"에는 분산이 유리한 국면이 있다.

**선택 기준**: 결정의 1차 축은 제어와 자율성의 트레이드오프이며, 관측가능성 요구가 클수록 중앙으로 기운다 [S-14]. 추적·감사·재현이 중요한 실행 태스크(리서치·코딩 파이프라인)는 orchestrator-worker나 SOP 계층을 택한다 [S-01][S-06]. 동적 부하 분산이 핵심이면 contract-net을 [S-03]. 사실성·추론 견고성이 목표면 소규모 debate를 쓰되 비용을 통제한다 [S-07]. 지연 최소화가 우선이면 swarm handoff를 택하되 라우팅 추적 부담을 감수한다 [S-13].

### 4-3. 재현성은 프레임워크 공개로 확보되나 비교 재현은 약하다

핵심 프레임워크는 코드·체크포인트가 공개되어 개별 재현은 가능하다. AutoGen [S-05], MetaGPT [S-06], LangGraph [S-12], A2A [S-02][S-15]는 모두 오픈소스다. 그러나 "접근 A vs B"를 통제 조건에서 재현 비교한 연구는 드물고, 2026년 스케일링·토폴로지 연구도 대부분 단일 연구(single_study)로 외부 재현이 아직 부족하다 [S-08][S-09].

**왜 진짜 중요한가**: 프레임워크는 재현 가능하지만 비교는 재현 불가능하다는 비대칭이 이 분야의 핵심 약점이다. 도입 결정자는 벤치마크 수치를 절대 비교가 아니라 "동작 특성의 방향성"으로 읽어야 한다 [S-08]. 다음 섹션은 학계·산업 채택과 성숙도를 진단한다.

## 5. Adoption — 학계와 산업

이 섹션은 "이 기술이 실제로 어디까지 채택됐는가"에 답한다.

**프레임워크는 널리 쓰이나 분산 자기조직화는 아직 초기다.**

### 5-1. 학계 채택은 토폴로지·스케일링 정밀 연구로 이동했다

학계는 2023년 프레임워크 제안기를 지나, 2026년 들어 메커니즘 해부 단계로 진입했다. 통신 토폴로지와 합의 [S-09], 스케일링 거동 [S-08], 희소 통신 [S-10][S-11]이 활발한 후속 주제다. 이는 분야가 "무엇을 만들까"에서 "왜 그렇게 동작하나"로 성숙하는 신호다.

### 5-2. 산업 채택은 프레임워크·프로토콜 중심이다

산업 채택은 두 축이다. 첫째, 오케스트레이션 프레임워크 — Anthropic이 orchestrator-worker를 프로덕션 리서치 시스템으로 운영한다 [S-01]. 둘째, 상호운용 프로토콜 — A2A는 크로스벤더 표준을 지향하며 2026-04 기준 150여 조직이 지지를 표명했다 [S-15]. 이 채택 폭은 기술 통합 신호이며, 펀딩·인수 같은 시장 신호와는 구분된다.

### 5-3. 성숙도는 회복기 초입, IRL은 접근별로 분산된다

성숙도 라벨: orchestrator-worker는 회복기(Slope), 분산 합의·자기조직화는 태동기(Innovation Trigger)다.

| 접근 | 성숙도 | IRL | 근거 |
|------|--------|-----|------|
| Orchestrator-worker | 회복기 | 6 | 프로덕션 사례 + 운영 가이드 공개 [S-01] |
| Hierarchical SOP (MetaGPT) | 회복기 | 5 | 오픈소스 + 벤치마크 검증 [S-06] |
| Consensus / debate | 태동기 | 4 | 오픈소스 구현, 비용 미해결 [S-07] |
| Swarm / handoff | 태동기 | 4 | 프레임워크 패턴 공개, 프로덕션 사례 제한 [S-13] |
| Distributed self-organization | 태동기 | 3 | 연구 재현 단계, 중앙 lead 의존 [S-09] |

- **[조직]** 도입 결정자는 IRL 5~6인 orchestrator·SOP를 우선 채택하고, IRL 3~4인 분산 합의는 실험으로 분리하라 [S-01][S-09].

**왜 진짜 중요한가**: "자기조직화 에이전트 팀"이라는 마케팅 언어와 실제 IRL 사이에 격차가 크다. 프로덕션에서 검증된 것은 약한 중앙 집중(orchestrator-worker)이며, 진짜 분산 창발은 아직 연구 단계다 [S-01][S-09]. 다음 섹션은 이 격차의 근본 한계를 본다.

## 6. Limitations & Open Problems

이 섹션은 "무엇이 아직 안 되는가"에 답한다.

**가장 큰 한계는 조정 메커니즘을 잴 표준 자체가 없다는 것이다.**

### 6-1. 명시된 한계 — 저자가 직접 기술한 것

- 멀티 에이전트는 약 15배 토큰으로 고가치 태스크에만 경제적이며, shared-context·tight-dependency 도메인에는 부적합하다 [S-01].
- 에이전트 수 증가는 비단조적이다. coordination overhead가 synergy를 상쇄하고 보편 최적 팀 크기가 없으며, 약한 base LLM은 팀 크기와 무관하게 실패한다 [S-08].
- Debate는 다중 generation × 라운드로 계산 비용이 크다 [S-07].
- 중앙 집중 토폴로지는 분열된 plateau에 빨리 고착될 수 있고, 메모리와 토폴로지를 따로 최적화하면 안 된다 [S-09].

### 6-2. 미해결 문제 — 분야 컨센서스

- **정량 평가 표준 부재 (1순위)**: 조정 메커니즘 자체 — 통신 효율·역할 분배 품질·내결함성 — 를 직접 비교하는 공인 벤치마크가 없다. 모든 평가가 task success rate로 간접 측정된다 [S-08].
- **내결함성·단일 장애점 정량 연구 빈약**: orchestrator 실패 시 거동, 분산 합의의 비잔틴 견고성 등이 정량화되지 않았다 [S-09].
- **진정한 자기조직화의 깊이**: 현 "자기조직화"는 대부분 lead agent의 동적 spawn 수준이며, 중앙 lead 없는 분산 창발은 미성숙하다 [S-01][S-09].

### 6-3. 위험·안전·운영 (NIST 4축)

- **정확성**: 통신 토폴로지에 따라 같은 팀이 수렴하거나 분열한다. 잘못된 토폴로지는 정확도를 직접 훼손한다 [S-09].
- **견고성**: fully-connected 통신이 약 제곱으로 늘어 대규모에서 견고성이 무너진다 [S-11].
- **설명가능성**: swarm·분산 핸드오프는 제어 흐름 추적이 어려워 실패 원인 규명이 난해하다 [S-13].
- **운영**: 약 15배 토큰 비용과 비단조 스케일링이 운영 예산·용량 계획을 어렵게 한다 [S-01][S-08].

**왜 진짜 중요한가**: 이 분야는 "되는 것을 못 재는" 상태다. 작동하는 시스템은 늘고 있지만, 어떤 조정 메커니즘이 왜 더 나은지를 표준으로 입증할 수단이 없다 [S-08]. 표준 벤치마크의 부재가 모든 다른 한계의 상위 원인이다. 다음 섹션은 12~24개월 전망을 본다.

## 7. Outlook

이 섹션은 "다음 12~24개월에 무엇이 바뀌는가"에 답한다.

**통신 절감과 조정 벤치마크가 다음 경쟁의 전선이 된다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 희소·다중차수 통신이 대규모 팀의 기본 설계로 확산 [S-10][S-11] |
| H2 (중기) | 1~2년 | A2A류 상호운용 프로토콜이 크로스벤더 팀 구성의 사실상 기판이 됨 [S-02][S-15] |
| H3 (장기) | 3~5년 | 조정 메커니즘 자체를 재는 표준 벤치마크 등장, 진정한 분산 자기조직화 연구 성숙 [S-08][S-09] |

### 7-2. 예측 — 시점·임계값·기각 조건

- **예측 1 (가능성 높음, >60%)**: 2026-Q4까지 신규 대규모 MAS 논문 다수가 fully-connected 대신 희소 토폴로지를 기본 채택한다. 기각 조건: fully-connected가 여전히 다수 신규 시스템의 기본이면 틀린 것 [S-11].
- **예측 2 (시나리오, <60%)**: 2027년 내에 조정 메커니즘을 직접 비교하는 공인 벤치마크가 1개 이상 표준화될 수 있다. 기각 조건: 평가가 계속 task success rate에만 의존하면 틀린 것 [S-08].
- **예측 3 (단정)**: orchestrator-worker는 향후 12개월 프로덕션의 기본값으로 유지된다. 추적·정확성 우위가 분산 접근의 미성숙을 능가한다 [S-01].

### 7-3. Watchlist — 다음 분기 추적 지표

- 신규 MAS 논문 중 희소/동적 토폴로지 채택 비율 [S-11]
- 조정 메커니즘 직접 비교 벤치마크의 등장 여부 [S-08]
- A2A 호환 구현의 실제 크로스벤더 운영 사례 수 [S-02]

### 7-4. 도입 경로 3단계

- **PoC**: 단일 orchestrator-worker로 고가치 태스크 1개를 검증. 토큰 비용 기준선 측정 [S-01].
- **준비**: SOP 역할 분배와 외부 메모리 적재로 비용·추적성 확보 [S-06].
- **확장**: 팀 규모 확대 시 희소 통신 토폴로지 도입, 비단조 스케일링을 모니터링 [S-08][S-11].

**왜 진짜 중요한가**: 다음 경쟁은 "더 똑똑한 에이전트"가 아니라 "더 싼 통신과 잴 수 있는 조정"에서 벌어진다. 통신 절감을 먼저 푸는 팀이 규모 확장의 비용 곡선을 장악한다 [S-11].

## 8. References

### 8-1. Peer-reviewed (학회·저널)

- [S-03] Reid G. Smith (1980). The Contract Net Protocol. IEEE Trans. Computers C-29(12). https://doi.org/10.1109/TC.1980.1675516
- [S-04] Barbara Hayes-Roth (1985). A Blackboard Architecture for Control. Artificial Intelligence 26(3). https://doi.org/10.1016/0004-3702(85)90063-3
- [S-06] Sirui Hong et al. (2023/ICLR 2024). MetaGPT. arXiv:2308.00352. https://arxiv.org/abs/2308.00352
- [S-07] Yilun Du et al. (2023/ICML 2024). Improving Factuality and Reasoning through Multiagent Debate. arXiv:2305.14325. https://arxiv.org/abs/2305.14325

### 8-2. Preprint (arXiv)

- [S-05] Qingyun Wu et al. (2023). AutoGen. arXiv:2308.08155. https://arxiv.org/abs/2308.08155
- [S-08] Scaling Behavior of Single LLM-Driven Multi-Agent Systems (2026). arXiv:2606.00655. https://arxiv.org/abs/2606.00655
- [S-09] Exploring the Topology and Memory of Consensus (2026). arXiv:2606.04197. https://arxiv.org/abs/2606.04197
- [S-10] MOC: Multi-Order Communication in LLM-based Multi-Agent Systems (2026). arXiv:2606.02359. https://arxiv.org/abs/2606.02359
- [S-11] Dynamic Trust-Aware Sparse Communication Topology (DySCo) (2026). arXiv:2606.01828. https://arxiv.org/abs/2606.01828

### 8-3. 기업 Research-grade

- [S-01] Anthropic Engineering (2025). How we built our multi-agent research system. https://www.anthropic.com/engineering/built-multi-agent-research-system
- [S-02] Google Developers (2025). Announcing the Agent2Agent Protocol (A2A). https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/

### 8-4. 기업 Engineering-grade

- [S-12] LangChain. LangGraph multi-agent architecture patterns. https://langchain-ai.github.io/langgraph/concepts/multi_agent/

### 8-5. 보조 자료

- [S-13] Focused.io Lab (2026). LangGraph: Supervisor vs Swarm. https://focused.io/lab/multi-agent-orchestration-in-langgraph-supervisor-vs-swarm-tradeoffs-and-architecture
- [S-14] Softmax Data (2026). Agent architectures compared. https://softmaxdata.com/blog/agent-architectures-compared/
- [S-15] A2A Protocol Specification + adoption (2026). https://a2a-protocol.org/latest/specification/

### 8-6. 코드·체크포인트·데이터셋

- AutoGen: https://github.com/microsoft/autogen [S-05]
- MetaGPT: https://github.com/geekan/MetaGPT [S-06]
- LangGraph: https://github.com/langchain-ai/langgraph [S-12]
- A2A: https://github.com/a2aproject/A2A [S-02][S-15]

## 9. Appendix

### 9-1. Methodology

수집 키워드: multi-agent LLM orchestration, self-organizing multi-agent, agent role allocation, distributed agent coordination, contract net protocol, blackboard, agent communication protocol. 검색 범위: arXiv 2024-2026(seminal 1980·1985 포함) + 기업 Research/Engineering 블로그. comparison_targets는 시장 경쟁사가 아니라 조정 기술 접근 6개(orchestrator-worker·blackboard·contract-net·hierarchical SOP·swarm·consensus)로 설정. mechanism_quantifiable=no 판정 → [정성-기반] 트랙.

### 9-2. Source Audit

- 총 출처 15개. Tier 0 9개(60%), Tier 1 3개, Tier 2 2개, Tier 3 1개(6.7%).
- 기술 깊이 출처 비율 100%, market_signal 출처 0%.
- peer-reviewed 4개, 재현 가능 자산 6개.
- 부분 면제: §4 비교는 정성-기반(표준 정량 벤치마크 부재, §6-2 1순위 한계). 2026년 arXiv 4건은 single_study 플래그 — 외부 재현 미확인. §4-2 비교 매트릭스 셀은 동작 특성·통신 복잡도 근거로 작성.

### 9-3. Glossary

- **MAS (Multi-Agent System)**: 다수 자율 에이전트로 구성된 시스템.
- **SOP (Standard Operating Procedure)**: 인간 조직의 표준 운영 절차를 역할로 인코딩한 것.
- **A2A (Agent2Agent)**: 크로스벤더 에이전트 간 통신 개방 표준.
- **MCP (Model Context Protocol)**: 에이전트-도구/컨텍스트 연결 프로토콜.
- **pub-sub (publish-subscribe)**: 발행자가 메시지를 풀에 올리고 구독자가 관심 기반으로 가져가는 통신.
- **blackboard**: 다수 지식원이 기회주의적으로 읽고 쓰는 공유 메모리 조정 모델.
- **contract-net**: 공고-입찰-낙찰로 태스크를 분산 할당하는 협상 프로토콜.
- **handoff**: 한 에이전트가 다른 에이전트에 제어권을 직접 넘기는 동작.
- **IRL (Implementation Readiness Level)**: 구현 성숙도 1~9 척도.

<!-- nav-start -->
---

← [이전 2026-06-05](<20260605-AI-기술리서치-multi-agent-orchestration>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-08](<20260608-AI-기술리서치-claude-managed-agents>) →
<!-- nav-end -->
