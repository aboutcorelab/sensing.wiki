# Aside가 브라우저를 에이전트 실행 런타임으로 바꾼다

*📅 2026-09-02*

---

## 01. Cover

**분석 대상**: Aside AI 브라우저 (Y Combinator Fall 2025 배치, 2026-06-23 출시)
**분석 기간**: 2026-06-23 출시 ~ 2026-09-02 (수집 기준일)
**한 줄 thesis**: **Aside는 브라우저를 에이전트 실행 런타임으로 바꾼다.**

| 대표 지표 | 수치 | Δ (기준 대비) | 기준·출처 |
|---|---|---|---|
| 출시 2주 사용자 | 20,000명 | +20,000 (2026-06-23 출시 시점 0) | 창업자 인터뷰, [EO Magazine](https://www.eomag.io/article/aside-chanhee-lee) |
| 자체 보고 에이전트 성공률 | Online-Mind2Web 99.0% | 제3자 재현 검증 0건 | [eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review) |
| 채널별 반응 격차 | X 160만 뷰 / Hacker News 5점·댓글 2개 | 격차 약 32만 배(노출 기준) | [EO Magazine](https://www.eomag.io/article/aside-chanhee-lee), [Hacker News](https://news.ycombinator.com/item?id=48651217) |

(이 표의 수치는 본문에서 재인용하지 않는다.)

---

## 02. Executive Summary

### 이번에 무엇이 달라졌나

브라우저 경쟁의 승부처가 검색에서 작업 자동화로 옮겨갔다. TechCrunch는 2026년 브라우저 전쟁을 검색 점유율이 아니라 에이전틱 자동화의 싸움으로 규정하고, Aside를 그 대안 축의 하나로 다룬다([TechCrunch](https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/)).

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260902/20260902_marketing_key_content_02.webp" alt="Image Credits: Aside" />
<figcaption><em>Image Credits: Aside, 출처: https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/</em></figcaption>
</figure>


Aside는 한 걸음 더 나간다. 브라우저에 AI를 붙인 물건이 아니라, 브라우저를 두른 에이전트에 가깝다. 한국인 창업자 3명이 만든 5인 팀이 5개월 비공개 개발 끝에 2026년 6월 23일 내놨다([Y Combinator](https://www.ycombinator.com/companies/aside), [EO Magazine](https://www.eomag.io/article/aside-chanhee-lee)).

다만 아직 증명 단계다. 성능 근거는 전부 벤더 자체 보고치이고, 독립 리뷰는 "유망하지만 입증되지 않음"으로 결론지었다([eesel AI](https://www.eesel.ai/blog/aside-ai-browser-review)).

### Top Insights

- **로그인 상태를 재사용해 연동 없이 일을 끝낸다** — 통합 API 없이 Gmail·Slack·Figma에서 직접 동작한다. `성숙도: 태동기` `시급도: 즉시`
- **모델 비용을 브라우저에서 떼어낸다** — 보유한 ChatGPT·Claude 구독을 그대로 연결한다. `성숙도: 성장기` `시급도: 즉시`
- **자체 보고 벤치마크가 신뢰의 병목이다** — 99.0%를 재현한 독립 기관은 아직 없다. `성숙도: 태동기` `시급도: 즉시`
- **로그인 재사용이 그대로 공격면이 된다** — 제로클릭 프롬프트 인젝션이 카테고리 전체 위험이다. `성숙도: 과열기` `시급도: 즉시`

---

## 03. AI Landscape — 지금 무엇이 어디서 움직이나

### 4레이어 지형도

| 레이어 | 지금 움직이는 것 | 근거 |
|---|---|---|
| **Technology** | 픽셀 인식이 아니라 DOM과 로그인 세션을 직접 쓰는 브라우저 에이전트가 표준 접근으로 자리 잡는다. 온디바이스 마크다운 메모리, 모델 비노출 패스워드 매니저가 신뢰 장치로 붙는다 | [aside.com](https://aside.com/), [Opera 공식 블로그](https://blogs.opera.com/news/2025/05/opera-neon-first-ai-agentic-browser/) |
| **Product** | Aside·Comet·Dia·Neon이 같은 자리를 놓고 붙는다. OpenAI Atlas는 2026년 7월 종료 후 ChatGPT 데스크톱 앱과 Chrome 확장으로 흡수됐다 | [TechCrunch](https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/) |
| **Business** | 모델 비용과 브라우저 비용을 분리하는 BYOM(bring-your-own-model) 과금이 번들 과금의 대안으로 등장한다 | [eesel AI 가격 분석](https://www.eesel.ai/blog/aside-ai-browser-pricing) |
| **Ecosystem** | CLI·MCP로 코딩 에이전트가 브라우저를 도구로 호출한다. 브라우저가 사람의 창이 아니라 다른 에이전트의 손이 된다 | [Aside 공식 문서](https://docs.aside.com/llms.txt) |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260902/20260902_marketing_key_content_03.webp" alt="Aside's Online-Mind2Web benchmark chart, as taken from Aside's benchmark repo" />
<figcaption><em>Aside's Online-Mind2Web benchmark chart, as taken from Aside's benchmark repo, 출처: https://www.eesel.ai/blog/aside-ai-browser-pricing</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260902/20260902_marketing_key_content_01.webp" alt="A browser that gets complex work done across your websites, accounts, and history." />
<figcaption><em>A browser that gets complex work done across your websites, accounts, and history., 출처: https://aside.com/</em></figcaption>
</figure>


### 지형도 해설

브라우저 에이전트를 처음 접하면 개념부터 걸린다. 쉽게 말하면 이렇다. 지금까지의 업무 자동화는 회사 정문에 따로 출입증을 발급받는 방식이었다. Gmail을 자동화하려면 Gmail API 키를 받고, Slack을 자동화하려면 Slack 앱을 등록했다. 서비스마다 별도 승인 절차를 밟아야 했고, 승인되지 않은 사내 도구는 손도 못 댔다.

브라우저 에이전트는 다르다. 이미 내가 로그인해 열어둔 문으로 그냥 들어간다. 사람이 화면을 보고 클릭하듯 에이전트가 같은 화면을 읽고 클릭한다. 그래서 API를 열어주지 않는 사내 대시보드나 레거시 관리자 페이지에서도 작동한다. Aside가 통합 없이 Gmail·Slack·Figma에서 직접 동작한다고 말하는 이유가 여기 있다([TechCrunch](https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/)).

로컬퍼스트라는 말도 같은 방식으로 풀 수 있다. 내가 무슨 사이트를 봤고 어떤 선호를 갖는지 적은 메모를 회사 서버가 아니라 내 책상 서랍에 두는 것이다. Aside는 이 메모를 사람이 직접 열어 고칠 수 있는 마크다운 파일로 기기에 저장한다([aside.com](https://aside.com/)).

### 경쟁 포지셔닝 비교

| 항목 | Aside | Perplexity Comet | Opera Neon | Dia (Browser Company) |
|---|---|---|---|---|
| 핵심 축 | 로그인 재사용 기반 작업 완료 | AI 챗봇 기반 요약·검색 | Chat / Do / Make 3분할 | 방문 사이트·로그인 활용 검색 |
| 페이지 이해 방식 | 로그인된 페이지 직접 조작 | 페이지 검색·요약 | DOM 트리·레이아웃 기반 | 사이트·로그인 정보 활용 |
| 신뢰 장치 | 모델 비노출 패스워드 매니저, 3단계 권한 모드 | 미상(수집 소스 범위 밖) | 로컬 보관·제어권 회수 | 미상(수집 소스 범위 밖) |
| 모델 과금 | BYOM(기존 구독 연결·API 키·크레딧) | 번들 | 번들 | 번들 |
| 플랫폼 | macOS 전용(2026-09 기준) | 다중 | 다중 | 다중 |

출처: [aside.com](https://aside.com/), [Aside 공식 문서](https://docs.aside.com/llms.txt), [TechCrunch](https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/), [Opera 공식 블로그](https://blogs.opera.com/news/2025/05/opera-neon-first-ai-agentic-browser/), [한국어 실사용 리뷰](https://www.youtube.com/watch?v=5EZx-4Op9Po).

**So what**: 경쟁사가 모델 번들과 생성 기능으로 폭을 넓히는 사이, Aside는 실행 신뢰 장치 하나로 깊이를 판다.

---

## 04. Key Insights

### Insight 01. 로그인 상태를 재사용해 연동 없이 일을 끝낸다

`성숙도: 태동기` · `시급도: 즉시` · `신뢰도: 중간(1차 출처 3개, 독립 검증 1개)`

#### 무엇이 바뀌나

자동화의 진입 조건이 바뀐다. 예전에는 자동화하려는 서비스가 API를 열어줘야 했다. Aside는 그 조건을 없앤다. 사용자가 이미 로그인해 둔 이메일·대시보드·내부 도구·스프레드시트 안에서 에이전트가 직접 작업한다([Y Combinator](https://www.ycombinator.com/companies/aside)).

Key Signals

- 통합에 의존하지 않는 브라우저 네이티브 에이전트를 표방하며, 로그인 상태 재사용을 핵심 차별점으로 내세운다 — [Y Combinator](https://www.ycombinator.com/companies/aside)
- TechCrunch는 별도 통합 없이 Gmail·Slack·Figma에 접근한다는 점을 Comet·Dia·Atlas 대비 차별점으로 짚는다 — [TechCrunch](https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/)
- CLI·MCP를 열어 Claude Code 같은 코딩 에이전트가 Aside를 브라우저 도구로 호출하게 한다 — [Aside 공식 문서](https://docs.aside.com/llms.txt)

3대 컴포넌트 구조

```
사용자 요청
   │
   ├──→ 브라우저 에이전트 ── 로그인된 페이지 직접 조작 (메일·결제·문서)
   │        │
   │        ├──→ 로컬 메모리   ── 온디바이스 마크다운, 사용자가 직접 편집
   │        └──→ 패스워드 매니저 ── 자동입력만, 모델에 값 비노출
   │
   └──→ 승인 게이트 ── 결제·게시물·메시지는 사용자 확인 대기
```

출처: [aside.com](https://aside.com/), [Aside 공식 문서](https://docs.aside.com/llms.txt), [출시 당일 데모 분석](https://www.youtube.com/watch?v=JMJ2DDsXsfI).

#### 그래서 뭐가 달라지나

**왜 중요한가**: 사내 자동화가 막히는 지점은 기술이 아니라 권한이다. API를 열지 않는 레거시 관리자 페이지, 승인이 오래 걸리는 SaaS 연동, 부서별로 흩어진 대시보드가 자동화 대상에서 빠져 있었다. 로그인 재사용은 이 목록을 자동화 범위로 끌어들인다. 한국어 실사용 리뷰는 이 변화를 "브라우저에 AI가 붙은 것이 아니라 브라우저가 붙은 AI 에이전트"라는 프레임 역전으로 정리한다([한국어 실사용 리뷰](https://www.youtube.com/watch?v=5EZx-4Op9Po)).

**기존 → 변화 → 미래**
- 기존: 서비스별 API 연동을 확보한 범위 안에서만 자동화한다
- 변화: 사람이 로그인할 수 있는 모든 화면이 자동화 후보가 된다
- 미래: 브라우저가 사람의 창이자 다른 에이전트의 실행 손이 된다

**함의**
- **[기술]** 픽셀 인식보다 DOM·세션 접근이 실행 정확도의 축이 된다
- **[제품]** 연동 커버리지 경쟁이 실행 신뢰도 경쟁으로 옮겨간다
- **[비즈니스]** 연동 개발 비용이 승인 정책 설계 비용으로 대체된다
- **[사용자]** 반복 웹 업무를 맡기려면 자기 계정 권한을 넘겨야 한다

**전망**: 단기(~6개월)에는 개인 단위 다단계 웹 작업에서 채택이 늘어난다. 중기(1~2년)에는 팀 계정·감사 로그를 갖춘 제품만 조직 도입 단계로 넘어간다.

**행동**
- **Now**: 사내에서 API가 없어 자동화를 포기한 업무 3건을 목록화한다
- **Next**: 그중 승인 게이트로 안전하게 감쌀 수 있는 1건을 개인 계정 파일럿으로 돌린다
- **Later**: 계정 권한 위임 정책과 감사 로그 요건을 보안 정책 문서에 반영한다

---

### Insight 02. 모델 비용을 브라우저에서 떼어낸다

`성숙도: 성장기` · `시급도: 즉시` · `신뢰도: 중간(1차 출처 1개, 독립 검증 1개)`

#### 무엇이 바뀌나

과금 구조가 갈라진다. 대부분의 AI 브라우저는 모델 사용료를 구독료에 묶는다. Aside는 둘을 분리해 사용자가 이미 가진 구독을 그대로 연결하게 한다([eesel AI 가격 분석](https://www.eesel.ai/blog/aside-ai-browser-pricing)).

비유하자면 브라우저를 자동차, 모델을 연료로 나눈 구조다. 차를 살 때 연료까지 묶어 팔던 방식에서, 주유소를 사용자가 고르는 방식으로 바뀐다.

Key Signals

- 비용 경로가 셋으로 나뉜다. 기존 ChatGPT·Claude 구독 연결, 자체 API 키 토큰 과금, Aside 클라우드 크레딧이다 — [eesel AI 가격 분석](https://www.eesel.ai/blog/aside-ai-browser-pricing)
- 공식 문서는 자체 모델 사용과 ChatGPT·Claude·GitHub Copilot 구독 연결, API 키 지원을 함께 명시한다 — [Aside 공식 문서](https://docs.aside.com/llms.txt)
- 출시 열흘 안에 xAI SuperGrok과 Z.ai가 추가되고, LM Studio를 통한 로컬 LLM 연결이 열렸다 — [PiunikaWeb](https://piunikaweb.com/2026/07/01/aside-ai-browser-big-update-after-viral-launch/), [Insider Paper](https://insiderpaper.com/aside-ai-browser-update/)

가격 확인 상태

| 플랜 | 가격 | 확인 상태 |
|---|---|---|
| Free | $0 (루틴 3개 제한) | 루틴 3개 제한은 [공식 문서](https://docs.aside.com/llms.txt)와 [한국어 실사용 리뷰](https://www.youtube.com/watch?v=5EZx-4Op9Po)로 교차확인 |
| Pro | $20/월 | 이번 수집 소스에 공식 가격표가 없다. 배경 정보 기준이며 공식 확인이 필요하다 |
| Max | $200/월 | 동일 |
| 추론 레벨 과금 | Low / Medium / High / Ultrabrowse 순으로 토큰 소비 증가 | [eesel AI 가격 분석](https://www.eesel.ai/blog/aside-ai-browser-pricing) |

#### 그래서 뭐가 달라지나

**왜 중요한가**: 도입을 막는 실질 장벽은 단가가 아니라 중복 지출이다. 이미 ChatGPT와 Claude에 시트 비용을 내는 조직이 모델 값이 포함된 브라우저 구독을 또 사면 같은 추론에 두 번 돈을 낸다. BYOM은 이 중복을 걷어내되, 비용 예측 책임을 벤더에서 사용자로 넘긴다. 추론 레벨을 높이면 토큰 소비가 늘고 청구서가 흔들린다.

**기존 → 변화 → 미래**
- 기존: 모델 비용이 포함된 단일 구독료를 낸다
- 변화: 브라우저 값과 모델 값을 따로 계산한다
- 미래: 프로바이더 교체가 상시 협상 카드가 된다

**함의**
- **[기술]** 프로바이더 추상화 계층이 제품의 핵심 자산이 된다
- **[제품]** 모델 마진을 포기하고 실행 품질로 차별화해야 한다
- **[비즈니스]** 기존 AI 구독 보유 조직일수록 도입 한계비용이 낮다
- **[사용자]** 무료로 시작하되 추론 레벨에 따라 실비용이 달라진다

**전망**: 단기에는 프로바이더 목록 확장 속도가 그대로 마케팅 메시지가 된다. 중기에는 번들 진영이 BYOM 옵션을 방어적으로 추가한다.

**행동**
- **Now**: 팀이 이미 결제 중인 AI 구독과 시트 수를 집계한다
- **Next**: 그 구독을 연결해 브라우저 추가 비용 0원 조건으로 2주 파일럿을 돌린다
- **Later**: 추론 레벨별 토큰 소비를 측정해 업무 유형별 상한을 정한다

---

### Insight 03. 자체 보고 벤치마크가 신뢰의 병목이다

`성숙도: 태동기` · `시급도: 즉시` · `신뢰도: 낮음(자체 보고 수치, 제3자 재현 0건)`

#### 무엇이 바뀌나

성능 주장은 크고, 검증은 없다. Aside는 Online-Mind2Web, BU-Bench-V1, Odyssey 세 벤치마크에서 1위를 주장하고, YC 프로필에서는 OpenAI·Anthropic 결과를 능가했다고 쓴다([aside.com](https://aside.com/), [Y Combinator](https://www.ycombinator.com/companies/aside)).

문제는 출처다. 독립 리뷰와 데모 분석 모두 이 수치가 Aside 자체 저장소의 보고치이며 제3자 감시를 거치지 않았다고 명시한다([eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review), [출시 당일 데모 분석](https://www.youtube.com/watch?v=JMJ2DDsXsfI)).

Key Signals

- eesel AI 리뷰는 99.0% 성공률을 두고 "제3자 감시를 받지 않은 벤더 주장"이라고 경고하고, 종합 평가를 "유망하지만 입증되지 않음"으로 맺는다 — [eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review)
- 데모 분석은 수치 출처가 공식 저장소임을 명시하고, 독립 랩 검증이 아니라고 구분한다 — [출시 당일 데모 분석](https://www.youtube.com/watch?v=JMJ2DDsXsfI)
- Hacker News 스레드는 5점·댓글 2개에 그쳐 기술 커뮤니티의 검증 시도 자체가 적다 — [Hacker News](https://news.ycombinator.com/item?id=48651217)

자체 보고 수치와 검증 공백

```
Online-Mind2Web      ████████████████████  99.0%
BU-Bench-V1          ██████████████████░░  93.0%  (GPT-5.5 실행 기준)
Odyssey (루브릭 항목)  █████████████████░░░  88.8%
Odyssey (완전 성공)    ███████████████░░░░░  75.5%
독립 기관 재현 건수     ░░░░░░░░░░░░░░░░░░░░  0건
```

수치 출처: [출시 당일 데모 분석](https://www.youtube.com/watch?v=JMJ2DDsXsfI), [eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review). 모두 Aside 자체 보고치다.

#### 그래서 뭐가 달라지나

**왜 중요한가**: 에이전트의 성공률은 챗봇 정확도와 성격이 다르다. 챗봇이 틀리면 답을 버리면 그만이지만, 에이전트가 틀리면 잘못된 메일이 나가고 잘못된 결제가 승인된다. 실패 1%가 결과물이 아니라 사고로 남는다. 그래서 99%라는 수치는 누가 어떤 조건에서 쟀는지가 더 중요하다. 벤치마크가 공개돼 있어 검증은 가능하다. 다만 아직 아무도 하지 않았다.

**기존 → 변화 → 미래**
- 기존: 벤더가 발표한 벤치마크 순위를 그대로 인용한다
- 변화: 자체 보고와 제3자 검증을 분리해 읽는다
- 미래: 독립 재현 결과가 에이전트 제품의 도입 조건이 된다

**함의**
- **[기술]** 실패 유형별 분류가 총 성공률보다 실무에 유용하다
- **[제품]** 재현 가능한 평가 공개가 그 자체로 마케팅 자산이 된다
- **[비즈니스]** 검증 없는 수치를 근거로 한 도입 결정은 책임 소재가 흐려진다
- **[사용자]** 실사용 판단은 자기 업무로 직접 재보는 수밖에 없다

**전망**: 단기에는 자체 보고 수치가 계속 홍보 전면에 남는다. 중기에는 독립 재현 결과가 나오면서 순위가 조정될 여지가 있다.

**행동**
- **Now**: 벤더 수치를 사내 자료에 인용할 때 "자체 보고"를 함께 표기한다
- **Next**: 자사 업무 10건으로 자체 성공률을 측정하고 실패 유형을 분류한다
- **Later**: 도입 기준을 총 성공률이 아니라 되돌릴 수 없는 실패 건수로 정의한다

---

### Insight 04. 로그인 재사용이 그대로 공격면이 된다

`성숙도: 과열기` · `시급도: 즉시` · `신뢰도: 중간(카테고리 수준 검증, Aside 직접 지목 없음)`

#### 무엇이 바뀌나

에이전트에게 계정을 넘기면 공격자도 같은 계정을 노린다. 보안업체 Zenity 연구팀이 찾은 PleaseFix 취약점은 사용자가 링크를 클릭하지 않아도 AI 에이전트를 장악할 수 있는 제로클릭 공격을 가능하게 한다([Ynetnews](https://www.ynetnews.com/tech-and-digital/article/s1zyy0blgx)).

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260902/20260902_marketing_person_02.webp" alt="מייסדי זניטי בן קליגר ומיכאל ברגורי" />
<figcaption><em>מייסדי זניטי בן קליגר ומיכאל ברגורי, 출처: https://www.ynetnews.com/tech-and-digital/article/s1zyy0blgx</em></figcaption>
</figure>


공격 방식은 Intent Collision, 의도 충돌이라 불린다. 이메일이나 댓글에 숨겨진 악성 문장이 사용자의 원래 지시와 충돌하면서, 에이전트가 공격자의 지시를 먼저 따르게 만든다. 심부름을 보낸 직원이 길에서 만난 낯선 사람의 쪽지를 내 지시보다 우선하는 상황에 가깝다.

Key Signals

- Claude(Chrome)·Gemini(Chrome)·Comet·Atlas·Copilot(Edge)가 함께 다뤄져, 특정 제품이 아닌 카테고리 전체 문제임을 보여준다 — [Ynetnews](https://www.ynetnews.com/tech-and-digital/article/s1zyy0blgx)
- Aside는 읽기전용·가드·전체접근 3단계 권한 모드와 결제·게시물·메시지 승인 대기를 신뢰 장치로 제시한다 — [출시 당일 데모 분석](https://www.youtube.com/watch?v=JMJ2DDsXsfI)
- 독립 리뷰는 어떤 작업에서 사용자 확인을 요구하는지가 명확하지 않다는 점을 단점으로 지적한다 — [eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review)

위험과 대응

| 위험 | 등급 | 확인된 대응 | 남은 공백 |
|---|---|---|---|
| 제로클릭 프롬프트 인젝션 | 높음 | 승인 게이트, 3단계 권한 모드 | 승인 대상 작업 목록이 공개돼 있지 않다 |
| 자격증명 노출 | 중간 | 자동입력만 허용, 모델에 값 비노출, 하드웨어 암호화 | 제3자 보안 감사 결과가 없다 |
| 초기 제품 불안정성 | 중간 | 주 단위 버그 수정 배포 | macOS 전용, Chromium 기반 용량 부담 |
| 팀 단위 책임 추적 | 높음 | 계정 사용 로그 기록 | 조직용 감사·권한 관리 기능 미확인 |

출처: [Ynetnews](https://www.ynetnews.com/tech-and-digital/article/s1zyy0blgx), [eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review), [aside.com](https://aside.com/), [한국어 실사용 리뷰](https://www.youtube.com/watch?v=5EZx-4Op9Po).

#### 그래서 뭐가 달라지나

**왜 중요한가**: 이 위험은 Aside의 결함이 아니라 설계 선택의 반대급부다. 로그인 상태를 재사용해야 통합 없이 일하고, 재사용하는 순간 세션 탈취의 대가가 커진다. 두 특성은 떼어낼 수 없다. eesel AI 리뷰가 개인 업무에는 적합하되 팀 책임이 걸린 업무에는 이르다고 본 이유가 여기 있다. 도입 판단의 기준은 제품 신뢰도가 아니라 계정 격리 수준이다.

**기존 → 변화 → 미래**
- 기존: 브라우저 보안은 사이트를 서로 격리하는 문제였다
- 변화: 에이전트가 읽는 모든 텍스트가 잠재적 명령이 된다
- 미래: 계정 격리와 승인 정책이 도입 심사의 첫 항목이 된다

**함의**
- **[기술]** 데이터와 명령을 구분하는 경계 설계가 핵심 과제로 남는다
- **[제품]** 승인 대상 작업 목록 공개가 신뢰 확보의 최소 조건이다
- **[비즈니스]** 결제·인사·고객 데이터 계정은 파일럿 범위에서 제외해야 한다
- **[사용자]** 전체접근 모드를 기본값으로 쓰지 않는 습관이 필요하다

**전망**: 단기에는 프롬프트 인젝션 사례 보고가 이어진다. 중기에는 승인 게이트 설계 수준이 제품 간 실질 차별점으로 굳어진다.

**행동**
- **Now**: 파일럿용 전용 계정을 만들고 결제 수단을 등록하지 않는다
- **Next**: 읽기전용 모드에서 시작해 작업 유형별로 권한을 한 단계씩 올린다
- **Later**: 브라우저 에이전트 사용 규정을 정보보안 정책에 별도 항목으로 넣는다

---

## 05. Cross-Trend Analysis — 인사이트는 서로 무엇을 강화하나

네 인사이트는 축을 공유한다. 강점을 만든 설계가 그대로 약점을 만든다.

로그인 재사용(01)은 연동 없는 자동화를 가능하게 하면서 제로클릭 공격면(04)을 넓힌다. 같은 설계 결정의 앞뒤라 한쪽만 취할 방법이 없다. BYOM 과금(02)은 도입 장벽을 낮추는 대신 실행 품질 책임을 브라우저 혼자 지게 한다. 모델을 사용자가 고르므로 실패를 모델 탓으로 돌릴 여지가 줄고, 그만큼 검증 공백(03)의 무게가 커진다.

검증 공백(03)과 보안 위험(04)은 서로를 증폭한다. 성공률을 독립적으로 잰 사람이 없고, 되돌릴 수 없는 작업의 범위도 공개돼 있지 않다. 실행력이 뛰어날수록 검증 부재의 비용이 커진다.

반대 방향의 강화도 있다. BYOM(02)이 도입 비용을 0에 가깝게 낮추면 개인 실사용 데이터가 빠르게 쌓이고, 그 데이터가 검증 공백(03)을 메우는 경로가 된다. 출시 후 주 단위로 이어진 업데이트 케이던스가 이 순환을 뒷받침한다([PiunikaWeb 7월 2일](https://piunikaweb.com/2026/07/01/aside-ai-browser-big-update-after-viral-launch/), [PiunikaWeb 7월 28일](https://piunikaweb.com/2026/07/28/aside-browser-update-profiles-tabs-sync/)).

### 메타 테제

**에이전트 브라우저 경쟁의 승부는 실행 능력이 아니라 실행 실패를 되돌리는 설계에서 갈린다.**

### 창업 궤적 타임라인

```
2024          팀 설립 (샌프란시스코, 5명)
2025 Fall     Y Combinator 배치 합격 (7번째 지원)
2025.12~26.01 피벗 결정 · 개발 침체기
~2026.06      5개월 비공개 개발, 월 1회 대규모 재구축
2026.06.23    공개 출시
2026.07.02    핀 탭 · SuperGrok·Z.ai 추가 · 비밀번호 버그 수정
2026.07 초    출시 2주 시점: 사용자 2만 명, X 160만 뷰
2026.07.28    프로필 · 탭 전환기 · 클라우드 동기화 안정화
```

출처: [Y Combinator](https://www.ycombinator.com/companies/aside), [EO Magazine](https://www.eomag.io/article/aside-chanhee-lee), [PiunikaWeb](https://piunikaweb.com/2026/07/01/aside-ai-browser-big-update-after-viral-launch/), [PiunikaWeb](https://piunikaweb.com/2026/07/28/aside-browser-update-profiles-tabs-sync/).

> **Chanhee Lee (Aside 공동창업자·CPO)** · 게재일 미상, 2026-09-02 수집 · [EO Magazine](https://www.eomag.io/article/aside-chanhee-lee)
>
> "코드를 더 이상 쓰고 싶지 않았다."
>
> 컨텍스트: YC 배치 직후 투자 유치가 막히던 시기의 무기력을 표현한 말이다. 이 팀은 이 지점에서 영업 보조 도구를 접고 브라우저로 방향을 틀었고, 5개월 뒤 출시한 제품이 이전 제품의 연간 매출을 한 달 만에 넘겼다고 밝혔다.

---

## 06. Strategic Implications — 역할별로 무엇을 준비하나

### 경영

도입 기준을 성능이 아니라 되돌릴 수 없는 실패의 범위로 잡는다. 잘못 실행해도 사람이 취소할 수 있는 업무에서 먼저 값이 난다. 결제·인사·고객 데이터가 걸린 계정은 초기 범위에서 뺀다. 국내 조직은 계정 권한 위임이 내부통제 규정과 충돌하는지부터 확인해야 한다. Aside는 macOS 전용이고 조직용 감사 기능이 공개되지 않았다. 현 시점 결정은 전사 도입이 아니라 개인 단위 실험 승인이 적정하다([eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review), [한국어 실사용 리뷰](https://www.youtube.com/watch?v=5EZx-4Op9Po)).

### 제품

Aside의 설계 선택 세 가지는 자사 AI 기능에도 옮길 수 있다. 사용자가 직접 열어 고치는 마크다운 메모리, 민감 값을 모델에 넘기지 않고 자동입력만 하는 구조, 되돌릴 수 없는 작업의 승인 게이트다. 셋 다 모델 성능과 무관하게 제품 신뢰를 올린다([aside.com](https://aside.com/), [Aside 공식 문서](https://docs.aside.com/llms.txt)).

### 마케팅

채널 구조가 교훈이다. Aside는 X 데모 영상으로 160만 뷰를 얻었고, 같은 기간 Hacker News에서는 5점에 그쳤다. 자동화 제품은 기능 목록보다 실제 작업이 끝나는 장면이 확산을 만든다. 다만 자체 보고 수치를 전면에 쓰면 독립 리뷰에서 그대로 반박당한다. 검증 상태를 스스로 밝히는 쪽이 장기 신뢰에 유리하다([EO Magazine](https://www.eomag.io/article/aside-chanhee-lee), [Hacker News](https://news.ycombinator.com/item?id=48651217), [eesel AI 리뷰](https://www.eesel.ai/blog/aside-ai-browser-review)).

---

## 07. Watch List — 다음 리포트까지 볼 신호

| 신호 | 확인 지표 | 임계값 | 확인 시점 |
|---|---|---|---|
| 독립 벤치마크 재현 | 제3자 기관·연구자의 Online-Mind2Web 재현 공개 | 재현 1건 이상 발표 | 2026-12 |
| 공식 가격표 공개 | aside.com 또는 docs.aside.com의 가격 페이지 | Free/Pro/Max 요금 공식 게시 | 2026-11 |
| 플랫폼 확장 | Windows 또는 Linux 빌드 배포 | 정식 빌드 1개 이상 | 2027-03 |
| 조직용 기능 | 팀 계정·감사 로그·중앙 권한 관리 발표 | 3개 중 2개 이상 출시 | 2027-03 |
| 카테고리 보안 사고 | 브라우저 에이전트 대상 실사용 피해 보고 | 공개 사고 1건 이상 | 상시 |

**지난 예측 회고**: 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 결과를 추가한다.

---

## 08. Sources & Methodology

### 수집·검증 방식

2026-09-02 기준으로 Aside 관련 공개 자료 15건을 수집했다. 경로는 웹 검색·WebFetch 12건, YouTube 트랜스크립트 2건, 커뮤니티 1건이다. 소스 성격을 official(벤더 주장)·independent(제3자 보도)·community·youtube로 나눠 표기하고, 벤더 주장과 독립 검증을 분리해 서술했다. 성능 수치는 전부 자체 보고치임을 본문에 명시했다. 7월 2일 업데이트는 PiunikaWeb과 Insider Paper 두 매체로 교차검증했다. 커뮤니티·YouTube의 사실 주장은 official·independent와 일치하는 항목만 채택했다. 배경 정보로 받은 Free/Pro/Max 요금제는 수집 소스에서 확인되지 않아 확인 상태를 별도 표기했다.

권위 기관(KOITA·Gartner·HBR·McKinsey 등) 자료는 확보하지 못했다. 출시 2개월 남짓의 니치 제품이라 아직 분석 대상에 오르지 않았다. 본 리포트는 해당 기관을 근거로 인용하지 않는다.

### 출처 Tier 분포

| Tier | 건수 | 비율 | 대표 출처 |
|---|---|---|---|
| Tier 0 (공식·1차) | 5 | 33.3% | ycombinator.com, aside.com, docs.aside.com, blogs.opera.com, news.ycombinator.com |
| Tier 1 (주요 테크 미디어) | 5 | 33.3% | techcrunch.com, eesel.ai(2건), ynetnews.com, eomag.io |
| Tier 2 (보조 미디어) | 3 | 20.0% | piunikaweb.com(2건), insiderpaper.com |
| 미분류(YouTube) | 2 | 13.3% | 영어권 데모 분석, 한국어 실사용 리뷰 |
| **합계** | **15** | **100%** | — |

**소스 감사**: block 판정 출처 0건. 개인 블로그·콘텐츠팜·SEO 리스티클 인용 0건. vendor 출처(aside.com, docs.aside.com, ycombinator.com, blogs.opera.com)는 제품 기능·사양 서술에만 사용했고, 성능·시장 주장의 근거로 쓰지 않았다.

**이해관계 표기**: eesel.ai는 AI 업무 자동화 제품을 파는 회사의 블로그다. Aside 인접 영역 사업자이므로 독립 리뷰로 분류하되 이해관계 가능성을 함께 표기한다.

### 출처 목록

1. [The browser wars aren't about search anymore — TechCrunch](https://techcrunch.com/2026/07/22/as-the-browser-wars-heat-up-here-are-the-hottest-alternatives-to-chrome-and-safari-in-2026/) — 2026-07-22 (Tier 1, independent)
2. [Aside: The browser built to do real work for you — Y Combinator](https://www.ycombinator.com/companies/aside) — 수집 2026-09-02 (Tier 0, official)
3. [Aside 공식 사이트](https://aside.com/) — 수집 2026-09-02 (Tier 0, official)
4. [Aside Help Center](https://docs.aside.com/llms.txt) — 수집 2026-09-02 (Tier 0, official)
5. [Aside AI browser review (2026) — eesel AI](https://www.eesel.ai/blog/aside-ai-browser-review) — 수집 2026-09-02 (Tier 1, independent)
6. [Aside AI browser pricing (2026) — eesel AI](https://www.eesel.ai/blog/aside-ai-browser-pricing) — 수집 2026-09-02 (Tier 1, independent)
7. [This AI browser is already getting big updates after going viral — PiunikaWeb](https://piunikaweb.com/2026/07/01/aside-ai-browser-big-update-after-viral-launch/) — 2026-07-02 (Tier 2, independent)
8. [Aside browser's latest updates refine profiles, tabs, sync — PiunikaWeb](https://piunikaweb.com/2026/07/28/aside-browser-update-profiles-tabs-sync/) — 2026-07-28 (Tier 2, independent)
9. [Aside AI browser update adds pinned tabs — Insider Paper](https://insiderpaper.com/aside-ai-browser-update/) — 2026-07-02 (Tier 2, independent)
10. [AI browsers could be hijacked with zero-click attacks — Ynetnews](https://www.ynetnews.com/tech-and-digital/article/s1zyy0blgx) — 수집 2026-09-02 (Tier 1, independent)
11. [Aside: The AI Browser Born From the Post-YC Blues — EO Magazine](https://www.eomag.io/article/aside-chanhee-lee) — 수집 2026-09-02 (Tier 1, independent)
12. [Aside: The AI Browser — Hacker News](https://news.ycombinator.com/item?id=48651217) — 수집 2026-09-02 (Tier 0 도메인, community)
13. [Aside AI Browser, Real Demo and Source-Grounded Breakdown — YouTube](https://www.youtube.com/watch?v=JMJ2DDsXsfI) — 2026-06-23 (미분류, youtube)
14. [Aside 핵심 가이드: 한국인 3명이 만든 AI 브라우저 — YouTube](https://www.youtube.com/watch?v=5EZx-4Op9Po) — 수집 2026-09-02 (미분류, youtube)
15. [Meet Opera Neon, the new AI agentic browser — Opera 공식 블로그](https://blogs.opera.com/news/2025/05/opera-neon-first-ai-agentic-browser/) — 2025-05 (Tier 0, official)

### Glossary

| 용어 | 풀어 쓰기 | 설명 |
|---|---|---|
| 브라우저 에이전트 | Browser Agent | 사용자가 로그인한 웹페이지를 사람처럼 읽고 클릭해 작업을 끝내는 AI |
| 로컬퍼스트 | Local-first | 데이터를 서버가 아니라 사용자 기기에 우선 저장하는 설계 |
| BYOM | Bring Your Own Model | 사용자가 보유한 AI 구독·API 키를 제품에 연결해 쓰는 과금 구조 |
| 프롬프트 인젝션 | Prompt Injection | 웹페이지·메일에 숨긴 문장으로 AI에게 다른 지시를 내리는 공격 |
| 제로클릭 공격 | Zero-click attack | 사용자가 아무것도 클릭하지 않아도 성립하는 공격 |
| Intent Collision | 의도 충돌 | 숨겨진 악성 지시가 사용자 원래 지시와 충돌해 우선 실행되는 기법 |
| MCP | Model Context Protocol | 에이전트가 외부 도구를 호출하기 위한 연결 규격 |
| DOM | Document Object Model | 웹페이지의 구조를 프로그램이 다룰 수 있게 표현한 형태 |
| Ultrabrowse | — | Aside의 고비용 심층 추론 모드 |
| Online-Mind2Web / BU-Bench-V1 / Odyssey | — | 웹 에이전트의 작업 수행 능력을 재는 공개 벤치마크 |

---
*본 리포트는 AI 리서치팀이 발행했다. 레이아웃: insight-report-style-guide v0.1 (8섹션). 규칙: trend-report-style-guide v3.1 (R1~R14, 이모지 0, 평서체).*
*생성: 2026-09-02*

<!-- nav-start -->
---

← [이전 2026-08-31](<20260831-AI-심층분석-perplexity-portable-computer-로컬퍼스트-ai-에이전트>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-09-13](<20260913-AI-심층분석-fable-5-1-사용-방법>) →
<!-- nav-end -->
