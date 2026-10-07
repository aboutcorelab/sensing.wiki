# 멀티 에이전트(서브 에이전트) 구조의 장단점 — 성능·비용·실패 모드 심층 분석

*📅 2026-05-26*

---

> 작성일: 2026-05-26 | 작성: AI 리서치팀

## 1. Executive Summary — 멀티 에이전트는 "토큰 15배·성능 +90%" 또는 "단일이 더 낫다"로 갈린다

**상황**: Anthropic·Claude Code·LangGraph·CrewAI·AutoGen·MetaGPT 등이 빌트인 서브 에이전트(Explore·Plan·General 등) 구조를 표준화했다.
**판단**: 멀티 에이전트는 토큰을 단일 챗 대비 약 15배 소비하지만 breadth-first 리서치 같은 병렬화 가능 작업에서 단일 Opus 4 대비 90.2% 우세하다. 반대로 multi-hop 추론은 동일 토큰 예산에서 단일이 동등하거나 더 낫다.
**액션**: 작업 유형 매트릭스(병렬화 가능성 × 검증 가능성)로 단일/멀티를 분기 적용하고, 멀티 채택 시 silent 실패 관측(observability)을 1급 조건으로 둔다.
**신뢰도**: 높음 — Anthropic 자체 데이터, Stanford 4월 논문, BudgetMLAgent·MAST-Data 등 1차/학술 출처 5건과 [Gartner 2026 Hype Cycle for Agentic AI](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) 교차 검증.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | 기준/출처 |
|------|------|----------|
| 토큰 소비 배수 (멀티 vs 단일 챗) | **약 15배** | 2025-06, [Anthropic engineering](https://blog.bytebytego.com/p/how-anthropic-built-a-multi-agent) |
| 멀티 우세 (breadth-first research) | **+90.2%** vs 단일 Opus 4 (Opus 오케스트레이터+Sonnet 서브) | 2025-06, [Anthropic](https://blog.bytebytego.com/p/how-anthropic-built-a-multi-agent) |
| 단일 우세 (multi-hop reasoning, 동일 토큰 예산) | **단일이 동등/우세** | 2026-04, [Stanford arXiv 2604.02460](https://arxiv.org/html/2604.02460v1) |
| 모델 라우팅 비용 절감 (BudgetMLAgent) | **$0.931→$0.054/run (-94.2%)**, 성공률 32.95% vs 22.72% | 2024-11, [arXiv 2411.07464](https://arxiv.org/pdf/2411.07464) |
| 실패 모드 분포 | **75.17% silent semantic**, 24.83% 명시적 (14종 분류, 3 카테고리) | 2025, MAST-Data |

![[핵심 내용] Refer to caption](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260526/20260526_marketing_key_content_01.webp)
*[핵심 내용] Refer to caption*
*출처: [Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets](https://arxiv.org/html/2604.02460v1)*


![[아키텍처] Refer to caption](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260526/20260526_marketing_architecture_02.webp)
*[아키텍처] Refer to caption*
*출처: [Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets](https://arxiv.org/html/2604.02460v1)*


![[아키텍처] In this article, we will understand the architecture of the multi-agent research system that Anthropic built.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260526/20260526_marketing_architecture_01.webp)
*[아키텍처] In this article, we will understand the architecture of the multi-agent research system that Anthropic built.*
*출처: [How Anthropic Built a Multi-Agent Research System](https://blog.bytebytego.com/p/how-anthropic-built-a-multi-agent)*


**핵심 트렌드 3줄** (단정문 + 수치)
- **멀티 에이전트의 성능 우위는 "병렬 가능 작업"에 한정된다** — Anthropic 자체 연구에서 90.2% 우세는 breadth-first 리서치, 단일 LLM의 multi-hop 추론은 동일 토큰 예산이면 단일이 매칭/우세다.
- **비용은 15배 부담과 94% 절감이 한 구조 안에 공존한다** — 동질 모델 병렬은 15배, 이종 모델 라우팅(BudgetMLAgent류)은 -94.2%로 갈린다.
- **운영 실패의 75%가 silent semantic이다** — 멀티 에이전트의 가장 큰 비용은 토큰이 아니라 디버깅·관측 부재다.

---

## 2. 성능 분기 — breadth-first는 멀티, multi-hop은 단일이 앞선다

**성숙도**: 과열기(Peak of Inflated Expectations) — [Gartner 2026 Hype Cycle](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai). 주류 도입까지 2~5년(H2).

**데이터 근거**:
- **멀티 우세 케이스**: Anthropic 자체 평가에서 Opus 4 오케스트레이터 + Sonnet 4 서브 구조가 단일 Opus 4 대비 **+90.2%** 우세였다. 핵심은 "subagents가 독립 컨텍스트 윈도우에서 병렬로 추론"하는 구조다([Anthropic, 2025-06](https://blog.bytebytego.com/p/how-anthropic-built-a-multi-agent)).
- **단일 우세 케이스**: Stanford 4월 논문은 "거의 모든 멀티 에이전트 벤치마크가 동일 thinking-token budget 비교를 안 한다"고 지적하고, 예산 동일화 시 multi-hop reasoning에서 **단일 에이전트가 매칭·우세**한다고 보고했다([arXiv 2604.02460, 2026-04](https://arxiv.org/html/2604.02460v1)).
- **Claude Code 빌트인 3종 서브 에이전트**: **Explore**(Haiku 기본, 읽기 전용 코드 탐색), **Plan**(plan mode 컨텍스트 수집), **General-purpose**(탐색+수정). 각각 독립 컨텍스트·툴 권한·시스템 프롬프트, 서브가 다른 서브를 못 생성([Claude Code Docs](https://code.claude.com/docs/en/sub-agents)).

![[아키텍처] Create and use specialized AI subagents in Claude Code for task-specific workflows and improved context management.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260526/20260526_marketing_architecture_03.webp)
*[아키텍처] Create and use specialized AI subagents in Claude Code for task-specific workflows and improved context management.*
*출처: [Create custom subagents - Claude Code Docs](https://code.claude.com/docs/en/sub-agents)*


**[함의]** 작업이 "병렬 가능·서로 독립 정보 조각"이면 멀티가 90%+ 이득. 작업이 "단계 의존·체인 추론"이면 단일이 더 효율적이다. 둘을 작업 유형으로 분기해야 한다.

**지켜볼 것**: TheAgentCompany·MAESTRO 같은 벤치마크의 단일/멀티 동등 예산 비교 결과. Anthropic 후속 평가에서 multi-hop 영역 보강 여부.

---

## 3. 비용 분기 — 토큰 15배 부담과 모델 라우팅 94% 절감이 공존한다

**성숙도**: 회복기(Slope of Enlightenment), 가격 안정화 6~12개월(H1).

**데이터 근거**:
- **부담 신호**: Anthropic은 멀티 에이전트가 단일 챗 대비 **약 15배 토큰**을 쓴다고 명시했다. 결과 가치가 비용을 상회하는 태스크에만 정당화된다([Anthropic, 2025-06](https://blog.bytebytego.com/p/how-anthropic-built-a-multi-agent)).
- **절감 신호 (이종 모델 라우팅)**: BudgetMLAgent는 강력 모델(orchestrator) + 저가 모델(worker) 혼합으로 GPT-4 단일 대비 **per-run 비용 $0.931 → $0.054(-94.2%)**, 동시에 성공률을 22.72% → 32.95%로 끌어올렸다([arXiv 2411.07464](https://arxiv.org/pdf/2411.07464)).
- **현재 단가 (2026-05)**: Opus 4.7 $5/$25, Sonnet 4.6 $3/$15, Haiku 4.5 $1/$5 per 1M tokens. Opus 4.7은 새 tokenizer로 같은 입력에서 토큰을 최대 35% 더 생성해 **실효 단가가 35% 상승** 가능. Batch -50%, prompt cache -90%, 1M 컨텍스트 평탄 가격([Anthropic 2026 pricing](https://www.cloudzero.com/blog/claude-api-pricing/)).

**[함의]** 동질 모델 병렬은 15배 부담을 진다. 이종 라우팅(Opus 오케스트레이터 + Haiku 서브 + 캐시)으로 비용 곡선을 단일 대비 **+ 적게** 만들 여지가 있다. 멀티 구조 자체보다 모델 선택·캐시 전략이 비용을 가른다.

**지켜볼 것**: Claude Code 서브에이전트의 Haiku 기본값(Explore)의 실측 효과. prompt cache 활용 패턴 보고.

---

## 4. 실패 모드 — 멀티 에이전트 장애의 75%가 silent semantic이다

**성숙도**: 태동기→과열기, 표준화까지 12~18개월(H2).

**데이터 근거**:
- **MAST-Data 분류**: 멀티 에이전트 실패 14종, 3 카테고리(시스템 설계 문제 / 에이전트 간 misalignment / 태스크 검증 실패). **75.17%가 silent semantic**, 24.83%만 명시적 에러로 드러남.
- **특징 실패 모드**: "over-exploration & drift" — 서브 에이전트들이 분기 질문을 가지치기 없이 탐색하다가 원래 질문을 잃는다.
- **Claude Code 안전 가드**: 서브 에이전트가 다른 서브를 못 만들어 무한 중첩 방지. Explore/Plan은 CLAUDE.md와 git status를 의도적으로 생략해 컨텍스트 오염 회피([Claude Code Docs](https://code.claude.com/docs/en/sub-agents)).
- **프레임워크 성숙도**: LangGraph는 **LangSmith + 체크포인트 + 스트리밍**으로 생산 가시성 최고. CrewAI는 중간(체크포인트 제한). AutoGen은 **유지보수 모드**(MS가 Agent Framework로 전환)([2026 비교](https://www.meta-intelligence.tech/en/insight-ai-agent-frameworks)).

![[핵심 내용] A network diagram illustrating multiple AI agent nodes interconnecting and collaborating](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260526/20260526_marketing_key_content_02.webp)
*[핵심 내용] A network diagram illustrating multiple AI agent nodes interconnecting and collaborating*
*출처: [LangGraph vs CrewAI vs AutoGen: AI Agent Framework Comparison [2026] | Meta Intelligence](https://www.meta-intelligence.tech/en/insight-ai-agent-frameworks)*


**[함의]** 멀티 에이전트의 가장 큰 비용은 토큰이 아니라 **관측 부재로 인한 silent 실패**다. 단순 500 에러·timeout만 보면 4건 중 3건을 못 잡는다. 도입 시 LangSmith 같은 LLM observability를 1급 조건으로 둔다.

**지켜볼 것**: MAST-Data 14종 패턴별 자동 탐지기 등장. AutoGen 후속(MS Agent Framework) 안정화.

---

## 5. 결정 — 작업 유형 매트릭스로 단일/멀티를 분기하고 관측을 의무화한다

**작업 유형 분기 매트릭스**

| 작업 유형 | 권장 구조 | 근거 |
|----------|----------|------|
| 병렬 정보 수집(리서치·코드 탐색·웹 스크레이프) | **멀티(서브 에이전트 병렬)** | Anthropic +90.2%, Claude Code Explore 패턴 |
| Multi-hop 의존 추론(증명·계획·수학) | **단일(고성능 모델·thinking budget)** | Stanford 2604.02460 동일 예산 |
| 반복 사무·정형 자동화 | **멀티 + 모델 라우팅** | BudgetMLAgent -94.2%, 단가 차등 |
| 사내 코드 리팩터 | **Claude Code Explore + Plan + General** 빌트인 | 권한 분리, 컨텍스트 절약 |

**Three Horizons 전망**

- **H1 (~6개월)**: Claude Code 빌트인 서브 에이전트로 사내 리서치·코드 탐색 PoC(Proof of Concept, 개념 검증) 1건. 비용은 Haiku 서브 + 캐시로 베이스라인 산출.
- **H2 (1~2년)**: LangGraph 또는 동급 프레임워크 + LangSmith 관측을 표준 채택. MAST-Data 14종 실패 패턴 자동 탐지기를 PoC에 부착.
- **H3 (3~5년)**: 이종 모델 라우팅(BudgetMLAgent류)이 일반화. AutoGen 후속(MS Agent Framework) 등 차세대 프레임워크 평가·이식.

**[전망]** 2027년까지 사무·코딩 워크플로의 절반 이상에서 단일/멀티 혼용이 기본값이 될 가능성이 높다. 단, [Gartner](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai)는 27년말까지 에이전트 프로젝트 **40%가 비용·가치·리스크 제어 미흡으로 취소**될 것으로 본다 — PoC에서 silent 실패 관측·통과율·롤백 절차를 측정 가능 형태로 잡지 않으면 같은 운명을 따른다.

### 리스크 — 대응 병기

| 리스크 | 대응 |
|--------|------|
| 토큰 15배 부담 | 이종 모델 라우팅(Opus 오케스트레이터+Haiku 서브), prompt cache, batch 활용 |
| Silent semantic 실패 75% | LangSmith/MAST-Data 패턴 탐지, 통과율·롤백 KPI(Key Performance Indicator) 의무화 |
| Over-exploration & drift | 시간/스텝 상한, 원래 질문 재진술 의무, plan mode 게이트 |
| 프레임워크 lock-in (AutoGen 유지보수 모드 등) | MCP·AGENTS.md 등 개방 표준 기반, 추상화 계층 1~2개 둠 |

### 행동 요청 (CTA)
- **다음 단계**:
  1. Claude Code 빌트인 서브 에이전트(Explore/Plan/General)로 사내 코드 리서치·리팩터 PoC. Haiku 비용 베이스라인 산출. **책임자**: AI 도입 담당. **일정**: 3주.
  2. multi-hop 추론 태스크는 단일(Opus 4.7) + thinking budget로 비교. **일정**: 2주.
  3. silent 실패 관측 도구(LangSmith 또는 자체 로그) PoC. **일정**: 4주.
- **후속 보고 시점**: 2026-06-23 (PoC 1차 결과)

## 출처

1. [Anthropic engineering — Multi-Agent Research System](https://blog.bytebytego.com/p/how-anthropic-built-a-multi-agent) — 2025-06
2. [Stanford arXiv 2604.02460 — Single-Agent vs Multi-Agent under Equal Tokens](https://arxiv.org/html/2604.02460v1) — 2026-04
3. [BudgetMLAgent arXiv 2411.07464](https://arxiv.org/pdf/2411.07464) — 2024-11
4. [Claude Code Sub-agents Docs](https://code.claude.com/docs/en/sub-agents) — 2026
5. [LangGraph vs AutoGen vs CrewAI 비교(2026)](https://www.meta-intelligence.tech/en/insight-ai-agent-frameworks) — 2026
6. [Anthropic API Pricing 2026 — CloudZero](https://www.cloudzero.com/blog/claude-api-pricing/) — 2026
7. [Gartner 2026 Hype Cycle for Agentic AI](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) — 2026
8. [Single-Agent vs Multi-Agent — Medium analysis](https://medium.com/@mjgmario/single-agent-vs-multi-agent-systems-when-coordination-helps-hurts-and-pays-off-57735ee7916d) — 2026-04

---
*본 리포트는 AI 리서치팀이 발행했다.*
*생성 날짜: 2026-05-26*

<!-- nav-start -->
---

← [이전 2026-05-24](<20260524-AI-심층분석-google-io-2026-ai-features>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-05-27](<20260527-AI-심층분석-openrouter>) →
<!-- nav-end -->
