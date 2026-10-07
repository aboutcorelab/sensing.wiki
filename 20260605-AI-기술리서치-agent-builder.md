# Agent Builder — 시각적 캔버스가 에이전트 구축의 진입 장벽을 노드 그래프로 낮췄다

*📅 2026-06-05*

---

> 작성일: 2026-06-05 | 작성: AI 리서치팀

---

## 1. Executive Summary — 빌더는 워크플로를 외화하고, 운영이 그 성패를 가른다

**Agent Builder는 에이전트를 노드 그래프로 외화한다.** OpenAI가 2025-10 DevDay에서 drag-and-drop 시각 캔버스로 발표한 Agent Builder [S-01]를 기점으로, Google·AWS·Microsoft가 8개월 안에 동일한 빌더 패러다임을 엔터프라이즈 스택에 넣었다 [S-04, S-05, S-06].

**상황**: 4대 클라우드 기업이 시각적·로우코드 에이전트 빌더를 2025년 한 해에 동시 출시했다 [S-01, S-04, S-05, S-06].
**판단**: 빌더는 구축 진입 장벽을 낮추나, production 지속의 병목은 거버넌스와 운영으로 이동했다 [S-10].
**액션**: 빌드 도구 선택보다 trace·가드레일·rollback 운영 체계부터 설계한다 [S-08, S-09, S-10].
**신뢰도**: 높음 — 1차 출처 22개, peer-reviewed 0개(preprint 8개), 재현 코드 공개 6개.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| Agent Builder 노드 종류 | 12종 4섹션 | 신규 (2025-10) | 5 | 2025-10, [S-02](https://developers.openai.com/api/docs/guides/agent-builder) |
| OpenAI Agent Builder 제품 수명 | 약 13개월 | 발표→종료 (beta) | 2 | 2025-10→2026-11, [S-07](https://developers.openai.com/api/docs/deprecations) |
| 엔터프라이즈 에이전트 배포율 | 17% | +12pp 전망 (2년 내 60%+) | 6 | 2026 CIO survey, [S-11](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |
| agentic AI 프로젝트 취소 전망 | 40%+ | 신규 예측 (by 2027) | — | 2025-06, [S-10](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) |
| 빌더 플랫폼 최고 valuation | $2.5B (n8n) | Series C $180M | 7 | 2025-10, [S-23](https://theaiinsider.tech/2025/10/24/n8n-secures-180m-series-c-at-2-5b-valuation-to-scale-ai-orchestration-and-automation-platform/) |

![Berlin-based startup n8n has raised $180 million in Series C funding, bringing its total capital to $240 million and valuing the company at $2.5 bi...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260605/20260605_tech-research_key_content_03.webp)
*(Berlin-based startup n8n has raised $180 million in Series C funding, bringing its total capital to $240 million and valuing the company at $2.5 bi..., 출처: https://theaiinsider.tech/2025/10/24/n8n-secures-180m-series-c-at-2-5b-valuation-to-scale-ai-orchestration-and-automation-platform/)*


![Berlin-based startup n8n has raised $180 million in Series C funding, bringing its total capital to $240 million and valuing the company at $2.5 bi...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260605/20260605_tech-research_key_content_02.webp)
*(Berlin-based startup n8n has raised $180 million in Series C funding, bringing its total capital to $240 million and valuing the company at $2.5 bi..., 출처: https://theaiinsider.tech/2025/10/24/n8n-secures-180m-series-c-at-2-5b-valuation-to-scale-ai-orchestration-and-automation-platform/)*


![Find information about OpenAI API deprecations and recommended replacements.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260605/20260605_tech-research_key_content_01.webp)
*(Find information about OpenAI API deprecations and recommended replacements., 출처: https://developers.openai.com/api/docs/deprecations)*


![prompts chat](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260605/20260605_tech-research_architecture_02.webp)
*(prompts chat, 출처: https://developers.openai.com/api/docs/guides/agent-builder)*


![Use the OpenAI Agent Builder to start from templates, compose nodes, preview runs, and export workflows to code.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260605/20260605_tech-research_architecture_01.webp)
*(Use the OpenAI Agent Builder to start from templates, compose nodes, preview runs, and export workflows to code., 출처: https://developers.openai.com/api/docs/guides/agent-builder)*


IRL: Implementation Readiness Level (NASA TRL을 AI 시스템 도입에 어댑테이션한 1~9 척도).

### Top Findings

- **노드 그래프는 4대 기업의 공통 골격이다**: OpenAI·Google·AWS·Microsoft가 모두 시각 캔버스 또는 노드 orchestration을 채택 [S-01, S-04, S-05, S-06]
- **orchestrator-worker가 기본 토폴로지다**: Anthropic이 정식화한 패턴을 Bedrock supervisor·Azure multi-agent가 그대로 구현 [S-03, S-05, S-06, S-12]
- **빌더 수명은 짧을 수 있다**: OpenAI Agent Builder는 발표 8개월 만에 deprecation 통지를 받았다 [S-01, S-07]
- **취소의 원인은 빌드가 아니라 운영이다**: 40%+ 취소 전망의 핵심은 governance·monitoring·rollback 부재다 [S-10]
- **MCP가 도구 연결 표준으로 수렴한다**: Agent Builder는 webhook 대신 MCP 노드를 사용한다 [S-02]

### Key Insights

- **[연구]** 정적 노드 템플릿에서 query 난이도에 적응하는 동적 런타임 그래프로 연구 전선이 이동 중이다 [S-14, S-19].
- **[엔지니어링]** 빌드 생산성보다 trace·가드레일·메모리 cost path가 production 신뢰성을 좌우한다 [S-08, S-12, S-20].
- **[조직]** 빌더 제품 수명 리스크가 실재하므로 단일 벤더 종속을 피하는 이식 전략이 도입 의사결정의 1순위다 [S-07, S-24].

다음 섹션은 Agent Builder가 어떤 문제에서 등장했고 왜 지금 중요해졌는지 본다.

---

## 2. Background & Context — 에이전트 구축의 보일러플레이트가 빌더를 불렀다

이 섹션은 "Agent Builder가 어떤 문제에서 등장했고 왜 지금 폭발했는가"에 답한다.

### 2-1. 정의와 범위 (NIST 스타일 명세)

**Agent Builder**는 두 의미를 가진다. 좁게는 OpenAI가 2025-10 발표한 시각적 워크플로 캔버스 제품이다 [S-01]. 넓게는 LLM·도구·가드레일을 시각 또는 로우코드로 조립해 에이전트 워크플로를 구성하는 플랫폼 카테고리다 [S-24]. 본 리포트는 OpenAI Agent Builder를 1차 대상으로 하되, 카테고리 비교를 §4·§5에서 함께 다룬다.

이 카테고리는 두 축으로 분류된다. 하나는 워크플로(predefined code path로 orchestrate)와 에이전트(LLM이 도구 사용을 동적 결정)의 구분이다 [S-03]. 다른 하나는 시각/로우코드(n8n·Flowise·Langflow)와 code-first SDK(LangGraph·ADK)의 구분이다 [S-24].

### 2-2. 등장 배경과 시간선

빌더는 에이전트 구축의 반복 보일러플레이트(라우팅·도구 호출·상태 관리·평가)를 외화하려는 수요에서 나왔다. Anthropic은 2024-12 5개 워크플로 패턴을 정식화하며 "복잡한 프레임워크 없이 단순 패턴으로 충분하다"고 선언했다 [S-03]. 학계는 같은 시기 20여 개 시스템을 기능·아키텍처 2축으로 분류한 서베이를 냈다 [S-13].

```
Agent Builder 카테고리 시간선
2024-12 [S-03]  Anthropic, workflow 5 패턴 정식화
2024-12 [S-13]  LLM 멀티에이전트 시스템 서베이
2025-04 [S-04]  Google Vertex AI Agent Builder ADK 발표
2025-06 [S-10]  Gartner, 40%+ 취소 예측(2027)
2025-07 [S-05]  Amazon Bedrock AgentCore overview
2025-08 [S-11]  Gartner, enterprise app 40% 예측
2025-10 [S-01]  OpenAI AgentKit·Agent Builder 발표 (DevDay)
2025-10 [S-22]  LangChain $1.25B · n8n $2.5B valuation
2025-11 [S-06]  Azure AI Foundry Agent Service (Ignite)
2026-03 [S-14]  agentic computation graph 서베이 (동적 그래프)
2026-06 [S-07]  OpenAI Agent Builder deprecation 통지
```

**왜 진짜 중요한가**

빌더의 폭발은 모델 능력이 아니라 분배 방식의 변화다. 2025년 한 해에 4대 클라우드가 동일 패러다임을 출시한 것은 에이전트가 인프라 계층으로 내려갔다는 신호다 [S-04, S-05, S-06]. 동시에 OpenAI Agent Builder의 빠른 deprecation은 이 계층이 아직 안정화되지 않았음을 보여준다 [S-07].

다음 섹션은 빌더가 정확히 어떻게 동작하는지 본다.

---

## 3. Technical Deep Dive — 노드·엣지·상태가 빌더의 3원소다

이 섹션은 "Agent Builder가 정확히 어떻게 동작하는가"에 답한다.

### 3-1. 핵심 메커니즘 — 시각 캔버스는 상태 그래프를 노드로 표현한다

**핵심 한 줄**: 노드는 행동, 엣지는 제어 흐름, 상태는 노드 간 통신이다.

빌더의 워크플로는 노드(node)와 엣지(edge)로 구성된 방향 그래프다. OpenAI Agent Builder는 12종 노드를 4섹션으로 제공한다 — Agent 노드(모델 호출), Guardrail 노드(안전 검사), MCP 노드(외부 도구 연결), End 노드(워크플로 종료) 등 [S-02]. LangGraph의 StateGraph는 같은 추상을 3 primitive로 명시한다 — State(공유 TypedDict), Nodes(상태 갱신 함수), Edges(direct/conditional 전이) [S-21].

```
Agent Builder 워크플로 그래프 (개념도, [S-02][S-21] 기반)

  User Input
      │
      ▼
┌──────────────┐      conditional edge
│ Guardrail    │──── fail ──▶ End (안전 reminder)  [S-09]
│ (PII/jailbreak)│
└──────┬───────┘ pass
       ▼
┌──────────────┐         ┌──────────────┐
│ Agent Node   │◀── MCP ─▶│ MCP Node     │  외부 도구  [S-02]
│ (model call) │         │ (tool/data)  │
└──────┬───────┘         └──────────────┘
       │ state (shared snapshot)  [S-21]
       ▼
┌──────────────┐
│ Guardrail    │──── fail ──▶ End
│ (output)     │
└──────┬───────┘ pass
       ▼
     End (output)
       │
       └─▶ Trace 기록 (model·tool·guardrail·handoff)  [S-08]
```

LangChain LCEL chain이 linear·acyclic인 반면, StateGraph는 loop를 지원한다 [S-21]. loop는 iterative reasoning과 human-in-the-loop pause/resume에 필수다 [S-21]. 시각적 빌더는 이 그래프를 drag-and-drop으로 외화하고 preview run으로 노드별 실행을 관찰하게 한다 [S-01, S-02].

### 3-2. 주요 변형 / 분류 체계 (taxonomy)

빌더는 orchestration 방식으로 분류된다.

| 분류 축 | 유형 A | 유형 B | 출처 |
|--------|--------|--------|------|
| 실행 결정 | Workflow (predefined path) | Agent (동적 결정) | [S-03] |
| 인터페이스 | 시각/로우코드 (no-code) | code-first SDK | [S-24] |
| orchestration | predictable pipeline | dynamic routing | [S-04] |
| 토폴로지 | supervisor/orchestrator-worker | peer-to-peer | [S-03, S-05] |
| 그래프 형태 | 정적 템플릿 | 동적 런타임 그래프(ACG) | [S-14] |

orchestrator-worker는 중앙 LLM이 작업을 동적 분해·위임·종합하는 토폴로지다 [S-03]. Bedrock AgentCore의 supervisor agent가 이 패턴의 구현이다 [S-05].

### 3-3. 구현 고려사항

| 항목 | 요구·특성 | 출처 |
|------|----------|------|
| 도구 연결 | MCP(Model Context Protocol) 노드 — webhook 대신 표준 인터페이스 | [S-02] |
| 안전 | Guardrail 노드 pass/fail — PII·jailbreak·hallucination·moderation | [S-09] |
| 관측가능성 | Trace = model·tool·guardrail·handoff end-to-end 기록 | [S-08] |
| 상태·메모리 | persistent context, episodic, branching (Git-branch 유사) | [S-05] |
| 버전 관리 | publish 시 major version 스냅샷, API에서 버전 지정 | [S-02] |
| 모델 종속 | OpenAI Agent Builder는 OpenAI 모델 전용; ADK·AgentCore는 model-agnostic | [S-24, S-04, S-05] |
| 런타임 격리 | session별 MicroVM 서버리스 실행(AgentCore) | [S-05] |

**함의 (So what)** — 3계층

- **[연구]** stateful long-horizon workload의 메모리 cost가 write/read path별로 크게 갈리는데, 표준 프로파일링 체계는 이제 막 등장했다 [S-20].
- **[엔지니어링]** MCP 채택으로 도구 통합 코드가 표준화되나, 가드레일 pass/fail 분기와 trace 수집이 새 운영 부담으로 추가된다 [S-02, S-08, S-09].
- **[조직]** OpenAI 모델 전용 빌더와 model-agnostic 빌더 사이에서 모델 이식성을 도입 기준에 명시해야 한다 [S-24, S-04].

**왜 진짜 중요한가**

노드·엣지·상태라는 3원소는 빌더마다 이름만 다를 뿐 동일하다 [S-02, S-21]. 이 공통 추상이 있기에 한 빌더에서 다른 빌더로의 개념 이전이 가능하나, 실제 명세·실행 포맷은 호환되지 않아 이식 비용이 발생한다 [S-18]. 그래서 declarative 명세-구현 분리가 연구 화두로 떠올랐다 [S-14, S-18].

다음 섹션은 빌더와 그 산출물을 어떻게 평가하는지 본다.

---

## 4. Benchmarks & Evaluation — 에이전트 능력은 측정되나 빌더 자체는 아니다

이 섹션은 "빌더와 에이전트가 얼마나 잘 동작하는지, 어떻게 측정하는가"에 답한다.

### 4-1. 평가 셋·메트릭 비교 표

빌더 플랫폼 자체의 표준 벤치마크는 부재하므로, 빌더가 생성한 에이전트의 능력을 측정하는 벤치마크를 정리한다.

| 평가 셋 | 측정 대상 | 도메인 | 대표 수치 | 기준 시점 | 출처 |
|---------|----------|--------|----------|----------|------|
| tau-bench | tool-agent-user 상호작용 + 정책 준수 | retail, airline | 도메인별 task 완료율 | 2024-06 | [S-16] |
| tau2-bench | dual-control 환경 대화 에이전트 | airline·retail·banking | leaderboard 최상위 0.882 | 2025-06 | [S-17] |
| BrowserArena | 실세계 웹 내비게이션 | open web | task 완료율 | 2025-10 | [S-15 계열] |
| Agent Memory bench | stateful long-horizon 메모리 cost | 10개 시스템 | write/read cost 분해 | 2026-06 | [S-20] |
| Trace grading (빌더 내장) | workflow run end-to-end | 사용자 정의 | datasets+graders | 2025-10 | [S-08] |

tau2-bench 리더보드 최상위는 Step-3.5-Flash가 0.882를 기록했다 [S-17]. 빌더 내장 평가는 trace grading으로 workflow 수준 이슈를 식별하고 datasets+automated graders·automated prompt optimization을 지원한다 [S-08].

### 4-2. 비교 매트릭스 — 빌더 접근법별 강·약점

| 접근법 | 강점 | 약점 | 모델 종속 | 평가 기준 |
|--------|------|------|----------|----------|
| 시각 빌더 (OpenAI Agent Builder) | drag-and-drop·preview·버전 관리, 빠른 프로토타이핑 | 제품 수명 리스크, OpenAI 모델 전용 | 높음 | [S-01, S-02, S-07, S-24] |
| 엔터프라이즈 인프라 (Vertex ADK·Bedrock AgentCore·Azure Foundry) | model-agnostic, 격리·메모리·정책 내장 | 클라우드 종속, 학습 곡선 | 중간 | [S-04, S-05, S-06] |
| code-first SDK (LangGraph) | loop·상태 세밀 제어, 디버깅 용이 | 코드 작성 필요, 비개발자 장벽 | 낮음 | [S-21, S-03] |
| 자동화 빌더 (n8n) | 400+ connector, 자동화-에이전트 브리지 | 복잡 reasoning 약함 | 낮음 | [S-23] |

### 4-3. 재현성 평가

| 자산 | 코드 공개 | 체크포인트/도구 | 라이선스 | 출처 |
|------|----------|----------------|---------|------|
| tau-bench / tau2-bench | 공개 (GitHub) | 평가 하니스 | 오픈소스 | [S-16, S-17] |
| Google ADK | 공개 (오픈소스) | Python·TS·Go·Java | 오픈소스 | [S-04] |
| LangGraph | 공개 (오픈소스) | StateGraph 라이브러리 | 오픈소스 | [S-21] |
| Microsoft Agent Framework | 공개 (오픈소스 SDK) | Semantic Kernel+AutoGen | 오픈소스 | [S-06] |
| OpenAI Agent Builder | 비공개 (managed) | 없음 | 독점 | [S-01, S-07] |

**왜 진짜 중요한가**

평가의 비대칭이 핵심이다. 에이전트 능력 벤치마크(tau-bench)는 성숙했으나, 빌더 플랫폼 자체의 빌드 속도·유지보수성·이식성을 재는 표준은 없다 [S-15, S-16]. 그래서 빌더 선택은 정량 벤치마크가 아니라 고객 사례의 정성 진술(Ramp 'hours')에 의존하게 된다 [S-25]. 이 공백이 §6의 미해결 문제로 이어진다.

다음 섹션은 학계와 산업의 채택 현황을 본다.

---

## 5. Adoption — 학계와 산업 — 도입 의향은 급증하나 운영이 발목을 잡는다

이 섹션은 "누가 어떻게 받아들이고 있는가"에 답한다.

### 5-1. 학계 채택

학계는 빌더를 직접 만들기보다 그 추상을 정리·최적화하는 방향으로 움직인다. 2025-08 서베이는 20여 개 시스템을 기능·아키텍처 2축으로 분류했고 [S-13], 2026-03 서베이는 agentic computation graph(ACG)를 통합 추상으로 제시하며 정적 템플릿에서 동적 런타임 그래프로의 진화를 정리했다 [S-14]. DAAO는 query 난이도에 따라 워크플로 그래프를 적응시킨다 [S-19].

### 5-2. 산업 채택

산업 채택은 빠르고 자본 집약적이다.

| 기업/제품 | 사건 | 시점 | 출처 |
|----------|------|------|------|
| LangChain | Series B $125M, $1.25B valuation | 2025-10 | [S-22] |
| n8n | Series C $180M, $2.5B valuation | 2025-10 | [S-23] |
| Flowise | Workday 인수 | 2025-08 | [S-24] |
| OpenAI | Agent Builder 발표(DevDay) | 2025-10 | [S-01] |
| Ramp (사례) | 오케스트레이션 months→hours 주장 | 2025-10 | [S-25] |
| LY Corporation (사례) | multi-agent work assistant 단기 구축 | 2025-10 | [S-25] |

LangChain은 Cisco·Cloudflare·Workday·ServiceNow 등 대기업이 채택하고 ARR이 $12~16M(6월 기준)이다 [S-22]. 엔터프라이즈 배포율은 17%에 그치나 60%+가 향후 2년 내 배포를 계획한다 [S-11].

### 5-3. 성숙도(Hype Cycle) + IRL 종합 진단

- **성숙도**: 과열기 (Peak of Inflated Expectations) — Gartner가 agentic AI를 가장 공격적인 채택 곡선으로 분류 [S-10, S-11]
- **IRL**: 6 (다중 사례 + 운영 가이드 존재, 표준 라이브러리 통합) — ADK·LangGraph가 오픈소스 프레임워크로 배포 [S-04, S-21]
- **도입 시점**: 즉시 가능 (managed·오픈소스 모두 가용), 단 운영 체계 선행 필요 [S-10]

**함의 (So what)** — 3계층

- **[연구]** 동적 난이도-적응 orchestration이 정적 빌더 그래프의 다음 연구 과제다 [S-14, S-19].
- **[엔지니어링]** 멀티에이전트는 토큰 소비가 단일 대비 크게 증가하므로 비용 관측이 채택의 전제다 [S-12].
- **[조직]** 40%+ 취소 전망을 피하려면 빌드 후 governance·monitoring·rollback 예산을 처음부터 편성해야 한다 [S-10].

**왜 진짜 중요한가**

도입 의향(60%+)과 실제 배포(17%)의 격차가 이 기술의 현주소다 [S-11]. 격차의 원인은 빌드 난이도가 아니라 운영 미성숙이다 [S-10]. 빌더가 빌드를 쉽게 만들수록, 병목은 그 다음 단계인 production 지속으로 옮겨간다.

다음 섹션은 명시된 한계와 미해결 문제를 본다.

---

## 6. Limitations & Open Problems — 빌드는 쉬워졌지만 운영·이식·평가가 남았다

이 섹션은 "이 기술의 한계와 아직 풀리지 않은 문제는 무엇인가"에 답한다.

### 6-1. 명시된 한계 (Author-stated)

- **운영·거버넌스**: production 도달 후 governance·monitoring·rollback 부재로 40%+ 프로젝트 취소 전망 [S-10]
- **비용**: escalating cost가 취소 주요 사유이며, 멀티에이전트는 토큰 소비가 단일 대비 크게 증가 [S-10, S-12]
- **제품 안정성**: OpenAI Agent Builder가 beta에서 8개월 만에 deprecation — 빌더 제품 수명 리스크 [S-01, S-07]
- **vendor lock-in**: OpenAI Agent Builder는 OpenAI 모델 전용 [S-24]; ADK·AgentCore는 model-agnostic 표방 [S-04, S-05]
- **표현력**: 시각 빌더는 단순 패턴에 강하나 복잡 워크플로는 code-first(LangGraph loop)가 우위 [S-03, S-21]
- **평가 표준 부재**: 빌더 플랫폼 자체의 표준 벤치마크 부재 [S-15, S-16]

### 6-2. 미해결 문제 (Open Problems)

- **빌더 자체의 정량 벤치마크**: Insufficient evidence — 에이전트 능력 평가(tau-bench)는 있으나 빌드 속도·유지보수성 표준 부재
- **빌더별 추론 비용·지연 직접 비교**: Insufficient evidence — 고객 사례 정성 진술(Ramp 'hours')만 존재
- **한국어 환경 채택 사례**: Insufficient evidence — LY Corporation 언급 외 구체 사례 부족
- **빌더 산출물의 prompt injection 취약성**: Insufficient evidence — 가드레일 존재는 확인되나 산출물 보안 평가 부재
- **노드 그래프 표현력 한계 정량 비교**: Insufficient evidence — loop 지원 여부는 확인되나 표현력 한계 비교 부재

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 | 출처 |
|------|------|------|------|
| 정확성 | hallucination이 도구 호출로 전파 | Guardrail 노드 hallucination 체크 | [S-09] |
| 견고성 | jailbreak·PII 누출 | input/output moderation pass/fail | [S-09] |
| 설명가능성 | 멀티에이전트 black-box | trace로 decision flow 가시화 | [S-06, S-08] |
| 운영 | 비용·rollback·monitoring 부재 | governance 체계 선행 편성 | [S-10] |

**왜 진짜 중요한가**

미해결 문제 5개 중 4개가 "Insufficient evidence"라는 점이 이 분야의 미성숙을 그대로 보여준다 [S-15]. 특히 빌더 자체를 재는 표준이 없어, 조직은 정성 사례에 베팅하게 된다 [S-25]. 한계의 무게 중심이 알고리즘이 아니라 운영·이식·평가로 이동했다는 점이 1년 전과 달라진 지점이다.

다음 섹션은 12~24개월 전망과 도입 경로를 본다.

---

## 7. Outlook — 빌더는 표준화되고, 동적 그래프와 거버넌스가 승부를 가른다

이 섹션은 "앞으로 12~24개월 어떻게 진화하고 무엇을 준비할지"에 답한다.

### 7-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| **H1 (단기)** | ~6개월 | OpenAI Agent Builder 사용자가 Agents SDK·Workspace Agents로 이전한다 (단정) [S-07] | 2026-11-30 종료 시점까지 마이그레이션 경로 미제공 시 기각 |
| **H2 (중기)** | 1~2년 | MCP가 빌더 간 도구 연결의 사실상 표준이 된다 (가능성 높음 >60%) [S-02, S-05] | 2027 내 주요 빌더 2곳 이상이 MCP 미채택 시 기각 |
| **H3 (장기)** | 3~5년 | 정적 노드 템플릿이 동적 런타임 그래프(ACG)로 대체된다 (시나리오 <60%) [S-14, S-19] | 동적 그래프의 비용·디버깅 난이도가 정적 대비 우위를 못 내면 기각 |

추가 전망: Gartner의 40%+ 취소 예측은 2027 말이 검증 시점이다 [S-10]. 만약 2027 말까지 취소율이 20% 미만이면 이 예측은 틀린 것이다.

### 7-2. Watchlist (다음 분기 추적)

- OpenAI Agent Builder 마이그레이션 경로의 구체화 (Agents SDK 호환성) [S-07]
- MCP 채택 빌더 수의 증가 추이 [S-02, S-05]
- 빌더 플랫폼 표준 벤치마크의 등장 여부 [S-15]
- 엔터프라이즈 실배포율 17%→목표 추적 [S-11]

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | model-agnostic 빌더 1개로 단일 워크플로 구축 + trace 수집 | ~3개월 | 워크플로 1개, trace 100% 커버 |
| **준비** | 가드레일·rollback·비용 모니터링 체계 구축 | 3~6개월 | 가드레일 노드 적용률 100% |
| **확장** | 멀티에이전트 orchestration + 거버넌스 정책 운영 | 6개월+ | 토큰 비용 예측 오차 <20% |

### 7-4. 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다. 특히 H1 전망(2026-11-30 OpenAI Agent Builder 종료)과 H2 전망(MCP 표준화)을 검증한다.

---

## 8. References

> Tier 0 비율: 80% (절대 수 20개). Tier 3 비율: 0% (≤10% 목표 충족). Reproducible(코드·체크포인트·도구 공개) 6개. Peer-reviewed 0개 (preprint 8개 — 신생 분야 특성).

### 8-1. Peer-reviewed

- 해당 없음 (본 주제는 2024~2026 신생 분야로, 수집 시점 기준 peer-reviewed 채택본 미확보. arXiv preprint로 대체)

### 8-2. Preprint

- **S-13** | Yu et al. | "A Survey on Agent Workflow -- Status and Future" | arXiv 2025 | https://arxiv.org/abs/2508.01186 | 0.70 / Tier 0 / non-repro
- **S-14** | arXiv | "From Static Templates to Dynamic Runtime Graphs: A Survey of Workflow Optimization for LLM Agents" | arXiv 2026 | https://arxiv.org/abs/2603.22386 | 0.68 / Tier 0 / non-repro
- **S-15** | arXiv | "Evaluation and Benchmarking of LLM Agents: A Survey" | arXiv 2025 | https://arxiv.org/abs/2507.21504 | 0.66 / Tier 0 / non-repro
- **S-16** | Sierra Research | "tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains" | arXiv 2024 | https://arxiv.org/abs/2406.12045 | 0.72 / Tier 0 / repro
- **S-17** | Sierra Research | "tau2-Bench: Evaluating Conversational Agents in a Dual-Control Environment" | arXiv 2025 | https://arxiv.org/abs/2506.07982 | 0.70 / Tier 0 / repro
- **S-18** | arXiv | "A Declarative Language for Building And Orchestrating LLM-Powered Agent Workflows" | arXiv 2025 | https://arxiv.org/abs/2512.19769 | 0.64 / Tier 0 / non-repro
- **S-19** | arXiv | "Difficulty-Aware Agentic Orchestration for Query-Specific Multi-Agent Workflows" | arXiv 2025 | https://arxiv.org/abs/2509.11079 | 0.63 / Tier 0 / non-repro
- **S-20** | Omri et al. | "Agent Memory: Characterization and System Implications of Stateful Long-Horizon Workloads" | arXiv 2026 | https://arxiv.org/abs/2606.06448 | 0.64 / Tier 0 / non-repro

### 8-3. 기업 Research-grade

- **S-01** | OpenAI | "Introducing AgentKit" | OpenAI 2025-10 | https://openai.com/index/introducing-agentkit/ | 0.85 / Tier 0 / non-repro
- **S-02** | OpenAI | "Agent Builder | OpenAI API" | OpenAI Docs 2025-10 | https://developers.openai.com/api/docs/guides/agent-builder | 0.85 / Tier 0 / non-repro
- **S-03** | Anthropic | "Building Effective AI Agents" | Anthropic 2024-12 | https://www.anthropic.com/research/building-effective-agents | 0.80 / Tier 0 / non-repro
- **S-04** | Google Cloud | "Overview of Agent Development Kit (ADK)" | Google 2025-04 | https://cloud.google.com/agent-builder/agent-development-kit/overview | 0.80 / Tier 0 / repro
- **S-05** | AWS | "Overview - Amazon Bedrock AgentCore" | AWS 2025-07 | https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html | 0.78 / Tier 0 / non-repro
- **S-06** | Microsoft | "Foundry Agent Service at Ignite 2025" | Microsoft 2025-11 | https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-agent-service-at-ignite-2025-simple-to-build-powerful-to-deploy-trusted-/4469788 | 0.75 / Tier 0 / repro
- **S-07** | OpenAI | "Deprecation notice: Agent Builder" | OpenAI Docs 2026-06 | https://developers.openai.com/api/docs/deprecations | 0.82 / Tier 0 / non-repro
- **S-08** | OpenAI | "Evaluate agent workflows" | OpenAI Docs 2025-10 | https://developers.openai.com/api/docs/guides/agent-evals | 0.80 / Tier 0 / non-repro
- **S-09** | OpenAI | "Safety in building agents" | OpenAI Docs 2025-10 | https://platform.openai.com/docs/guides/agent-builder-safety | 0.78 / Tier 0 / non-repro
- **S-10** | Gartner | "Over 40% of Agentic AI Projects Will Be Canceled by End of 2027" | Gartner 2025-06 | https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027 | 0.75 / Tier 0 / non-repro
- **S-11** | Gartner | "40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026" | Gartner 2025-08 | https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025 | 0.73 / Tier 0 / non-repro
- **S-12** | Anthropic | "How we built our multi-agent research system" | Anthropic 2025-06 | https://www.anthropic.com/engineering/multi-agent-research-system | 0.78 / Tier 0 / non-repro

### 8-4. 기업 Engineering-grade

- **S-21** | LangChain | "LangGraph overview" | LangChain Docs 2025 | https://docs.langchain.com/oss/python/langgraph/overview | 0.60 / Tier 1 / repro
- **S-22** | SiliconANGLE/TechCrunch | "LangChain raises $125M at $1.25B valuation" | 2025-10 | https://siliconangle.com/2025/10/20/ai-agent-tooling-provider-langchain-raises-125m-1-25b-valuation/ | 0.58 / Tier 1 / non-repro

### 8-5. 보조 자료

- **S-23** | The AI Insider | "n8n Secures $180M Series C at $2.5B Valuation" | 2025-10 | https://theaiinsider.tech/2025/10/24/n8n-secures-180m-series-c-at-2-5b-valuation-to-scale-ai-orchestration-and-automation-platform/ | 0.50 / Tier 2 / non-repro
- **S-24** | Langflow/DataStax | "The Complete Guide to Choosing an AI Agent Framework in 2025" | 2025-09 | https://www.langflow.org/blog/the-complete-guide-to-choosing-an-ai-agent-framework-in-2025 | 0.48 / Tier 2 / non-repro
- **S-25** | VentureBeat | "OpenAI unveils AgentKit that lets developers drag and drop to build AI agents" | 2025-10 | https://venturebeat.com/ai/openai-unveils-agentkit-that-lets-developers-drag-and-drop-to-build-ai | 0.52 / Tier 2 / non-repro

### 8-6. 코드·체크포인트·데이터셋

- tau-bench: https://github.com/sierra-research/tau-bench [S-16]
- tau2-bench: https://github.com/sierra-research/tau2-bench [S-17]
- Google ADK: https://google.github.io/adk-docs/ [S-04]
- LangGraph: https://docs.langchain.com/oss/python/langgraph/overview [S-21]

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: OpenAI Agent Builder · AgentKit · agentic workflow · visual agent builder · agent orchestration framework · LangGraph · Vertex AI Agent Builder · Bedrock AgentCore · Azure Foundry Agent Service (scope.json keywords)
- 검색 시각: 2026-06-05
- 도구: arXiv API(throttle 시 site:arxiv.org WebSearch 폴백) + WebSearch + WebFetch
- 검증 절차: tech-source-credibility v1.0 프레임워크 (authority_score + Tier + bias_flags)
- 종합 절차: tech-critical-synthesis v1.0 6단계 (Tag→Cluster→Conflict→Gap→Timeline→Limitations)
- year_range: 2024-2026 (최근 24개월)

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 20 | 80% |
| Tier 1 | 2 | 8% |
| Tier 2 | 3 | 12% |
| Tier 3 | 0 | 0% |
| **Reproducible** | 6 | 24% |
| **Peer-reviewed** | 0 | 0% |
| **Preprint** | 8 | 32% |
| **Conflicts of interest flagged (vendor_pitch)** | 5 | 20% |

검증 노트: openai.com·gartner.com은 HTTP 403(Cloudflare bot-block)이나 콘텐츠 부재가 아니며 다중 2차 보도·공식 문서로 메타데이터를 교차 확인해 verifiable로 보존했다. arxiv export API는 429 throttle로 site:arxiv.org WebSearch를 폴백 사용했고 스킴은 https 정상이다. anthropic.com·docs.langchain.com은 본문 200 일치를 확인했다. peer-reviewed 0건은 본 주제(2024~2026 신생)의 특성이며, §6-2에 평가 표준 부재를 Insufficient evidence로 명시했다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| LLM | Large Language Model | 대규모 언어 모델 |
| MCP | Model Context Protocol | 모델·도구 연결 표준 프로토콜 |
| ADK | Agent Development Kit | Google의 에이전트 개발 프레임워크 |
| RFT | Reinforcement Fine-Tuning | 강화학습 기반 미세조정 |
| ACG | Agentic Computation Graph | 실행 가능 LLM 워크플로 통합 추상 |
| DAAO | Difficulty-Aware Agentic Orchestration | 난이도 적응 오케스트레이션 |
| IRL | Implementation Readiness Level | 도입 성숙도 1~9 척도 (NASA TRL 어댑테이션) |
| LCEL | LangChain Expression Language | LangChain의 선형 체인 표현 언어 |
| PII | Personally Identifiable Information | 개인 식별 정보 |
| ARR | Annual Recurring Revenue | 연간 반복 매출 |
| PoC | Proof of Concept | 개념 증명 |
| TRL | Technology Readiness Level | 기술 성숙도 (NASA 척도) |

### 9-4. 확장 — 빌더 카테고리 4분류 요약

| 카테고리 | 대표 | 인터페이스 | 모델 종속 | 출처 |
|----------|------|-----------|----------|------|
| 시각 빌더(독점) | OpenAI Agent Builder | drag-and-drop | 높음 | [S-01, S-24] |
| 엔터프라이즈 인프라 | Vertex ADK·Bedrock AgentCore·Azure Foundry | 시각+코드 | 중간 | [S-04, S-05, S-06] |
| code-first SDK | LangGraph | 코드 | 낮음 | [S-21] |
| 자동화 빌더 | n8n·Flowise | 시각 | 낮음 | [S-23, S-24] |

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.0.1 (deep-tech). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제.*
*생성: 2026-06-05*

<!-- nav-start -->
---

← [이전 2026-06-04](<20260604-AI-기술리서치-perplexity-hybrid-local-cloud-inference>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-05](<20260605-AI-기술리서치-claude-agent-teams>) →
<!-- nav-end -->
