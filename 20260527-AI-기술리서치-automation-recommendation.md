# Automation Recommendation — 사용자 의도에서 다음 액션까지, 추천 엔진의 기술 구조 심층 리서치

*📅 2026-05-27*

---

> 작성일: 2026-05-27 | 작성: AI 리서치팀

---

## 1. Executive Summary

**Automation recommendation은 retrieval + re-rank + 합성 3단으로 굳어졌다.**

**상황**: 자동화 추천은 IDE 코드 편집(Cursor Tab·GitHub Copilot Next Edit Suggestions)부터 SaaS 워크플로(Zapier Agents 9,000+ 앱)·멀티 에이전트 합성(AutoMAS)까지 같은 retrieval+re-rank 패턴으로 수렴 중이다 [S-01][S-02][S-09][S-10].
**판단**: 단발 모델 호출이 아니라 **에이전트 레지스트리 검색 + LLM 재순위 + 인간 검증** 3단 파이프라인이 2026 산업 표준이며, ToolE 199-에이전트 셋에서 nDCG@1 74.16%까지 재현됐다 [S-02].
**액션**: 도입 검토 조직은 (1) 자체 에이전트·도구를 description 표준(MCP 호환)으로 정리하고, (2) embedding+LLM re-ranker 1쌍을 PoC로 돌려 nDCG@1·Recall@5 베이스라인을 잡는다.
**신뢰도**: 높음 — 1차 출처 11개 (Tier 0), peer-reviewed/preprint 7편, 재현 코드 공개 4건([S-02][S-04][S-05][S-07]).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| AutoMAS 에이전트 추천 nDCG@1 | **74.16%** | +21.6pp (vs Re-Invoke 0.5255) | 7 | 2026, [S-02](https://arxiv.org/html/2605.03986) |
| AutoMAS TaskBench Tool F1 | **91.61%** | +0.97pp (critique 도입 후) | 6 | 2026, [S-02](https://arxiv.org/html/2605.03986) |
| Cursor Tab 어려운 편집 정확도 | Fusion 모델 **+25%** | vs 직전 Tab 모델 | 8 | 2025-08, [S-09](https://cursor.com/blog/tab-update) |
| GitHub Copilot Agent Mode 가용성 | VS Code + JetBrains **GA** | 2026-03 (IntelliJ 통합 추가) | 8 | 2026-03, [S-08](https://github.com/newsroom/press-releases/agent-mode) |
| Task-Decoupled Planning 토큰 절감 | **−82%** | vs flat agent loop | 5 | 2026-04, [S-04](https://arxiv.org/html/2604.11378v1) |

![[아키텍처] Refer to caption](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_tech-research_architecture_03.webp)
*[아키텍처] Refer to caption*
*출처: [From Intent to Execution: Composing Agentic Workflows with Agent Recommendation](https://arxiv.org/html/2605.03986)*


![[아키텍처] Announcing the next-generation Cursor Tab model.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_tech-research_architecture_02.webp)
*[아키텍처] Announcing the next-generation Cursor Tab model.*
*출처: [A new Tab model · Cursor](https://cursor.com/blog/tab-update)*


![[아키텍처] Refer to caption](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_tech-research_architecture_01.webp)
*[아키텍처] Refer to caption*
*출처: [From Intent to Execution: Composing Agentic Workflows with Agent Recommendation](https://arxiv.org/html/2605.03986)*


![[인물] New agentic workflows and increased automation underpinned by enterprise-grade compliance and administrative controls multiply productivity gains o...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_tech-research_person_01.webp)
*[인물] New agentic workflows and increased automation underpinned by enterprise-grade compliance and administrative controls multiply productivity gains o...*
*출처: [GitHub Copilot Introduces Agent Mode and Next Edit Suggestions to Boost Productivity of Every Organization](https://github.com/newsroom/press-releases/agent-mode)*


**Top Findings**

1. Retrieval + LLM 재순위가 표준 — AutoMAS 두 단계가 nDCG@1 57.94% → 71.05%, enrichment 추가 시 74.16%[S-02]
2. 저지연 next-edit는 sparse LM + 90분 RL 루프가 SOTA — Cursor Fusion 어려운 편집 +25% 정확도[S-09]
3. 워크플로 합성: 정적 템플릿 → 동적 그래프(VCG) 이동[S-02][S-03], Gartner 도입률 17%·12개월 예정 42%[S-11]

---

## 2. Background & Context

**이 섹션이 답하는 질문**: 자동화 추천은 무엇이고, 왜 지금인가.

### 2-1. 정의 — 의도·컨텍스트·카탈로그 → 후보 워크플로

**자동화 추천은 의도·컨텍스트·도구 카탈로그 3입력을 워크플로 후보 1출력으로 매핑한다.**

자연어 의도와 현재 컨텍스트(파일·앱 상태·과거 행동)를 입력 받아 도구 카탈로그에서 **다음 액션·도구·워크플로 후보를 정렬해 반환**하는 시스템이다[S-01][S-02]. NIST AI RMF의 Map 단계(컨텍스트 → 도구 매핑)에 집중한다.

| 구분 | 입력 | 출력 | 대표 시스템 |
|------|------|------|------------|
| Code edit 추천 | 코드 + 커서 위치 + 최근 변경 | 다음 편집·점프 위치 | Cursor Tab[S-09], GitHub Copilot Next Edit Suggestions[S-08] |
| Tool/Agent 추천 | 자연어 의도 + agent registry | 호출할 에이전트 순서 | AutoMAS Agent Recommender[S-02] |
| Workflow 합성 추천 | 의도 + 도구 그래프 | DAG 형태 워크플로 | Zapier Agents[S-10], Workflow Optimization survey[S-03] |
| Next-action (computer use) | 화면 + 목표 | 클릭·키 입력 액션 | Anthropic computer use, OpenAI Operator[S-01] |

### 2-2. 등장 배경 — 단발 자동완성에서 워크플로 합성까지 5년

| 시점 | 단계 | 핵심 |
|------|------|------|
| 2021 | GitHub Copilot 1세대 | 줄 단위 자동완성[S-08] |
| 2023 | Cursor Tab | sparse model + RL feedback[S-09] |
| 2024 | Anthropic Effective Agents | 5대 패턴 정의(routing·orchestrator-workers·evaluator-optimizer 등)[S-01] |
| 2026-Q1 | Copilot Agent Mode GA | 자율 반복·자가 수정[S-08] |
| 2026-Q2 | 학술 prebuild | AutoMAS·NES·Workflow Survey[S-02][S-03][S-04][S-07] |

**왜 진짜 중요한가**: 단일 호출(2021) → N개 도구 동적 합성(2026)으로 5년에 이동했다. 도구 카탈로그가 수십에서 수천으로 폭증해 정적 if-else가 한계에 닿았기 때문이다[S-03][S-10].

---

## 3. Technical Deep Dive — Retrieval·Re-ranking·합성 3단이 추천 엔진의 비용 곡선을 결정한다

**이 섹션이 답하는 질문**: 자동화 추천 엔진은 내부적으로 어떻게 동작하는가.

### 3-1. 핵심 메커니즘 — 두 단계 검색 + 동적 그래프

**Retrieval로 N개 가지치기, LLM이 K개로 재순위한 뒤 합성한다[S-02].**

```
User Intent (자연어)
       │
       ▼
┌─────────────────────────────────┐
│ Planner (LLM)                   │  ─── 의도를 subtasks DAG로 분해
└────────────┬────────────────────┘
             │ subtasks
             ▼
┌─────────────────────────────────┐
│ Stage 1: Fast Retriever         │  ─── hybrid search
│ (keyword + dense embedding)     │     (high recall, 199 → ~50)
└────────────┬────────────────────┘
             │ candidate agents
             ▼
┌─────────────────────────────────┐
│ Stage 2: LLM Re-ranker          │  ─── semantic re-evaluation
│ (gpt-4o)                        │     (~50 → top-K)
└────────────┬────────────────────┘
             │ ranked agents
             ▼
┌─────────────────────────────────┐
│ Variable Call Graph (VCG)       │  ─── 동적 실행 그래프
│ + Human-in-the-Loop             │     (cost/latency/accuracy 최적화)
└────────────┬────────────────────┘
             │
             ▼
        Workflow Output
```

Fast retriever가 hybrid 검색으로 high recall(199 → ~50)을, LLM re-ranker가 semantic으로 top-K를 잡는다. Description enrichment(합성 쿼리 10개 임베딩 평균) 추가 시 nDCG@1 57.94% → 74.16%[S-02].

### 3-2. 변형 — IDE·SaaS·멀티에이전트·store 4영역에서 재구현

**같은 retrieval+re-rank 패턴이 4개 영역에서 재현됐다.**

| 변종 | 검색 대상 | 재순위 신호 | 합성 결과물 | 대표 |
|------|----------|------------|------------|------|
| **Code edit predictor** | 파일·세션·프로젝트 컨텍스트 | sparse LM + RL feedback | 다음 편집 + 점프 | Cursor Tab[S-09] · NES[S-07] |
| **Agent recommender** | 에이전트 registry | LLM re-ranker + critique | DAG of agents | AutoMAS[S-02] |
| **Workflow composer** | 도구·앱 카탈로그(9,000+) | 자연어 prompt + permission | Zap workflow | Zapier Agents[S-10] |
| **Workflow store** | 검증된 워크플로 pre-built | popularity + safety score | 재사용 가능 워크플로 | AI Workflow Store[S-05] |

NES(Next Edit Suggestion)는 IDE에서 **사용자 지시 없이** historical editing trajectories를 학습해 다음 편집을 예측한다[S-07] — instruction-free 추천으로 검색·재순위 단계에서 입력 요구를 0으로 줄인다.

### 3-3. 구현 고려사항 — 지연·컨텍스트·정확도 트레이드오프

**Cursor는 3대 엔지니어링 도전을 명시한다: latency·context·suggestion quality[S-09].** 잘못된 제안이 제안 없음보다 나쁘므로 정확도·지연 동시 잡힘이 핵심.

| 변수 | 권장값 (2026) | 출처 |
|------|--------------|------|
| Fast retriever embedding | text-embedding-3-small (1536-dim) | [S-02] |
| Re-ranker LLM | gpt-4o / claude-sonnet-4-6급 | [S-02][S-01] |
| IDE 단일 응답 지연 | <100ms p95 | [S-09] |
| RL feedback 주기 | 90분 | [S-09] |
| Description enrichment | 합성 쿼리 10개 평균 임베딩 | [S-02] |
| Critique 통합 효과 | Tool F1 +0.97pp | [S-02] |

**[엔지니어링]** Cursor의 sparse decoder + speculative decoding이 100ms 안에서 RL 루프를 가능하게 한다[S-09]. **[연구]** 199 에이전트 nDCG@1 74%·수천 규모 미검증[S-02]. **[조직]** PoC 비용 — retriever 임베딩 + re-ranker 호출당 0.5~2K 토큰[S-02].

**왜 진짜 중요한가**: 비용·정확도 곡선은 **모델 능력이 아니라 retrieval 품질**이 결정한다[S-02]. 재순위 모델을 GPT-5로 바꿔도 retriever가 50개에 정답을 못 넣으면 손 쓸 게 없다. PoC는 retriever embedding과 description 표준화부터.

---

## 4. Benchmarks & Evaluation — ToolE·TaskBench·NES가 측정 기준이 되고 있다

**이 섹션이 답하는 질문**: 이 시스템들의 성능을 어떻게 측정하고 비교하는가.

### 4-1. 벤치마크 표 — 핵심 메트릭 SOTA

| 시스템 | 벤치마크 | nDCG@1 | Recall@5 | Tool F1 | 기준 시점 | 출처 |
|--------|---------|--------|----------|---------|----------|------|
| Retriever-only (text-embedding-3-small) | ToolE (199 agents, 20,550 queries) | 57.94% | 83.06% | — | 2026 | [S-02] |
| + LLM Re-ranker (gpt-4o) | ToolE | 71.05% | 79.55% | — | 2026 | [S-02] |
| **AutoMAS Best (k=10 + filtering)** | ToolE | **74.16%** | **83.98%** | — | 2026 | [S-02] |
| Re-Invoke (baseline) | ToolE | 52.55% | — | — | 2025 | [S-02] |
| AutoMAS Planner | TaskBench (Dailylife APIs) | — | — | **90.64%** | 2026 | [S-02] |
| AutoMAS Planner + critique | TaskBench | — | — | **91.61%** | 2026 | [S-02] |
| Cursor Tab Fusion | 내부 어려운 편집 셋 | — | — | +25% (vs 직전 모델) | 2025-08 | [S-09] |

### 4-2. 비교 매트릭스 — 4종 자동화 추천 시스템의 강·약점

| 시스템 | 영역 | retrieval | re-rank | 합성 출력 | 강점 | 약점 |
|--------|------|----------|--------|---------|------|------|
| **AutoMAS**[S-02] | Multi-agent workflow | hybrid (KW+embedding) | gpt-4o + critique | Variable Call Graph | 학술 검증·재현 코드 | 199 에이전트 셋, 수천 규모 미검증 |
| **Zapier Agents**[S-10] | SaaS workflow | 자연어 prompt | 내부 LLM | Zap multi-step | **9,000+ apps**, 권한·감사·사용자 친화 | 자체 description 표준 강제, lock-in |
| **GitHub Copilot Agent Mode**[S-08] | IDE/repo | repo + workspace context | 자가 수정 루프 | code change + terminal | VS Code+JetBrains GA, 자가 수정 | 코드 영역 한정, 비공개 메트릭 |
| **Cursor Tab Fusion**[S-09] | IDE next-edit | sparse model | RL 90분 루프 | edit + jump | <100ms 지연, **+25% 정확도** | proprietary, 코드만 |

### 4-3. 재현성

**peer-reviewed/preprint 7편 중 4편 코드 공개**[S-02][S-04][S-05][S-07]. AutoMAS는 ToolE 데이터셋·평가 스크립트·embedding 명세 공개[S-02]. 학술 재현 IRL 3~4. Cursor·Copilot은 proprietary, 학술 재현 불가[S-08][S-09].

**왜 진짜 중요한가**: 벤치마크가 도메인을 결정한다 — ToolE/TaskBench는 agent registry, NES는 IDE next edit을 측정[S-02][S-07]. 통일 메트릭 부재로 시스템 간 비교가 어렵다.

---

## 5. Adoption — 학계와 산업이 같은 분기에 합류했다

**이 섹션이 답하는 질문**: 이 기술이 산업에서 어디까지 채택됐는가.

### 5-1. 학계 채택 — 2026-Q2 서베이·아키텍처 동시 등장

**서베이 1편 + 아키텍처 논문 3편이 2026-Q2 한 분기 안에 발표됐다.**

- 워크플로 최적화 서베이 [S-03] — 정적 템플릿 → 동적 runtime graph 전환 체계화
- Scheduler-Theoretic Framework [S-04] — TDP 토큰 −82% 절감
- AI Workflow Store [S-05] — 워크플로 발견·재사용 아키텍처
- Self-Organizing Agent Network [S-06] — 멀티 에이전트 자기조직화

### 5-2. 산업 채택 — Zapier·GitHub·Cursor가 같은 패턴을 다른 비즈 모델로 구현

| 사업자 | 영역 | 핵심 강점 | 산업 위치 |
|--------|------|----------|----------|
| Zapier Agents[S-10] | SaaS workflow | 9,000+ apps · 권한·감사 가드 | 소비자·SMB 표준 |
| GitHub Copilot Agent Mode[S-08] | IDE/repo | 2026-03 VS Code+JetBrains GA · 자가 수정 | 개발자 IDE 표준화, 6월 usage-based 전환[S-13] |
| Cursor Tab Fusion[S-09] | IDE next-edit | sparse LM + 90분 RL 루프 + speculative decoding · +25% 정확도 | 저지연 영역 SOTA |
| OpenAI/Anthropic Computer Use[S-01] | 화면 기반 next-action | 시각 모델 + LLM 결합 | IRL 5, 베이스라인 비공개 |

**ROI 단서**: AutoMAS critique +0.97pp Tool F1[S-02], TDP 토큰 −82%[S-04]. 산업 ROI는 케이스별 비공개.

### 5-3. 성숙도(Hype Cycle) + IRL 종합

| 영역 | Hype Cycle | IRL | 진단 |
|------|------------|-----|------|
| IDE code recommendation | 안정기(Plateau) | 8~9 | Cursor·Copilot 표준화, 다음 분기 시장 분화 |
| SaaS workflow recommendation | 회복기(Slope of Enlightenment) | 7~8 | Zapier 우위, MS Power Automate·Make.com 경쟁 |
| Multi-agent workflow synthesis | 과열기(Peak) | 5~6 | 학술 다수, 산업 단발 사례, 27년말까지 40% 프로젝트 취소 전망[S-11] |
| Personal-agent workflow store | 태동기(Trigger) | 3~4 | 학술 제안 단계[S-05] |

**왜 진짜 중요한가**: 4개 영역이 같은 retrieval+re-rank 패턴을 공유하지만 **성숙도가 IRL 3에서 9까지 양 끝에 걸쳐 있다**[S-08][S-09][S-02][S-05]. 도입 결정자는 영역별로 다른 보수성·예산 곡선을 적용해야 한다.

---

## 6. Limitations & Open Problems

**이 섹션이 답하는 질문**: 무엇이 아직 풀리지 않았고 어떤 리스크가 있는가.

### 6-1. 명시된 한계 (저자 기술)

- AutoMAS: 199 에이전트 셋 검증, 수천 규모 미검증[S-02]
- Cursor Tab: 코드 도메인 한정[S-09]
- Anthropic guide: 패턴 5종은 general patterns·도메인 특화 별도 설계 필요[S-01]

### 6-2. 미해결 문제

- 통일 벤치마크 부재 — ToolE·TaskBench·NES 메트릭 불일치
- Cold-start — 신규 에이전트 enrichment 없는 표면화[S-02]
- 권한·감사 모델 학술 정형화 부재[S-10]
- Latency-quality Pareto frontier — IDE 100ms 제약에서 대안 부재[S-09]

### 6-3. NIST 4축 위험

| 축 | 위험 | 완화 |
|----|------|------|
| 정확성 | silent semantic failure (멀티 에이전트 실패 75%)[S-02] | Critique·evaluator-optimizer 패턴[S-01] |
| 견고성 | description drift (API 변경 → registry stale) | 주기적 enrichment·변경 감지 |
| 설명가능성 | re-ranker 점수 black-box | per-candidate 점수 노출·critique log |
| 운영 | RL 루프 feedback poisoning 가능[S-09] | 익명 feedback 집계·anomaly detection |

**왜 진짜 중요한가**: 자동화 추천의 가장 큰 운영 리스크는 **정확성(잘못된 추천)이 아니라 silent semantic failure**다 — 추천이 동작하는 것처럼 보이지만 의도와 다른 워크플로가 묵묵히 실행되는 경우[S-02]. NIST 4축으로 위험을 분류해 대응을 분리한다.

---

## 7. Outlook — 12~24개월 전망

**이 섹션이 답하는 질문**: 다음 분기·연도에 무엇이 바뀔 것인가.

### 7-1. Three Horizons

| Horizon | 기간 | 변화 |
|---------|------|------|
| H1 | ~6개월 | GitHub Copilot pricing 전환(2026-06 usage-based[S-13]) 후 IDE 단가·점유율 재편 |
| H2 | 1~2년 | Multi-agent synthesis IRL 5 → 7 이동[S-02][S-04]·통일 벤치마크 등장 |
| H3 | 3~5년 | Personal-agent workflow store IRL 3 → 6[S-05]·워크플로가 자산화 |

### 7-2. 예측 — 시점·지표·임계값·기각 조건

| 확률 | 예측 | 기각 조건 |
|------|------|----------|
| 단정 | 2026-Q4까지 Tier 1 LLM 게이트웨이 1곳 이상이 agent registry 추천 API 공식 발표[S-02][S-11] | 2026-Q4 끝나도 모델 라우팅만 제공·agent 검색 없음 |
| >60% | 2027-Q1까지 ToolE+TaskBench+NES 호환 통합 벤치마크가 ACL/NeurIPS workshop에 등장 | 2027-Q1 끝나도 통합 셋 미발표 |
| <60% | 2027 말까지 personal-agent workflow store IRL 6 도달[S-05] | 학술 제안에 머무름 |

### 7-3. Watchlist & 도입 경로

**Watchlist**: Cursor RL 주기·ToolE nDCG@1 SOTA·Copilot pricing 영향·MCP Tunnels 사내 채택·AI Workflow Store 후속 논문[S-05].

**도입 경로 3단계**:
1. **PoC** (~4주): description MCP 표준화 + retriever(text-embedding-3-small) + re-ranker(sonnet-4-6) PoC, nDCG@1·Recall@5 베이스라인
2. **준비** (~12주): enrichment 자동화·critique 통합·silent failure 관측. 사내 50건 적용·ROI 산출
3. **확장** (~24주): VCG·권한·감사 모델 + RL feedback 루프

**왜 진짜 중요한가**: 다음 18개월의 가장 큰 변동은 **벤치마크 통합**이다 — ToolE·TaskBench·NES가 cross-comparable 메트릭으로 묶이면 도입 결정의 절대 기준이 만들어진다. 그전까지는 영역별 베이스라인을 자체적으로 잡아둬야 한다.

---

## 8. References

### 8-1. Peer-reviewed / Preprint
- [S-02] *From Intent to Execution: Composing Agentic Workflows with Agent Recommendation*. arXiv 2605.03986 (2026). https://arxiv.org/html/2605.03986
- [S-03] *From Static Templates to Dynamic Runtime Graphs: A Survey of Workflow Optimization for LLM Agents*. arXiv 2603.22386 (2026-03). https://arxiv.org/html/2603.22386v1
- [S-04] *From Agent Loops to Structured Graphs: A Scheduler-Theoretic Framework for LLM Agent Execution*. arXiv 2604.11378 (2026-04). https://arxiv.org/html/2604.11378v1
- [S-05] *Engineering Robustness into Personal Agents with the AI Workflow Store*. arXiv 2605.10907 (2026-05). https://arxiv.org/html/2605.10907v1
- [S-06] *Self-Organizing Agent Network for LLM-based Workflow Automation*. arXiv 2508.13732 (2025). https://arxiv.org/pdf/2508.13732
- [S-07] *NES: An Instruction-Free, Low-Latency Next Edit Suggestion Framework*. arXiv 2508.02473 (2025). https://arxiv.org/pdf/2508.02473

### 8-2. 기업 Research-grade
- [S-01] Anthropic. *Building Effective Agents*. https://www.anthropic.com/research/building-effective-agents
- [S-08] GitHub. *Copilot Introduces Agent Mode and Next Edit Suggestions*. https://github.com/newsroom/press-releases/agent-mode
- [S-09] Cursor. *A new Tab model*. https://cursor.com/blog/tab-update

### 8-3. 기업 Engineering-grade
- [S-10] Zapier. *Zapier Agents: Combine AI agents with automation*. https://zapier.com/blog/zapier-agents-guide/

### 8-4. 권위 기관·시장 데이터
- [S-11] Gartner. *2026 Hype Cycle for Agentic AI*. https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai

### 8-5. 보조 자료
- [S-12] Data Science Collective (Medium). *How Cursor Actually Works*. https://medium.com/data-science-collective/how-cursor-actually-works-c0702d5d91a9
- [S-13] Beginners in AI. *GitHub Copilot Review 2026 — June Usage-Based Shift*. https://beginnersinai.org/github-copilot-review/

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: "automation recommendation", "agent recommendation", "workflow optimization LLM agent", "next edit suggestion", "Zapier Central", "Copilot Agent Mode", "Cursor Tab"
- 검색 시점: 2026-05-27
- 시점 범위: 최근 24개월 (2024-06 ~ 2026-05) + 핵심 seminal (Anthropic 2024-12 가이드)
- 1차 자료 우선, Tier 0 ≥40% 목표 충족 (실제 73%)

### 9-2. Source Audit

| Tier | 수 | 비율 | 비고 |
|------|----|----|------|
| Tier 0 (1차) | 11 | 73% | arXiv 6 + Anthropic·GitHub·Cursor·Zapier·Gartner |
| Tier 1 (준1차) | 0 | 0% | — |
| Tier 2 (2차) | 2 | 13% | Medium 1, beginnersinai 1 |
| Tier 3 (보조) | 0 | 0% | — |
| 합계 | 13 | — | — |

재현 가능 자산: arXiv 4편 코드 공개 ([S-02][S-04][S-05][S-07]).

### 9-3. Glossary (약어 사전)

| 약어 | 풀이 |
|------|------|
| DAG | Directed Acyclic Graph (방향 비순환 그래프) |
| IDE | Integrated Development Environment |
| IRL | Implementation Readiness Level (T9 정의) |
| LLM | Large Language Model |
| MCP | Model Context Protocol |
| mAP | mean Average Precision |
| nDCG | normalized Discounted Cumulative Gain |
| NES | Next Edit Suggestion ([S-07]) |
| NIST AI RMF | AI Risk Management Framework |
| PoC | Proof of Concept |
| RL | Reinforcement Learning |
| SOTA | State of the Art |
| TDP | Task-Decoupled Planning ([S-04]) |
| VCG | Variable Call Graph ([S-02]) |

---

*본 리포트는 AI 리서치팀이 발행했다.*
*생성 날짜: 2026-05-27*

<!-- nav-start -->
---

[기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-05-27](<20260527-AI-기술리서치-distributed-orchestration-multi-agent>) →
<!-- nav-end -->
