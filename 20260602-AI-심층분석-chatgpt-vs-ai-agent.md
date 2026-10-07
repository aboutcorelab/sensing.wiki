# ChatGPT랑 AI 에이전트, 뭐가 다른데? — '묻는 도구'와 '시키는 도구'로 갈라진다

*📅 2026-06-02*

---

> 작성일: 2026-06-02 | 작성: AI 리서치팀

---

## 1. Executive Summary — 챗봇은 답을 주고, 에이전트는 일을 끝낸다

**챗봇은 묻는 도구이고, 에이전트는 시키는 도구다.** 같은 인공지능 기술을 쓰지만 쓰는 방식이 다르다. 챗봇은 한 번 물으면 한 번 답하고 멈춘다. 에이전트는 목표 하나를 받으면 스스로 단계를 나누고, 웹을 뒤지고, 양식을 채우고, 끝까지 일을 마무리한다. 글로벌 시장조사기관 Gartner는 2026년 말까지 기업용 앱의 40%가 이런 에이전트를 품을 것으로 본다. 2025년 5% 미만에서 8배로 뛰는 수치다.

**상황**: OpenAI가 2025년 7월 'ChatGPT 에이전트'를 내놓으며 챗봇이 스스로 웹을 돌아다니고 작업을 수행하기 시작했다.
**판단**: 우리 조직과 개인은 '무엇을 물어볼까'가 아니라 '무엇을 맡길까'를 고민하는 단계로 넘어간다.
**액션**: 반복되는 다단계 잡무 한 가지를 골라 에이전트로 시범 위임하되, 결제·전송 같은 비가역 행동에는 사람 확인을 끼워라.
**신뢰도**: 높음 — 확인한 핵심 출처 12개, 1차 출처 6개(Anthropic·OpenAI·Gartner·McKinsey 공식 자료 포함).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| 작업 특화 AI 에이전트 탑재 기업 앱 비율 | 40% (2026년 말 전망) | +35%p (2025년 5% 미만 대비) | 2026 전망, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |
| 에이전트 실험·파일럿 중인 조직 | 62% | n/a (신규 집계) | 2026 기준, [McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era) |
| 한 업무 기능에서 에이전트를 대규모 확장한 조직 | 10% 이하 | n/a | 2026 기준, [McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era) |
| 2027년 말까지 취소될 에이전트 프로젝트 | 40% 이상 | n/a | 2027 전망, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) |

(이 표 수치는 본문에서 재인용하지 않는다)

### Top Takeaways

- **챗봇은 한 번 묻고 한 번 답한다**: 정해진 지식에서 텍스트로 응답하고 멈추는 반응형 도구다([Anthropic](https://www.anthropic.com/engineering/building-effective-agents), 2024-12-19).
- **에이전트는 목표를 받고 스스로 끝낸다**: 목표를 단계로 쪼개고 도구를 호출하며 사람을 매번 거치지 않고 실행한다([OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf), 2025).
- **에이전트의 정체는 '루프 도는 챗봇'이다**: 관찰하고 결정하고 행동한 뒤 결과를 다시 보고 또 움직인다([Anthropic](https://www.anthropic.com/engineering/building-effective-agents), 2024-12-19).
- **아직은 사람 감독이 필수다**: 작업당 5~30분 걸리고 오류·환각이 나며 잘못된 지시도 그대로 따른다([OpenAI](https://help.openai.com/en/articles/11752874-chatgpt-agent), 2025).

**왜 진짜 중요한가**
지난 10년간 '인공지능을 쓴다'는 말은 '질문을 잘 던진다'는 뜻이었다. 에이전트의 등장으로 그 뜻이 '일을 잘 맡긴다'로 바뀐다. 도구를 쓰는 사람의 역할이 질문자에서 관리자로 옮겨가는 변화다.

다음 섹션은 챗봇과 에이전트가 정확히 무엇이 다르고, 같은 일을 어떻게 다르게 처리하는지 본다.

---

## 2. 핵심 내용 — 둘의 차이는 '한 번의 응답'과 '여러 단계의 실행'에서 갈린다

이 섹션은 "챗봇과 에이전트가 근본적으로 무엇이 다르고, 똑같은 일을 시키면 어떻게 다르게 처리하는가"에 답한다.

먼저 용어를 풀어둔다. AI는 Artificial Intelligence, 인공지능이다. 챗봇은 사람과 대화하듯 글로 묻고 답하는 프로그램이다. 우리가 ChatGPT에 질문을 던지고 답을 받는 그 방식이 챗봇이다. AI 에이전트(AI agent)는 목표를 받으면 스스로 여러 단계를 실행하는 인공지능을 가리킨다. agent는 영어로 '대리인'이라는 뜻이고, 누군가를 대신해 일을 처리해 주는 존재라는 어감을 그대로 가져온 이름이다.

### 2-1. 근본 차이 — 챗봇은 '말하고', 에이전트는 '행동한다'

**핵심 한 줄**: 챗봇은 답을 돌려주고, 에이전트는 일을 끝내 준다.

챗봇은 반응형 도구다. 사람이 물으면 그때 답한다. AI 개발사 Anthropic은 이렇게 정리한다. 단일 응답에 검색 정도를 더하면 대부분의 일은 충분히 처리된다는 것이다([Anthropic](https://www.anthropic.com/engineering/building-effective-agents)). 즉 챗봇은 '한 번의 질문 → 한 번의 답'이라는 구조 안에서 움직인다. 답을 받은 뒤 그 답으로 무엇을 할지는 전부 사람 몫이다.

에이전트는 다르다. OpenAI는 에이전트를 "사용자를 대신해 독립적으로 작업을 완수하는 시스템"으로 정의한다([OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)). 목표를 받으면 스스로 단계를 나누고, 필요한 도구를 골라 쓰고, 작업이 끝났는지 판단한다. 실패하면 사람에게 제어를 넘긴다. 핵심은 '사람을 매 단계마다 거치지 않는다'는 점이다.

그렇다면 에이전트의 정체는 무엇인가. Anthropic은 한 문장으로 압축한다. 에이전트는 본질적으로 '환경 피드백에 따라 도구를 루프로 사용하는 LLM'이라는 것이다([Anthropic](https://www.anthropic.com/engineering/building-effective-agents)). LLM은 Large Language Model, 거대 언어 모델이다. ChatGPT 같은 챗봇의 두뇌에 해당하는 인공지능을 가리킨다. 풀어 쓰면 이렇다. 에이전트는 결국 챗봇과 같은 두뇌를 쓰되, 그 두뇌를 '한 번 답하고 끝'이 아니라 '관찰하고, 행동하고, 결과를 다시 보고, 또 행동하는' 반복 고리(루프) 안에 넣은 것이다.

비유하자면 챗봇은 길을 물어보면 알려주는 안내원이고, 에이전트는 목적지를 말하면 직접 운전해서 데려다주는 기사다. 둘 다 길을 안다. 다른 건 '알려주고 멈추느냐'와 '끝까지 데려다주느냐'다.

**함의 (So what)**
- **[조직]** 반복되는 다단계 잡무 한 가지를 6월 안에 골라, 담당 실무자가 에이전트 위임 후보로 정리한다.
- **[산업]** OpenAI·Anthropic·Google이 같은 정의에 수렴했다. '챗봇=응답, 에이전트=실행'이 업계 공용어가 됐다.
- **[패러다임]** "인공지능에 질문한다"는 가정이 "인공지능에 일을 맡긴다"는 가정으로 바뀐다.

**지켜볼 것**: 내가 쓰는 도구가 답만 주는지, 아니면 대신 행동까지 하는지 한 줄로 구분되는가.

### 2-2. 에이전트의 3요소 — 계획·기억·도구가 있어야 '대리인'이 된다

**핵심 한 줄**: 계획·기억·도구, 이 셋이 챗봇을 에이전트로 만든다.

에이전트가 일을 끝까지 해내려면 챗봇에 없던 세 가지가 필요하다. 어렵게 들리지만 사람이 일하는 방식과 똑같다([DEV — Anatomy of an AI Agent](https://dev.to/ozfarooq/the-anatomy-of-an-ai-agent-memory-tools-planning-and-execution-explained-3il3)).

첫째는 계획(planning)이다. 큰 목표를 작은 단계로 쪼개는 능력이다. "주말 여행을 짜줘"라는 목표를 받으면 '날짜 확인 → 교통편 검색 → 숙소 비교 → 일정 정리'처럼 순서를 만든다. 사람이 할 일 목록을 적는 것과 같다.

둘째는 기억(memory)이다. 작업 내용과 지금까지 한 행동, 주변 상황을 계속 붙들고 있는 능력이다. 기억이 없으면 두 번째 단계에서 첫 번째 단계의 결과를 잊어버린다. 사람이 메모를 보며 일하는 것과 같다.

셋째는 도구(tools)다. 글로 답하는 것을 넘어 외부 자원을 직접 불러 쓰는 능력이다. 웹 검색, 캘린더, 이메일, 계산기 같은 것을 호출한다. 사람이 전화기와 검색창을 쓰는 것과 같다.

이 셋이 '관찰 → 결정 → 행동 → 다시 관찰'이라는 루프 안에서 돌아간다. 바로 이 루프가 챗봇과 에이전트를 가르는 결정적 선이다([DEV](https://dev.to/ozfarooq/the-anatomy-of-an-ai-agent-memory-tools-planning-and-execution-explained-3il3)). 챗봇은 한 번 돌고 멈추지만, 에이전트는 목표를 이룰 때까지 이 고리를 계속 돈다.

```
챗봇:      질문 ─→ 답변 (끝)

에이전트:  목표 ─→ 계획 ─→ 행동(도구 사용) ─→ 결과 관찰 ─┐
                    ↑                                      │
                    └──────── 기억으로 이어가며 반복 ──────┘
                                  (목표 달성까지)
```

**함의 (So what)**
- **[조직]** 에이전트 도구를 고를 때 '계획·기억·도구를 실제로 갖췄는가'를 체크리스트로 점검한다.
- **[산업]** '계획·기억·도구'는 OpenAI·Anthropic·Google 모든 에이전트 제품이 공유하는 공통 골격이 됐다.
- **[패러다임]** "인공지능은 글만 쓴다"는 가정이 "인공지능은 도구를 쥐고 행동한다"는 가정으로 바뀐다.

**지켜볼 것**: 셋 중 가장 약한 고리인 '기억'이 얼마나 길고 정확하게 유지되는가.

### 2-3. 실제 사례 비교 — 같은 일, 챗봇과 에이전트가 이렇게 다르다

**핵심 한 줄**: 챗봇은 초안을 주고, 에이전트는 결과물을 만든다.

추상적인 차이를 일상 사례 세 가지로 본다. 모두 '챗봇으로 시킬 때'와 '에이전트로 시킬 때'를 나란히 놓았다.

여행 계획을 보자. 챗봇에 "도쿄 3박 4일 일정 짜줘"라고 하면, 챗봇은 추천 일정과 명소 목록을 글로 정리해 준다. 항공권 예약, 숙소 결제는 사람이 직접 한다. 에이전트에 같은 걸 시키면, 웹을 돌며 항공편과 숙소를 검색하고 가격을 비교해 예약 직전까지 진행한다. 단계마다 사람이 누르던 버튼을 대신 누른다([DevRev](https://devrev.ai/blog/ai-agent-vs-chatbot)).

이메일 정리를 보자. 챗봇에 "이 메일 요약하고 답장 초안 써줘"라고 하면, 요약과 답장 초안을 글로 준다. 사람이 복사해서 보낸다. 에이전트는 받은 편지함에 직접 접속해 여러 메일을 분류하고, 답장을 작성하고, 발송 직전 단계까지 처리한다([OpenAI](https://openai.com/index/introducing-chatgpt-agent/)).

자료 조사를 보자. 챗봇에 "이 주제 정리해줘"라고 하면 아는 범위에서 정리해 준다. 에이전트는 여러 웹사이트를 직접 열어 정보를 모으고, 표를 만들고, 출처를 붙인 보고서 파일까지 만들어 낸다([OpenAI](https://openai.com/index/introducing-chatgpt-agent/)). OpenAI는 이를 두고 "무엇을 하라고 알려주던 수동적 비서에서, 그 단계를 직접 해주는 능동적 비서로 옮겨갔다"고 설명한다([OpenAI](https://openai.com/index/introducing-chatgpt-agent/)).

| 같은 일 | 챗봇이 하는 것 | 에이전트가 하는 것 |
|---|---|---|
| 여행 계획 | 추천 일정·명소를 글로 정리 | 항공·숙소 검색·비교, 예약 직전까지 진행 |
| 이메일 정리 | 요약·답장 초안을 글로 제공 | 편지함 접속, 분류, 답장 작성·발송 직전까지 |
| 자료 조사 | 아는 범위에서 정리해 응답 | 여러 사이트 탐색, 출처 붙인 보고서 파일 생성 |

핵심은 결과물의 형태다. 챗봇은 '내가 써먹을 재료'를 주고, 에이전트는 '거의 완성된 결과'를 준다. 대신 에이전트가 한 일은 사람이 마지막에 한 번 더 확인해야 한다.

**함의 (So what)**
- **[조직]** 위 세 사례 중 우리 팀에 가장 자주 생기는 잡무 하나를 골라 에이전트 시범 대상으로 정한다.
- **[산업]** ChatGPT 에이전트가 예약·발송 직전까지 처리하면서, 여행·고객지원 같은 중개 서비스의 역할이 재편된다.
- **[패러다임]** "결과물은 사람이 만든다"는 가정이 "결과물은 에이전트가 만들고 사람은 검수한다"는 가정으로 바뀐다.

**지켜볼 것**: 에이전트가 '예약·발송 직전'에서 멈추는가, 아니면 끝까지 실행하는가.

### 2-4. 좌우 비교 — 챗봇과 에이전트, 한 표로 갈라 보기

| 차원 | 챗봇 (예: 일반 ChatGPT) | AI 에이전트 |
|---|---|---|
| 기본 동작 | 물으면 한 번 답하고 멈춤 | 목표를 받고 여러 단계 스스로 실행 |
| 사람 개입 | 매 질문마다 사람이 시작 | 시작·확인 외엔 사람 없이 진행 |
| 도구 사용 | 거의 없음(글 위주) | 웹·이메일·파일·코드 등 직접 사용 |
| 결과물 | 활용할 재료(텍스트) | 거의 완성된 결과(예약·파일·보고서) |
| 걸리는 시간 | 수 초 | 작업당 5~30분([OpenAI](https://help.openai.com/en/articles/11752874-chatgpt-agent)) |
| 실수 위험 | 낮음(사람이 다 검토) | 높음(스스로 행동 → 확인 필요) |

**왜 진짜 중요한가**
챗봇과 에이전트는 같은 두뇌를 공유한다. 갈라지는 건 두뇌가 아니라 '권한과 자율성'이다. 챗봇에는 말할 권한만 있고, 에이전트에는 행동할 권한이 있다. 그래서 에이전트는 더 많은 일을 해내는 동시에 더 많은 책임과 위험을 사람에게 안긴다.

다음 섹션은 이 차이가 우리 개인·조직·산업에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — '질문하는 사람'에서 '일을 맡기고 검수하는 사람'으로 바뀐다

이 섹션은 "챗봇에서 에이전트로의 이동이 개인·조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원 — 사람의 역할이 '실행'에서 '감독'으로 옮겨간다

조직과 개인 모두 도구를 다루는 방식을 바꿔야 한다. McKinsey는 에이전트 시대에 인간의 역할이 '실행'에서 '감독과 오케스트레이션'으로 이동한다고 본다([McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era)). 직접 손으로 하던 일을 에이전트에 맡기고, 사람은 그 결과를 검수하고 방향을 잡는 쪽으로 무게가 옮겨간다는 뜻이다.

- **[조직]** 반복되는 다단계 잡무(일정 조율·자료 취합 등) 하나를 골라 6월 안에 에이전트로 시범 위임한다. 담당: 해당 업무 실무자.
- **[조직]** 결제·외부 발송 같은 비가역 행동에는 '사람 확인' 단계를 반드시 끼운다. 담당: 도구 도입 검토자.

### 3-2. 산업 차원 — '말하는 챗봇'에서 '행동하는 에이전트'로 시장이 옮겨간다

시장 전체가 챗봇에서 에이전트로 무게중심을 옮기고 있다. McKinsey 표현을 그대로 빌리면 "에이전트는 새로운 프런티어다. 우리는 말하는 챗봇에서 행동하는 에이전트로 이동하고 있다"([McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era)). 다만 속도는 과장하지 않는 게 정확하다. 실험·파일럿 중인 조직은 62%로 많지만, 한 업무 기능에서 대규모로 확장한 곳은 10% 이하다([McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era)).

- **[산업]** OpenAI·Anthropic·Google이 모두 에이전트 제품을 내놓으며 '응답 도구' 시장이 '실행 도구' 시장으로 재편된다.
- **[산업]** Gartner는 기업 앱의 40%가 2026년 말까지 에이전트를 탑재할 것으로 보지만, 동시에 프로젝트의 40% 이상이 2027년 말까지 취소될 것으로 본다. 도입과 실패가 함께 늘어난다([Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)).

### 3-3. 패러다임 차원 — '도구는 답을 준다'는 가정이 '도구는 행동한다'로 바뀐다

가장 깊은 변화는 인공지능을 보는 기본 가정 자체다. 그동안 우리는 인공지능을 '똑똑한 검색창'이나 '글 잘 쓰는 비서'로 여겼다. 에이전트는 그 가정을 흔든다. 인공지능이 직접 버튼을 누르고, 메일을 보내고, 결제 직전까지 가는 존재가 됐기 때문이다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "인공지능은 답을 주고, 행동은 사람이 한다" | "인공지능이 행동하고, 사람은 검수한다" |
| "인공지능을 잘 쓰는 법 = 질문을 잘 던지는 법" | "인공지능을 잘 쓰는 법 = 일을 잘 맡기고 잘 확인하는 법" |

- **[패러다임]** "AI 활용 = 좋은 질문"이라는 가정이 "AI 활용 = 좋은 위임과 검수"라는 가정으로 바뀐다.

### 3-4. 권위 인용 (Founder Quote)

> **Andrej Karpathy** (전 OpenAI·전 Tesla AI 책임자) · 2026 · [No Priors 인터뷰 정리](https://pjfp.com/andrej-karpathy-on-autoresearch-ai-agents-and-why-he-stopped-writing-code-full-breakdown-of-his-2026-no-priors-interview/)
>
> "I am no longer a coder. I am a delegator. My job is to decompose the problem so thoroughly that an agent can execute it without ambiguity."
>
> *나는 더 이상 코더가 아니라 위임자다. 내 일은 에이전트가 모호함 없이 실행할 수 있도록 문제를 충분히 잘게 쪼개는 것이다.*
>
> 컨텍스트: 인공지능 분야 대표 연구자가 자기 역할을 '직접 하는 사람'에서 '잘 맡기는 사람'으로 재정의한 발언이다. 에이전트 시대에 사람의 일이 어떻게 바뀌는지를 압축한다.

**왜 진짜 중요한가**
세 계층을 종합하면 메시지는 하나다. 바뀌는 건 인공지능의 능력만이 아니라 그것을 쓰는 사람의 일하는 방식이다. 챗봇 시대에 잘 쓰는 사람은 질문을 잘 던졌다. 에이전트 시대에 잘 쓰는 사람은 일을 잘 쪼개 맡기고 결과를 잘 검수한다.

다음 섹션은 그래서 지금 무엇을 쓸 수 있고 무엇은 아직 이른지, 어떻게 시작할지를 본다.

---

## 4. 향후 전망 — 지금은 '쉬운 잡무부터 맡기고 반드시 확인하라'

이 섹션은 "일반인이 지금 당장 쓸 수 있는 것과 아직 이른 것은 무엇이고, 어떻게 안전하게 시작할지"에 답한다.

### 4-1. 지금 쓸 수 있는 것 vs 아직 이른 것 (Three Horizons 전망)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | 지금~6개월 | 자료 조사, 일정 초안, 정보 취합 같은 '되돌릴 수 있는' 잡무는 지금도 에이전트에 맡길 만하다. 단 유료 플랜이 필요하고 작업당 5~30분 걸린다(확률: 단정) | 무료 도구에서도 안정 동작하면 검증. 무료권에서 다단계 실행이 막히면 일부 기각 |
| **H2 (중기)** | 6개월~2년 | 결제·예약·발송처럼 '되돌리기 힘든' 행동까지 에이전트가 맡되, 사람 확인을 끼운 형태가 일상화된다(확률: 높음 >60%) | 주요 도구가 '확인 후 실행'을 기본값으로 깔면 적중. 사고가 빈발해 후퇴하면 기각 |
| **H3 (장기)** | 2~5년 | 사람이 거의 손대지 않는 자율 에이전트가 일부 영역에서 등장한다. 다만 광범위한 신뢰 확보는 불확실하다(확률: 시나리오 <60%) | 자율 운영 사고율이 사람 개입 수준 이하로 내려가면 적중 |

지금 일반인 기준으로 정리하면 이렇다. 쓸 수 있는 것은 '틀려도 큰일 안 나는, 되돌릴 수 있는 작업'이다. 자료 조사, 초안 작성, 정보 비교가 여기 든다. 아직 이른 것은 '되돌리기 어려운 행동'이다. 실제 결제, 중요한 메일 자동 발송, 계약 같은 일은 사람이 마지막을 잡아야 한다.

현실적 제약도 균형 있게 봐야 한다. ChatGPT 에이전트는 유료 플랜 전용이고, Plus는 월 40회, Pro는 월 400작업으로 횟수가 제한된다([OpenAI](https://help.openai.com/en/articles/11752874-chatgpt-agent)). 세션을 닫으면 백그라운드에서 계속 돌지 못하고, 유럽경제지역(EEA)과 스위스에서는 아직 막혀 있다([OpenAI](https://help.openai.com/en/articles/11752874-chatgpt-agent)).

### 4-2. 리스크와 대응 — 권한을 줄 때 비용·실수·확인을 기억하라

에이전트에 행동 권한을 주는 순간 세 가지 위험이 따라온다. 균형 있게 짚는다.

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 잘못된 행동(엉뚱한 예약·발송) | 높음 | 비가역 행동 직전 '사람 확인' 단계를 의무화한다 |
| 악성 지시에 속음(프롬프트 인젝션) | 높음 | 신뢰할 수 없는 웹페이지·메일 내용을 그대로 따르지 않게 제한한다([Atlan](https://atlan.com/know/ai-agent-risks-guardrails/)) |
| 비용·시간(작업당 5~30분, 횟수 제한) | 중간 | 단순한 일은 챗봇으로, 다단계 일만 에이전트로 나눠 쓴다 |

특히 보안 위험은 일반인도 알아둘 가치가 있다. 에이전트는 논리적으로 그럴듯한 지시면 의도를 의심하지 않고 따른다. 악성 웹페이지가 에이전트에게 몰래 명령을 심어두면 그대로 실행할 수 있다는 뜻이다([Atlan](https://atlan.com/know/ai-agent-risks-guardrails/)). 그래서 완전 자율보다 사람 개입(human-in-the-loop)을 끼우는 방식이 2026년 현재의 정답으로 자리 잡았다.

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | 측정 기준 |
|------|------|--------|------|-----------|
| **Now (이번 분기)** | 챗봇으로 충분한 일과 에이전트가 필요한 일을 한 장으로 구분한다 | 본인 | 6월 | 구분표 1장 완성 |
| **Now (이번 분기)** | 되돌릴 수 있는 잡무 1개를 에이전트로 시범 위임한다 | 본인 | 6월 | 시범 1건 완료 |
| **Next (3~6개월)** | 자주 쓰는 도구의 '에이전트 모드'를 익히고 사람 확인 습관을 만든다 | 본인·팀 | 9월 | 정기 사용 루틴화 |
| **Later (6개월+)** | 결제·발송까지 맡길지 도구 안전장치를 보고 판단한다 | 도입 검토자 | 연내 | 안전장치 점검 후 결정 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: 어떤 일을 챗봇에 두고 어떤 일을 에이전트에 넘길지 정한다. 기준은 '되돌릴 수 있는가'와 '단계가 여러 개인가'다.
- **다음 단계**: 되돌릴 수 있는 다단계 잡무 1개를 골라 에이전트 시범 위임 | 책임자: 본인 | 일정: 6월 내
- **후속 보고 시점**: 시범 결과를 7월 초에 점검하고 확대 여부를 정한다.

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 '챗봇 대 에이전트' 사용 비중·만족도 회고 표를 추가한다.

**왜 진짜 중요한가**
정리하면, 챗봇은 지금도 대부분의 질문에 충분하고, 에이전트는 '여러 단계를 되풀이해야 하는 잡무'에서 빛난다. 지금 쓸 만한 것부터 작게 맡기고 반드시 확인하는 습관을 들이면, 위험은 낮추고 시간 절약은 챙길 수 있다.

---

## Appendix

### 챗봇 vs 에이전트 — 한 문장 정리

- 챗봇: 물어보면 답해 주고 멈추는, '한 번의 응답' 도구.
- 에이전트: 목표를 주면 스스로 계획·기억·도구를 써서 여러 단계를 끝내는, '실행' 도구.

### 예상 Q&A

**Q1**: ChatGPT는 챗봇인가 에이전트인가?
**A1**: 둘 다일 수 있다. 일반 대화로 쓰면 챗봇이고, '에이전트 모드'를 켜면 에이전트로 동작한다. OpenAI가 2025년 7월 ChatGPT 에이전트를 내놓으면서 한 앱이 두 역할을 다 한다([OpenAI](https://openai.com/index/introducing-chatgpt-agent/)).

**Q2**: 그럼 챗봇은 이제 필요 없나?
**A2**: 아니다. Anthropic도 단순한 질문은 단일 응답이면 충분하다고 본다([Anthropic](https://www.anthropic.com/engineering/building-effective-agents)). 단계가 하나면 챗봇이 더 빠르고 싸고 안전하다. 에이전트는 단계가 여러 개일 때만 이득이다.

**Q3**: 에이전트에 신용카드를 맡겨도 되나?
**A3**: 2026년 현재는 권하지 않는다. 결제·발송 같은 되돌리기 힘든 행동에는 사람 확인을 끼우는 게 정답이다. 에이전트는 악성 지시도 그대로 따를 수 있어 보안 위험이 있다([Atlan](https://atlan.com/know/ai-agent-risks-guardrails/)).

**Q4**: 일반인이 에이전트를 공짜로 쓸 수 있나?
**A4**: 본격 에이전트 기능은 대체로 유료다. ChatGPT 에이전트는 Plus(월 40회)·Pro(월 400작업) 같은 유료 플랜에서 쓸 수 있다([OpenAI](https://help.openai.com/en/articles/11752874-chatgpt-agent)).

## Glossary — 이 리포트에서 쓴 용어

| 용어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| AI | Artificial Intelligence | 인공지능 |
| 챗봇 | Chatbot | 사람과 대화하듯 글로 묻고 답하는 프로그램 |
| AI 에이전트 | AI Agent | 목표를 받으면 스스로 여러 단계를 실행하는 인공지능 |
| LLM | Large Language Model | 거대 언어 모델. ChatGPT 같은 챗봇·에이전트의 두뇌 |
| 프롬프트 인젝션 | Prompt Injection | 악성 지시를 슬쩍 끼워 넣어 AI를 속이는 공격 |
| human-in-the-loop | (사람 개입) | 중요한 행동 전에 사람이 확인·승인하는 방식 |

## 출처

1. [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents) — 2024-12-19 (Tier 0)
2. [A practical guide to building agents — OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) — 2025 (Tier 0)
3. [Introducing ChatGPT agent — OpenAI](https://openai.com/index/introducing-chatgpt-agent/) — 2025-07-17 (Tier 0)
4. [ChatGPT agent — OpenAI Help Center](https://help.openai.com/en/articles/11752874-chatgpt-agent) — 2025 (Tier 1)
5. [Gartner Predicts 40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) — 2025-08-26 (Tier 0)
6. [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) — 2025-06-25 (Tier 0)
7. [State of AI trust in 2026: Shifting to the agentic era — McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era) — 2026 (Tier 0)
8. [The Anatomy of an AI Agent: Memory, Tools, Planning, and Execution Explained — DEV](https://dev.to/ozfarooq/the-anatomy-of-an-ai-agent-memory-tools-planning-and-execution-explained-3il3) — 2025 (Tier 1)
9. [AI agent vs chatbot: the differences that matter in 2026 — DevRev](https://devrev.ai/blog/ai-agent-vs-chatbot) — 2026 (Tier 1)
10. [Agentic AI Stats / market size 2026 — OneReach](https://onereach.ai/blog/agentic-ai-adoption-rates-roi-market-trends/) — 2026 (Tier 1)
11. [AI Agent Risks & Guardrails: 2026 Enterprise Security Guide — Atlan](https://atlan.com/know/ai-agent-risks-guardrails/) — 2026 (Tier 1)
12. [Andrej Karpathy on agents / delegation (No Priors, 2026 정리)](https://pjfp.com/andrej-karpathy-on-autoresearch-ai-agents-and-why-he-stopped-writing-code-full-breakdown-of-his-2026-no-priors-interview/) — 2026 (Tier 2)

*Tier 분포*: Tier 0 (1차) 6건 / 총 12건 = **50%**. Tier 1 5건. Tier 2 1건. Tier 3 0건.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-06-02*

<!-- nav-start -->
---

← [이전 2026-06-01](<20260601-AI-심층분석-world-model-vs-llm>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-06-02](<20260602-AI-심층분석-netflix-headroom-token-cost>) →
<!-- nav-end -->
