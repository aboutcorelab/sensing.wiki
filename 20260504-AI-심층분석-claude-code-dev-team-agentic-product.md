# Claude Code 개발팀 운영 방식 및 Agentic 시대의 제품 개발 — Anthropic은 어떻게 6개월 사이클을 1일로 압축했는가

*📅 2026-05-04 · 🔖 Anthropic, ClaudeCode, AgenticProductDevelopment, BorisCherny, CatWu, ProductManagement*

---

## Executive Summary

**목적 선언.** 본 리포트는 Anthropic이 Claude Code를 빌드·운영하는 팀 구조와 실천 방식을 1차 자료(Anthropic 공식 블로그 5건, Lenny's Newsletter·Pragmatic Engineer 인터뷰)에서 직접 인용 가능한 데이터로 정리해, 일반 PM·엔지니어링 조직이 즉시 적용 가능한 운영 원칙을 제시한다. CEO와 임원진이 "왜 우리 제품팀은 Anthropic처럼 못 움직이는가"라는 질문에 사실 기반으로 답할 수 있도록 만든 문서다.

**SCR 요약(Situation–Complication–Resolution).**

- **Situation.** 2026년 4월 기준 Claude Code는 공개 GitHub 커밋의 약 4%를 차지하고, 일일 활성 사용자가 전월 대비 두 배로 증가한 상태다. 연간 런레이트 매출은 $500M 수준에 도달했고, 일반 출시(2025년 5월) 이후 3개월 만에 사용량이 10배 이상 늘었다. ([The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))
- **Complication.** 같은 기간 Anthropic 내부에서는 엔지니어 1인당 머지된 PR이 67% 증가했고, 팀 규모가 두 배로 늘었음에도 처리량이 역방향으로 증가했다. 전통적인 "팀이 커지면 온보딩 비용으로 처리량이 떨어진다"는 산업 통념과 반대 결과다. ([Anthropic 공식](https://claude.com/blog/contribution-metrics))
- **Resolution.** 이 차이는 도구만의 차이가 아니라 ① 단일 직함("Member of Technical Staff"), ② "PRD 대신 프로토타입"이라는 스펙리스 워크플로우, ③ 5분 단위 'antfooding' 피드백 루프, ④ 5~20개 병렬 Claude 인스턴스 운영, ⑤ "Underfunding"이라는 강제 함수의 결합에서 발생한다. 본 리포트는 각 요소를 정량 데이터·직접 인용·반대 의견과 함께 분해한다.

![[아키텍처] A rare look into how the new, popular dev tool is built, and what it might mean for the future of software building with AI. Exclusive.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260504/20260504_marketing_architecture_01.webp)
*[아키텍처] A rare look into how the new, popular dev tool is built, and what it might mean for the future of software building with AI. Exclusive.*
*출처: [How Claude Code is built](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)*


![[인물] A rare look into how the new, popular dev tool is built, and what it might mean for the future of software building with AI. Exclusive.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260504/20260504_marketing_person_01.webp)
*[인물] A rare look into how the new, popular dev tool is built, and what it might mean for the future of software building with AI. Exclusive.*
*출처: [How Claude Code is built](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)*


**핵심 결론.** Anthropic의 방식은 "AI exponential 위에서는 능력 자체가 프로젝트 도중 변한다"는 전제(Cat Wu)를 받아들이고, **속도를 위해 통제를 놓아주는(letting go to move quickly)** 방향으로 PM·엔지니어링·디자인 직무를 재설계한 결과다. 다만 이는 ① 종교적 도그푸딩 문화, ② 시니어 도메인 역량, ③ 비규제·저위험 도메인이라는 3가지 전제 위에서 작동하며, 모든 도메인에 무조건 이식 가능한 모델은 아니다.

---

## 주요 관심 이슈 (TL;DR)

1. **팀 사이즈와 직함.** Claude Code 팀은 2024년 9월 Boris Cherny 1인 → 2024년 11월 2명(Sid Bidasaria 합류) → 2025년 7월 약 10명 → 2026년 풀팀(엔지니어·PM·디자인·데이터 사이언스)으로 성장했다. 모든 구성원의 공식 직함은 단일 "Member of Technical Staff"다. ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))
2. **속도 메트릭.** 팀 엔지니어는 평균 1일 5 PR을 ship한다. 업계 표준 1~2 PR 대비 2.5~5배다. Boris 본인은 1일 10~30 PR, 30일에 259 PR을 ship한 기록이 있다. ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built), [Futurum](https://futurumgroup.com/insights/100-ai-generated-code-can-you-code-like-boris/))
3. **병렬 에이전트.** Boris는 맥북 터미널에서 5개 + Anthropic 웹에서 5~10개로 총 10~20개의 Claude 인스턴스를 동시 운용하며, 10~20%의 결과는 폐기한다. ([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/))
4. **PRD의 죽음.** "PRDs are dead on the Claude Code team: prototypes replaced them." todo list 기능 하나에 2일 동안 약 20개 프로토타입을 빌드했다. ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))
5. **출시 주기 단축.** Cat Wu에 따르면 Anthropic의 제품 개발 사이클은 "6개월 → 1개월 → 1주 → 1일"로 압축됐다. ([Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-anthropics-product-team-moves))
6. **내부 도그푸딩 정량.** 첫날 엔지니어링 20% → 5일째 50% → 현재 80%+가 일상적으로 Claude Code를 사용한다. ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))
7. **품질 메트릭.** Code Review 도입으로 substantive 리뷰 비율이 16% → 54%로 상승. 1,000라인 이상 PR의 84%에서 findings 발견(평균 7.5개), 오탐률 1% 미만. ([Anthropic 공식](https://claude.com/blog/code-review))
8. **반대 측 데이터.** 외부 분석(Faros AI 등)에서는 동일 팀의 DORA 메트릭이 변하지 않았고 코드 리뷰 시간은 91% 증가했다는 보고도 있다. AI 생산성 향상의 그림자다. ([검증 데이터 출처](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))

![[아키텍처] SUSECON 2026 - Big Bet On MCP and Partners for Infrastructure AI Operations](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260504/20260504_marketing_architecture_02.webp)
*[아키텍처] SUSECON 2026 - Big Bet On MCP and Partners for Infrastructure AI Operations*
*출처: [100% AI-Generated Code: Can You Code Like Boris?](https://futurumgroup.com/insights/100-ai-generated-code-can-you-code-like-boris/)*


---

## 1. 배경 — "Coding is largely solved"라는 가정

### 1.1 Boris Cherny의 명제

Lenny Rachitsky 팟캐스트에서 Boris는 다음과 같이 말했다.

> "Coding is largely solved...Claude can do it. And so now we're thinking about what's next, what's beyond this." ([Roger Wong 정리](https://rogerwong.me/2026/02/what-happens-after-coding-is-solved-boris-cherny))

![[인물] Preview image for Head of Claude Code: What happens after coding is solved | Boris Cherny - Roger Wong](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260504/20260504_marketing_person_02.webp)
*[인물] Preview image for Head of Claude Code: What happens after coding is solved | Boris Cherny - Roger Wong*
*출처: [Head of Claude Code: What happens after coding is solved | Boris Cherny - Roger Wong](https://rogerwong.me/2026/02/what-happens-after-coding-is-solved-boris-cherny)*


이 문장은 Anthropic의 운영 방식 전체를 관통하는 **가정**이다. 코딩이 자동화 가능하다고 보는 순간, 다음 질문이 바뀐다.

- "사람이 코딩을 더 잘하게 만들려면?" → "사람이 에이전트를 더 잘 오케스트레이션하게 만들려면?"
- "스펙을 더 정확히 쓰려면?" → "프로토타입을 더 빨리 ship하려면?"
- "팀을 더 키우려면?" → "팀을 작게 유지하면서 1인 처리량을 키우려면?"

### 1.2 시장 컨텍스트

Claude Code는 2025년 5월 일반 출시 이후 다음 정량 지표를 달성했다.

| 지표 | 값 | 출처 |
|------|----|------|
| 공개 GitHub 커밋 점유율 | 약 4% | [Roger Wong](https://rogerwong.me/2026/02/what-happens-after-coding-is-solved-boris-cherny) |
| DAU | 전월 대비 2배 | 동일 |
| ARR | 약 $500M | [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built) |
| GA 후 사용량 증가 | 3개월 만에 10배+ | 동일 |
| 엔지니어 1인 1일 PR | 약 5건 | 동일 |
| 산업 평균 1인 1일 PR | 1~2건 | 동일 |

다시 말해 Anthropic은 **시장에 노출된 이후 빠르게 성장하는 제품을, 산업 평균보다 2.5~5배 빠른 속도로 빌드**하고 있다는 외부 검증 가능한 데이터를 갖고 있다. 이 사실은 본 리포트가 다루는 모든 운영 원칙의 신뢰도 베이스라인이 된다.

### 1.3 모델 능력의 지수 변화 — Cat Wu의 Excalidraw 실험

Cat Wu(Head of Product, Claude Code)는 [Anthropic 공식 블로그](https://claude.com/blog/product-management-on-the-ai-exponential)에서 동일한 작업("Excalidraw에 테이블 도구 추가")을 모델별로 반복 테스트했다.

- 2024년 10월 Sonnet 3.5: 일관되게 실패
- 2025년 6월 Opus 4: 가끔 성공
- 16개월 후 Opus 4.6: 안정적인 one-shot 성공

METR 데이터에 따르면 Opus 4.6은 12시간짜리 소프트웨어 작업을 약 절반 시간에 완료한다. 모델 능력은 16개월 만에 21분 작업 → 12시간 작업, 약 41배 향상됐다. Wu의 결론은 단호하다.

> "The constraints you designed around might disappear mid-project." ([Anthropic 공식](https://claude.com/blog/product-management-on-the-ai-exponential))

이 단 한 문장이 **PM 직무의 본질을 뒤바꾼다**. 전통 PM은 "프로젝트 동안 능력은 일정하다"는 가정 위에서 PRD를 쓰고 마일스톤을 정하지만, AI exponential 위에서는 그 가정 자체가 무너진다.

---

## 2. 심층 분석 — 팀 구조, 운영, 메트릭

### 2.1 팀 구조와 "Member of Technical Staff" 직함 철학

#### 성장 타임라인

| 시점 | 팀 규모 | 핵심 인물 | 주요 사건 |
|------|--------|----------|----------|
| 2024년 9월 | 1명 | Boris Cherny | 단독 프로토타입 |
| 2024년 11월 | 2명 | + Sid Bidasaria | 엔지니어 #2 합류, Subagents 창안 |
| 2025년 7월 | 약 10명 | + Cat Wu (창립 PM) | 풀스택 팀 구성 시작 |
| 2026년 현재 | 풀팀 | 엔지니어/PM/디자인/데이터 사이언스 | 연간 ARR $500M |

출처: [Pragmatic Engineer "How Claude Code is built"](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built).

#### 단일 직함의 의미

Anthropic 전사는 "Member of Technical Staff"를 공통 베이스 직함으로 사용한다(Boris 본인은 "Head Member of Technical Staff, Claude Code"). 매니저도 IC로 먼저 시작해 코드를 ship한 뒤 사람을 지원한다는 원칙이다([The Org / ZoomInfo 공개 정보](https://theorg.com/org/anthropic/org-chart/boris-cherny)). Boris는 그 의미를 다음과 같이 설명했다.

> "It kind of inverts this relationship between people, even if you don't know each other well yet." ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny))

직함이 동일하다는 것은 단순한 형식이 아니다. **"역할별 타이틀이 없으니 기본 가정은 누구나 product, design, infrastructure, research를 할 수 있다는 것"**이라는 행동 지침으로 작동한다. Boris의 또 다른 인용은 이 점을 명확히 한다.

> "Everyone codes. Our product manager codes, our engineering manager codes, our designer codes." ([Roger Wong](https://rogerwong.me/2026/02/what-happens-after-coding-is-solved-boris-cherny))

Cat Wu는 같은 원칙을 다음과 같이 표현한다.

> "Designers ship code, engineers make product decisions, product managers build prototypes and evals." ([Anthropic 공식](https://claude.com/blog/product-management-on-the-ai-exponential))

#### 일반 조직에 주는 함의

전통적인 PM/엔지/디자인 분리 구조에서는 핸드오프(handoff)가 병목이다. PM이 PRD를 쓰고 엔지가 구현하고 디자이너가 mockup을 그리는 동안 시간은 흐른다. Anthropic은 핸드오프를 0에 가깝게 만들어 핸드오프 비용을 제거했다. 이는 **AI 도구가 "한 사람이 여러 직무를 직접 ship할 수 있게" 만든 결과**다.

### 2.2 "PRDs Are Dead" — 프로토타입이 스펙이다

#### Boris의 공식 선언

> "PRDs are dead on the Claude Code team: prototypes replaced them." ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))

#### 구체 사례 1 — Todo List 기능 (2일에 20개 프로토타입)

Boris는 todo list 기능 하나를 위해 2일 동안 약 20개 프로토타입을 빌드했다. 검토된 후보는 다음과 같다.

1. 입력창 위 고정 todo
2. 인라인 진행 표시
3. 백그라운드 태스크처럼 보이는 인터랙티브 pill
4. 수직 구분선이 있는 사이드 드로어
5. 애니메이션 드로어 전환
6. "...and X more" 잘림 표시
7. 다양한 스피너 위치
8. 최종: CTRL+T로 토글되는 버전

각 프로토타입은 자연어 prompt 변경으로 수십 분 안에 비교 테스트됐다. 전통 디자인-엔지 핸드오프 구조라면 1주에 2~3개 mockup이 한계다.

#### 구체 사례 2 — Cowork (10일에 빌드, 출시 직후 Claude Code보다 빠른 성장)

Cowork은 Claude Code 위에서 약 10일 만에 빌드됐다. 내부 검증은 실제 태스크(벌금 납부, 스프레드시트 업데이트, 메시지 송신)로 수행됐고, 외부 출시 직후 성장 속도가 Claude Code 자체를 능가했다. ([The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny))

Boris의 인용은 명확하다.

> "There's just no way we could have shipped this if we started with static mocks and Figma or if we started with a PRD." ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny))

#### 일반 조직에 주는 함의

PRD는 "리스크 최소화" 도구다. 빌드 비용이 높을 때 합리적이다. 그러나 프로토타입을 1시간에 만들 수 있다면 리스크 최소화보다 **학습 속도 최대화**가 더 효율적이다. Aakash Gupta의 관찰처럼 "When you can build prototypes in hours instead of weeks, planning becomes the bottleneck." ([Aakash Gupta](https://aakashgupta.medium.com/the-way-anthropic-builds-products-is-wild-8909a1149fbd))

### 2.3 'Antfooding' — 5분 피드백 루프

#### 작동 방식

Anthropic은 직원을 "ants"로 부르며, 신규 기능을 슬랙 채널에 즉시 노출한다. 피드백은 약 **5분 단위**로 도달하고, 같은 날 안에 테스트·롤백·재배포가 가능하다. ([Medium / Design Bootcamp](https://medium.com/design-bootcamp/boris-cherny-and-cat-wu-anthropics-batman-and-robin-2209d74927e6))

핵심 운영 원칙 4가지:

- 엔지니어가 기능을 end-to-end로 소유한다 (PM 승인 없이도 ship)
- 5분 단위 피드백 루프
- 시간(주가 아닌) 단위 반복
- 채택률이 진행을 결정 — 안 쓰이는 기능은 폐기, 자연 채택 기능만 정제

Cat Wu의 표현으로 정리하면 "Ship demos, not docs"이다. ([Medium](https://medium.com/design-bootcamp/boris-cherny-and-cat-wu-anthropics-batman-and-robin-2209d74927e6))

#### Aakash Gupta의 외부 관찰

> "Most product processes optimize for reducing risk before building... Anthropic flips this. They optimize for speed to learning." ([Aakash Gupta](https://aakashgupta.medium.com/the-way-anthropic-builds-products-is-wild-8909a1149fbd))

> "The prototype becomes the spec. The internal usage becomes the research." (동일 출처)

#### 일반 조직에 주는 함의

5분 피드백 루프가 가능한 이유는 ① 구성원이 절대 다수가 자기 회사 제품을 사용하고, ② 슬랙·내부 도구로 피드백 채널이 통합되어 있고, ③ 엔지가 자율적으로 ship할 권한이 있기 때문이다. 이 3가지 중 하나라도 결여되면 antfooding은 작동하지 않는다.

### 2.4 병렬 에이전트 운영 — Boris의 1일

#### 정량

| 항목 | 값 |
|------|----|
| 동시 운용 Claude 인스턴스 | 10~20개 (로컬 5 + 웹 5~10) |
| 결과 폐기율 | 10~20% |
| 1일 PR 출하량 | 10~30건 |
| 30일 PR 출하량 | 259건 |
| 본인 코드 작성 비중 | 0% (2개월 이상 수동 편집 없음) |
| 사용 모델 | Opus 4.5 + thinking |

출처: [InfoQ "Inside the Development Workflow of Claude Code's Creator"](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/), [Futurum](https://futurumgroup.com/insights/100-ai-generated-code-can-you-code-like-boris/), [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny).

#### Boris의 자기 관찰

> "It's not so much about deep work, it's about how good I am at context switching and jumping across multiple different contexts very quickly." ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny))

이 인용은 **Agentic 시대의 시니어 엔지니어 핵심 스킬이 "딥 워크"에서 "고속 컨텍스트 스위칭"으로 이동한다**는 가설의 1차 근거다.

#### 워크플로우 3단계

1. **Plan 모드.** "내 목표가 PR을 쓰는 것이라면 plan 모드로 Claude와 계획이 만족스러울 때까지 왕복한다."
2. **auto-accept edits.** "그 시점에 auto-accept 모드로 전환하면 보통 1-shot으로 끝난다."
3. **슬래시 커맨드 검증.** commits/PRs/simplification/verification — `/commit-push-pr`을 하루 수십 번 실행. ([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/))

> "Once there is a good plan, it will one-shot the implementation almost every time." ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny))

#### 검증 자동화 — Claude Chrome 확장

Boris는 모든 변경을 production에 land하기 전 Claude Chrome 확장으로 자동 UI 테스트한다.

> "Claude tests every single change I land to claude.ai/code using the Claude Chrome extension. It opens a browser, tests the UI, and iterates until the code works." ([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/))

#### 일반 조직에 주는 함의

병렬 에이전트 5개 이상은 ① 충분한 토큰 예산, ② 깊은 도메인 컨텍스트(어떤 결과를 폐기할지 빠르게 판단), ③ 자동화된 검증 인프라(Chrome 확장 같은 dogfooding 도구)를 전제한다. 셋 중 하나가 빠지면 1인 멀티-에이전트는 오히려 노이즈를 증폭한다.

### 2.5 측정 가능한 효과 — 정량 데이터 4종

#### 2.5.1 PR 처리량 (Anthropic 내부)

> "Anthropic has seen a 67% increase in PRs merged per engineer per day as Claude Code adoption has increased internally." ([Anthropic 공식](https://claude.com/blog/contribution-metrics))

추가 정량:

- 팀 전반 코드의 70~90%가 Claude Code 보조 작성 (보수적 측정 기준)
- 1일 60~100건 내부 릴리스 (엔지니어당 약 5건)
- Claude Code 자체의 약 90%가 Claude Code로 작성

출처: [Pragmatic Engineer "How Claude Code is built"](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built).

#### 2.5.2 직원 활용 데이터 (Anthropic 리서치)

[Anthropic 공식 리서치](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)는 2025년 8월 132명 엔지니어·리서처 설문, 53건 심층 인터뷰, 2~8월 200,000건 트랜스크립트 분석을 결합한 1차 자료다.

![[아키텍처] Two hands positioned on mechanical keyboard with fingers typing](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260504/20260504_marketing_architecture_03.webp)
*[아키텍처] Two hands positioned on mechanical keyboard with fingers typing*
*출처: [How AI Is Transforming Work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)*


| 지표 | 1년 전 | 현재 | 변화 |
|------|--------|------|------|
| Claude 활용 업무 비중 | 28% | 60% | +114% |
| 자가 보고 생산성 향상 | +20% | +50% | 2.5배 |
| Claude Code 툴 콜 (태스크당) | 9.8 | 21.2 | +116% |
| 인간 turn (트랜스크립트당) | 6.2 | 4.1 | -33% |
| 태스크 복잡도 (5점 척도) | 3.2 | 3.8 | +0.6 |

태스크 분포 6개월 변화:

- Feature 구현: 14% → 37%
- 코드 디자인/플래닝: 1% → 10%
- "Papercut" 수정: 8.6%

또한 Claude 보조 작업의 27%는 "Claude 없었으면 안 했을 작업"이라는 응답을 얻었다. 즉 AI가 단순 대체재가 아니라 **할 수 없던 일을 가능하게 만드는 보완재**라는 증거다.

#### 2.5.3 Code Review 품질 (Anthropic 내부 운영 결과)

[Anthropic Code Review 블로그](https://claude.com/blog/code-review)에서 발표된 내부 운영 데이터.

> "Before, 16% of PRs got substantive review comments. Now 54% do."

| 지표 | 값 |
|------|----|
| Substantive 리뷰 비율 (도입 전 → 후) | 16% → 54% |
| 1,000라인+ PR findings 비율 | 84% (평균 7.5개 이슈) |
| 50라인 미만 PR findings 비율 | 31% (평균 0.5개 이슈) |
| 오탐률 | 1% 미만 |
| 평균 리뷰 시간 | 약 20분 |
| PR당 비용 | $15~25 |

실제 사례: 1줄 변경이 production 인증을 망가뜨릴 뻔한 사건을 사전 차단 — 인간 리뷰어가 놓쳤을 가능성이 높았던 critical failure를 방지했다.

#### 2.5.4 출시 주기 (Cat Wu의 정성 데이터)

> "Anthropic의 제품 개발 타임라인은 6개월 → 1개월 → 1주 → 1일로 압축됐다. 가속의 일부는 최신 모델(예: Mythos) 접근에서 오고, 일부는 워크플로우 변화에서 온다." (Lenny Rachitsky 정리, [X 포스트](https://x.com/lennysan/status/2047669259380383955))

### 2.6 Boris의 3대 팀 원칙

[Fortune 인용 / AOL 정리](https://www.aol.com/articles/claude-code-creator-says-3-100502587.html)에 따르면 Boris는 모든 새 팀원에게 다음 3가지를 공유한다.

1. **"What's better than doing something? Having Claude do it."** 수동 작업보다 Claude에 위임하라.
2. **"Underfunding things a little bit."** 팀을 의도적으로 작게 유지해 직원이 AI 도구에 의존하도록 강제하라. 이를 통해 프로세스 자체를 "Claude-ify"하게 된다.
3. **속도를 격려하라.** "오늘 할 수 있다면 오늘 해라(If you can do something today, you should just do it today)."

부가 권고:

- "CTO는 처음에 엔지니어에게 가능한 한 많은 토큰을 줘라(start by just giving engineers as many tokens as possible)."
- "비용 최적화는 늦춰라 — 토큰 사용이 커도 혁신적 솔루션을 먼저 빌드하라."
- "crowded coding 시장에서 우리의 유일한 우위는 속도였고, 지금도 그게 핵심 문화다."

#### 'Underfunding'의 작동 원리

작은 팀 + 무제한 토큰 = AI에 의존하지 않으면 일이 안 된다. 이는 강제 함수(forcing function)다. 큰 팀 + 제한된 토큰은 정확히 반대 결과를 낳는다 — 사람을 더 갈고 토큰을 아끼게 만든다. Anthropic은 이 trade-off를 의도적으로 뒤집었다.

### 2.7 Cowork·Cat Wu 듀오 — Batman과 Robin

[Medium / Design Bootcamp 분석](https://medium.com/design-bootcamp/boris-cherny-and-cat-wu-anthropics-batman-and-robin-2209d74927e6)이 Boris-Cat 듀오를 "Anthropic의 Batman과 Robin"으로 정리했다.

- **Boris.** 기술 아키텍처·엔지니어링 실천. 단순성·미니멀리즘 챔피언.
- **Cat.** 모델 능력을 사용자 경험으로 번역. 프로토타입 워크플로우·도그푸딩 오케스트레이션.

Cat Wu의 PM 핵심 권고 4가지([Anthropic 공식](https://claude.com/blog/product-management-on-the-ai-exponential)):

1. **짧은 스프린트 + self-directed 사이드 퀘스트.** 사이드 퀘스트에서 출시된 기능 — Claude Code Desktop, AskUserQuestion 툴, todo lists.
2. **Demos over documentation.**
3. **모델 신규 출시 시 기존 기능 재방문.** 이전에 못 하던 일이 가능해질 수 있다.
4. **"Do the simple thing."** workaround는 곧 obsolete가 된다.

Cat의 가장 솔직한 자기 보고:

> "[가장 어려운 적응은] 빠르게 움직이기 위해 놓아주는 것(letting go in order to move quickly)이었다 — 불완전성에 대한 편안함과 제품 경험에 대한 통제 완화가 필요했다." ([Anthropic 공식](https://claude.com/blog/product-management-on-the-ai-exponential))

### 2.8 미니멀리즘 — "모델을 raw하게 느끼게 하라"

Boris의 디자인 철학은 다음 인용에 압축돼 있다.

> "We want people to feel the model as raw as possible. We have this belief the model can do much more than products today enable it to do." ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))

> "Every time there's a new model release, we delete a bunch of code. For example, with the 4.0 models, we deleted around half the system prompt because we no longer needed it." (동일 출처)

전통 제품 디자인은 시간이 갈수록 UI 스캐폴딩이 누적된다. Anthropic은 정반대로 **모델이 좋아질 때마다 코드와 prompt를 삭제**한다. 이는 ① 모델이 내장한 능력을 가리는 UI 추가 비용을 인지하고, ② 모델 업그레이드 때마다 제품을 재정렬할 의지를 가진 팀에서만 가능한 운영이다.

기술 스택 선택도 같은 원칙을 따른다.

> "We wanted a tech stack which we didn't need to teach: one where Claude Code could build itself. And it's working great; around 90% of Claude Code is written with Claude Code." (Boris, [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))

선택된 스택은 TypeScript, React+Ink, Yoga(레이아웃), Bun(빌드), npm(배포). 모두 모델이 학습 데이터에서 충분히 익힌 "on distribution" 선택이다.

### 2.9 Agentic Era PM — Jess Yan의 4가지 에이전트 사례

[Anthropic 공식 블로그 "Product development in the agentic era"](https://claude.com/blog/product-development-in-the-agentic-era)에서 Claude Managed Agents PM Jess Yan은 자신이 매일 운용하는 에이전트 4종을 공개했다.

1. **사전 출시 API 시제품화.** 같은 날 오후 안에 작동하는 프로토타입 빌드.
2. **어답션 분석 에이전트.** 내부 DB를 쿼리해 패턴 식별, 메모리로 누적 학습.
3. **개발자 정서 모니터링.** 웹 검색 툴로 다중 소스 병렬 조사 후 종합.
4. **데모 빌더.** 컨퍼런스·고객 미팅용 데모를 템플릿에서 자동 생성.

Yan의 핵심 명제는 다음과 같다.

> "On the AI exponential, we build with what we ship." ([Anthropic 공식](https://claude.com/blog/product-development-in-the-agentic-era))

> "My work feels more human than ever." (동일 출처)

이는 "AI가 PM 자체를 자동화한다"는 공포 서사를 뒤집는 1차 자료다. AI는 PM의 craft를 위협하기보다 **운영 오버헤드를 흡수해 craft에 더 많은 시간을 돌려준다**는 자기 보고다.

---

## 3. 전략적 인사이트 — 일반 PM/엔지니어링 팀 적용

### 3.1 즉시 적용 가능한 5가지 운영 변경

#### 3.1.1 PRD 길이를 절반으로, 프로토타입을 두 배로

**Before.** 10페이지 PRD → 2주 빌드 → 사용자 테스트.
**After.** 1페이지 의도 메모 → 같은 날 오후 프로토타입 → 내부 출시 → 5분 피드백 루프.

전제 조건: ① 코딩 에이전트 도입 (Claude Code, Cursor 등), ② PM/디자이너의 코드 ship 권한, ③ 빠른 롤백 인프라.

#### 3.1.2 1인당 토큰 예산 명시

Boris의 권고: "엔지니어에게 가능한 한 많은 토큰을 줘라." 비용 최적화는 행동 패턴이 안정된 후로 미룬다. 토큰 예산이 부족하면 'Underfunding' 효과가 작동하지 못한다.

권장 KPI: 1인당 월 토큰 사용량을 비용으로만 보지 말고 **혁신 capacity**로 측정한다.

#### 3.1.3 Plan 모드 강제

Boris의 워크플로우 1단계는 plan 모드다. 이는 "잘 정의된 계획이 있으면 1-shot으로 끝난다"는 경험적 관찰에 기반한다. 팀 SOP에 다음을 추가한다.

- 모든 PR은 plan 모드 산출물(요구·접근·검증 단계)을 먼저 commit한다.
- Plan에 대한 리뷰가 끝나면 auto-accept로 구현한다.
- 슬래시 커맨드(`/commit-push-pr` 등)로 검증을 자동화한다.

#### 3.1.4 'Antfooding' 채널 구축

내부 슬랙/Discord 채널 1개를 신규 기능 전용으로 운영한다. 규칙:

- 엔지가 ship 즉시 채널에 알림
- 5분 안에 동료 1~3명이 사용해보고 피드백
- 같은 날 안에 롤백 또는 정제 결정

이는 **자기 회사 제품을 절대 다수가 사용**하는 환경에서만 작동한다. SaaS·B2B 도구라면 가능하다. 소비자 게임·콘텐츠 플랫폼이면 변형이 필요하다.

#### 3.1.5 Code Review 자동화

Anthropic은 자체 Code Review 도구를 내부 모든 PR에 적용해 substantive 리뷰를 16% → 54%로 끌어올렸다. 일반 조직은 Claude Code Review, GitHub Copilot Code Review, CodeRabbit 등 제3자 도구로 같은 효과를 기대할 수 있다.

KPI 제안: ① 1,000라인+ PR에 대한 findings 비율, ② 오탐률, ③ 평균 리뷰 시간, ④ PR당 비용. Anthropic의 벤치마크(84%/<1%/20분/$15~25)를 비교 기준으로 사용한다.

### 3.2 직무 재설계 — "Builder" 시대

Boris는 'software engineer' 직함이 'builder'로 진화할 가능성을 시사한다. 본 리포트는 이를 다음과 같이 정리한다.

| 전통 직무 | Agentic 시대 직무 | 핵심 스킬 변화 |
|----------|-------------------|---------------|
| Software Engineer | Builder + Agent Orchestrator | 딥 워크 → 고속 컨텍스트 스위칭 |
| Product Manager | Product Builder + Eval Designer | 스펙 작성 → 프로토타입·평가 설계 |
| Designer | Design-Code Generalist | mockup → 직접 ship |
| Engineering Manager | Coding EM | 회의·1:1 → 코드 ship + 코칭 |

Anthropic 리서치([공식](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic))의 자가 보고는 이 변환을 뒷받침한다.

> "70%+ of my work has shifted to being a code reviewer/reviser rather than a net-new code writer."

### 3.3 적용 한계 — 어디서 깨지는가

Aakash Gupta가 명시적으로 지적한 적용 한계:

1. **복잡한 통합.** 외부 시스템 의존성이 많은 도메인 (예: 금융 결제, 의료 EMR 통합)
2. **규제 산업.** SOC2/HIPAA/GDPR 등 변경관리 감사 트레일이 필요한 영역
3. **고위험 제품.** 내부 프로토타입 실패가 즉시 사용자 위험으로 이어지는 영역
4. **약한 도그푸딩 문화.** "공격적인 내부 테스트를 지원하지 않는 회사 문화"

Boris도 vibe coding을 "throwaway code, rapid prototyping"에 한정하며, production은 'Swiss Cheese Model' 다층 방어를 적용한다고 명확히 했다. ([Medium](https://medium.com/design-bootcamp/boris-cherny-and-cat-wu-anthropics-batman-and-robin-2209d74927e6))

---

## 4. 리스크 — 정량적 반대 의견

### 4.1 DORA 메트릭 변화 없음 / 코드 리뷰 시간 91% 증가

[Pragmatic Engineer 분석](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)이 인용한 외부 검증 데이터에 따르면:

> "Faros AI's analysis confirmed 21% more tasks completed and 98% more PRs merged, [그러나] DORA metrics on the same teams remained unchanged, and code review times increased 91%."

해석: PR 수와 태스크 수는 늘었지만, 통합 품질·배포 빈도·실패율 등 산업 표준 DORA 4가지 지표는 유의미하게 변하지 않았고, 코드 리뷰 시간은 거의 두 배가 됐다. **양적 처리량 ≠ 질적 가치 전달**이라는 경고다.

### 4.2 위임 한계 — 50%+ 엔지니어가 0~20%만 위임 가능

[Anthropic 공식 리서치](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)는 같은 보고서에서 이 한계를 인정한다.

- 50%+ 엔지니어가 "fully delegate" 가능 비율을 0~20%로 보고했다.
- 즉 핵심 의사결정과 미묘한 디자인은 여전히 인간의 판단을 요구한다.

### 4.3 학습 손실과 멘토링 약화 — "Supervision Paradox"

Anthropic 직원의 자가 인용:

> "The oversight and supervision problem is more concerning than skill atrophy—having my skills atrophy is problematic for safely using AI."

> "I like working with people and it's sad that I 'need' them less now. More junior people don't come to me with questions as often."

> "When producing output is so easy and fast, it gets harder and harder to actually take the time to learn something."

요약: AI가 일을 빠르게 끝내주면 collateral learning(부수적 학습)이 사라지고, 결국 감독에 필요한 스킬도 위축된다. 이는 **장기 조직 역량 감소** 리스크다.

### 4.4 "100% AI 코딩"은 시니어 한정 패턴

[Futurum 분석](https://futurumgroup.com/insights/100-ai-generated-code-can-you-code-like-boris/)이 명시적으로 지적한다. Boris의 100% AI 코딩 패턴은 ① 깊은 도메인 지식, ② 빠른 컨텍스트 스위칭 능력, ③ 결과를 폐기할 결단력을 가진 시니어에게 효과적이다. 주니어가 그대로 모방하면 검증되지 않은 코드가 production에 도달할 위험이 크다.

### 4.5 표본 편향 — 사내 우호적 데이터

Anthropic 자체 리서치는 ① 표본이 132명 직원으로 한정, ② 응답이 비익명, ③ Anthropic이 모델·도구를 모두 만들기 때문에 일반화 어려움 등 한계를 명시한다. 외부 회사가 동일 효과를 얻으려면 **자체 데이터로 검증**이 필수다.

### 4.6 종합 — 균형 잡힌 결론

Anthropic 모델의 강점은 명확하다(67% PR 증가, 16%→54% 리뷰 품질 등). 그러나 동일 데이터에서 **통합 품질 무변화·리뷰 시간 91% 증가·위임 한계 50%+·학습 손실** 같은 그림자도 명확하다. 도입 결정 시 두 측면을 함께 보는 것이 합리적이다.

---

## 5. 결론 + Call to Action

### 5.1 핵심 결론

1. Anthropic의 Claude Code 운영은 **단일 직함, PRD 부재, 5분 피드백 루프, 5~20개 병렬 에이전트, Underfunding이라는 강제 함수**의 결합이다.
2. 정량 효과는 객관적이고 외부 검증 가능하다 — 1인 1일 5 PR(업계 2.5~5배), 팀 두 배 증가에도 PR 처리량 67% 증가, Substantive 리뷰 16%→54%, 출시 주기 6개월→1일.
3. 이 방식은 ① 종교적 도그푸딩, ② 시니어 도메인 역량, ③ 비규제·저위험 도메인에서만 그대로 작동하며, 일반화에는 한계가 있다.
4. PM 직무는 "능력은 일정하다"는 가정 위에서 동작했지만, AI exponential 위에서는 그 가정이 무너진다. 새 PM의 핵심 스킬은 "letting go to move quickly" 즉 통제를 놓아주는 능력이다.

### 5.2 어바웃코어랩 임원진을 위한 4주 액션 플랜

- **Week 1.** 모든 신규 기능에 대해 PRD 길이를 50% 줄이고, 첫 프로토타입을 PR보다 먼저 ship한다. 슬랙 #antfooding 채널 개설.
- **Week 2.** 1인당 월 토큰 예산을 명시하고, Claude Code(또는 동급 도구) Plan 모드 SOP를 도입한다. 슬래시 커맨드 `/commit-push-pr` 같은 자동화 1개를 표준화한다.
- **Week 3.** Code Review 도구(Anthropic Code Review·CodeRabbit 등)를 도입하고, KPI(findings 비율·오탐률·리뷰 시간·PR당 비용)를 Anthropic 벤치마크와 비교한다.
- **Week 4.** 실험 결과를 정량 리포트로 정리한다. ① 1인 1일 PR 변화, ② substantive 리뷰 비율 변화, ③ DORA 4지표 변화, ④ 위임 한계 자가 보고. Anthropic 데이터와 우리 데이터의 차이를 확인한다.

### 5.3 다음 결정 포인트

- 우리 조직의 도그푸딩 문화는 antfooding 5분 루프를 견딜 수 있는가?
- 우리 도메인은 Aakash가 지적한 4가지 한계(복잡 통합·규제·고위험·약한 문화) 중 어디에 가까운가?
- "fully delegate 0~20%"라는 위임 한계를 인정하고도, 1인 처리량 67%+ 효과를 회수할 수 있는 구조 변경은 가능한가?

이 3가지 질문에 정직하게 답한 후 Anthropic 모델을 부분 도입할지, 변형 도입할지, 보류할지 결정한다.

---

## 부록 — Q&A

**Q1. Claude Code 팀이 정확히 몇 명인가?**
**A.** 정확한 현재 인원은 비공개다. Pragmatic Engineer는 2025년 7월 시점 약 10명에서 이후 풀팀(엔지니어/PM/디자인/데이터 사이언스)으로 성장했다고 보도했다. 2024년 9월 1명 → 2024년 11월 2명 → 2025년 7월 약 10명의 성장 곡선이 공개됐다. ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built))

**Q2. "엔지니어 1인당 1일 5 PR"은 모든 엔지니어 평균인가?**
**A.** 보도된 수치는 Claude Code 팀 평균이며, Anthropic 전사 평균은 아니다. Anthropic 전사 데이터로는 "엔지니어 1인당 1일 머지 PR 67% 증가"가 공식 데이터다. ([Anthropic 공식](https://claude.com/blog/contribution-metrics))

**Q3. Boris의 "100% AI 코딩"은 따라할 수 있는가?**
**A.** Boris는 시니어 도메인 전문가 + 5~20개 병렬 인스턴스 운영 + Plan 모드 숙련 + Chrome 확장 자동 검증을 갖춘 패턴이다. 이 4요소가 동시에 갖춰지지 않은 상태에서의 "100% AI 코딩"은 검증 없는 코드의 production 유입 위험을 키운다. ([Futurum](https://futurumgroup.com/insights/100-ai-generated-code-can-you-code-like-boris/))

**Q4. 'Underfunding'이 단순히 "사람을 적게 뽑자"는 변명 아닌가?**
**A.** Boris의 정의는 "팀을 의도적으로 작게 유지해 직원이 AI 도구에 의존하도록 강제"하는 것이며, 동시에 "토큰을 무제한으로 줘라"는 권고가 함께 온다. 즉 헤드카운트 절감과 동의어가 아니라 **헤드카운트는 작게, 토큰은 풍부하게**라는 구체적 자원 배분 모델이다. ([Fortune via AOL](https://www.aol.com/articles/claude-code-creator-says-3-100502587.html))

**Q5. 외부 회사가 같은 효과를 보려면 무엇을 먼저 해야 하는가?**
**A.** 1차로 4주 액션 플랜의 Week 1~2(프로토타입 우선 + 토큰 예산 + Plan 모드 SOP)를 도입한다. 2차로 KPI 비교(Anthropic 벤치마크 vs 우리 데이터)를 통해 도입 효과를 정량화한다. 3차로 Aakash가 지적한 한계 4가지를 평가해 적용 범위를 좁힌다.

**Q6. AI exponential이 멈추거나 느려지면 이 방법론은 유효한가?**
**A.** Cat Wu의 핵심 가정("능력이 프로젝트 도중 변한다")이 무너지면 PRD 부재·자주 삭제되는 코드 같은 패턴은 비효율이 된다. 즉 본 리포트의 운영 모델은 모델 능력이 계속 빠르게 향상한다는 외부 가정 위에서 작동하며, 이 가정 자체가 가장 큰 macro 리스크다.

---

## 참고 자료

### 1차 소스 (Tier 0 — Anthropic 공식)

1. [Product development in the agentic era](https://claude.com/blog/product-development-in-the-agentic-era) — Jess Yan, Anthropic
2. [Product management on the AI exponential](https://claude.com/blog/product-management-on-the-ai-exponential) — Cat Wu, Anthropic
3. [Measure Claude Code's impact with contribution metrics](https://claude.com/blog/contribution-metrics) — Anthropic
4. [Code Review for Claude Code](https://claude.com/blog/code-review) — Anthropic
5. [How AI is transforming work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) — Anthropic Research

### 2차 소스 (인터뷰·분석)

6. [How Claude Code is built](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built) — Gergely Orosz, The Pragmatic Engineer
7. [Building Claude Code with Boris Cherny](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny) — Gergely Orosz, The Pragmatic Engineer
8. [Inside the Development Workflow of Claude Code's Creator](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/) — InfoQ
9. [The Way Anthropic Builds Products is Wild](https://aakashgupta.medium.com/the-way-anthropic-builds-products-is-wild-8909a1149fbd) — Aakash Gupta, Medium
10. [Boris Cherny and Cat Wu: Anthropic's Batman and Robin](https://medium.com/design-bootcamp/boris-cherny-and-cat-wu-anthropics-batman-and-robin-2209d74927e6) — Fernando Comet, Medium / Design Bootcamp
11. [What happens after coding is solved | Boris Cherny (analysis)](https://rogerwong.me/2026/02/what-happens-after-coding-is-solved-boris-cherny) — Roger Wong
12. [Claude Code creator says these are the 3 principles he shares with every member of his team](https://www.aol.com/articles/claude-code-creator-says-3-100502587.html) — AOL/Fortune
13. [100% AI-coding: Can You Code Like Boris?](https://futurumgroup.com/insights/100-ai-generated-code-can-you-code-like-boris/) — Futurum

### 인터뷰 원본

14. [Head of Claude Code: What happens after coding is solved | Boris Cherny](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens) — Lenny Rachitsky 팟캐스트 (2026-02)
15. [How Anthropic's product team moves faster than anyone else | Cat Wu](https://www.lennysnewsletter.com/p/how-anthropics-product-team-moves) — Lenny Rachitsky 팟캐스트 (2026-04-23)
16. [Lenny Rachitsky on X — Cat Wu 인터뷰 핵심 요약](https://x.com/lennysan/status/2047669259380383955)

<!-- nav-start -->
---

← [이전 2026-05-02](<20260502-AI-심층분석-boris-cherny-claude-code-workflow>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-05-09](<20260509-AI-심층분석-hermes-agent>) →
<!-- nav-end -->
