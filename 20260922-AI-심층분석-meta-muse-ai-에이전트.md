# Meta Muse AI 에이전트: 무료로 맡겨볼 일과 아직 맡기지 말 일

*📅 2026-09-22 · 🔖 Meta, Muse, AI-에이전트, 에이전틱-커머스, 프라이버시*

---

## 1. 30초 요약

**Muse는 무료로 브라우저 대행을 시험할 수 있는 가장 쉬운 입구다. 다만 결제와 계정 연결은 작게 시작해야 한다.** Meta는 2026년 9월 8일 개인 AI 에이전트 Muse를 공개했다. 클라우드의 전용 가상머신(VM)에서 브라우저를 열어 폼 작성, 이메일, 예약, 구매를 대신 처리한다. [Meta 발표](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)

- **필요한 사람**: 반복 예약·폼 작성·구매 비교에 시간을 쓰는 미국·캐나다 거주 개인과 소규모 사업자
- **핵심 근거**: 무료 티어가 있고, 경쟁 브라우저 에이전트는 대부분 월 20달러 이상 유료 플랜에서만 열린다
- **다음 행동**: 결제가 없는 작업 하나로 1주일 시험한 뒤 커넥터 권한을 넓힌다

## 2. 이 제품이 맞는 사람과 상황

Muse는 "답을 주는 챗봇"보다 "일을 끝내는 대리인"이 필요한 사람에게 맞다. Meta가 든 예시는 여행 예약, 요금 협상, 레시피를 장보기 목록으로 바꾸기, 파티 초대 조율이다. 오래 걸리는 작업은 앱을 닫아도 계속 진행하고, 변화가 생기거나 승인이 필요할 때 돌아온다고 Meta는 밝혔다. [Meta 발표](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)

출시 당시에는 미국 한정이었다. 9월 18일 캐나다로 확대됐고 캐나다 Android 앱은 추후 제공된다. [iPhone in Canada](https://www.iphoneincanada.ca/2026/09/18/metas-muse-ai-agent-is-now-available-in-canada/) 한국 출시 발표는 9월 22일까지 확인하지 못했다.

## 3. 무엇을 할 수 있고 무엇이 달라졌나

### 사용자 기기가 아니라 Meta 클라우드에서 일한다

Muse는 사용자별로 격리된 Linux VM 안에서 브라우저를 조작한다. Meta 보안 블로그에 따르면 별도 감독 에이전트 Sentinel이 외부 서비스 연결과 모든 네트워크 통신을 승인하는 유일한 주체다. Meta는 API 키와 OAuth 토큰을 에이전트에 넘기지 않으며 "에이전트는 실제 토큰을 보지 못한다"고 밝혔다. [Meta 보안 블로그](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260922/20260922_marketing_architecture_01.webp" alt="Muse system architecture showing user controls, the isolated runtime cell, host-side safety and credential services, Sentinel, and connections to e..." />
<figcaption><em>Muse system architecture showing user controls, the isolated runtime cell, host-side safety and credential services, Sentinel, and connections to e..., 출처: https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse</em></figcaption>
</figure>


반대로 Anthropic의 Claude in Chrome은 사용자 브라우저에서 기존 로그인으로 클릭과 입력을 한다. [Anthropic 발표](https://claude.com/blog/claude-in-chrome-generally-available) Muse는 내 PC를 비워 두지만 로그인 정보는 Meta 쪽 저장소를 거친다.

### 쓰는 채널이 넓다

웹(muse.ai), iOS, Android, WhatsApp에서 쓰고 AI 글래스는 예정이다. 모델은 Meta가 "가장 유능한 모델"이라고 부르는 Muse Spark다. [Meta 발표](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) 결제는 Stripe Link를 쓰며, Shopify Shop Pay와 1Password 연동은 예정이다. [TechCrunch](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260922/20260922_marketing_key_content_03.webp" alt="Meta debuts its Muse AI agent. Will consumers trust it? | TechCrunch" />
<figcaption><em>Meta debuts its Muse AI agent. Will consumers trust it? | TechCrunch, 출처: https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/</em></figcaption>
</figure>


### 초기 채택 속도는 빠르지만 비교 조건이 다르다

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260922/20260922_marketing_key_content_02.webp" alt="Meta's AI agent, Muse, is chasing ChatGPT's App Store rise — and hit No. 1 with fewer downloads" />
<figcaption><em>Meta's AI agent, Muse, is chasing ChatGPT's App Store rise — and hit No. 1 with fewer downloads, 출처: https://tech.yahoo.com/ai/article/metas-ai-agent-muse-is-chasing-chatgpts-app-store-rise--and-hit-no-1-with-fewer-downloads-152809095.html</em></figcaption>
</figure>

Sensor Tower 추정치로 Muse는 출시 10일째인 9월 18일 미국 앱스토어 1위에 올랐다. 그 시점까지 미국 누적 다운로드는 73만 건 이상이다. [Yahoo Tech](https://tech.yahoo.com/ai/article/metas-ai-agent-muse-is-chasing-chatgpts-app-store-rise--and-hit-no-1-with-fewer-downloads-152809095.html) Apptopia 기준 첫 12일 미국·캐나다 iOS 다운로드는 Muse 180만, ChatGPT 130만이었다. [TechCrunch](https://techcrunch.com/2026/09/21/metas-muse-is-outpacing-chatgpts-early-mobile-launch/)

두 비교는 그대로 읽으면 안 된다. Muse는 iOS와 Android를 함께 냈고 ChatGPT는 2023년 iOS만 먼저 냈다. 하루 평균으로는 Muse 약 7.3만, ChatGPT 첫 8일 약 8.7만으로 Muse가 느리다. 인기는 확인되지만 "ChatGPT를 넘었다"는 결론은 조건부다.

## 4. 가격·제약·대안은 무엇인가

### 가격은 무료, 월 20달러, 월 100달러 세 단계다

TechCrunch에 따르면 무료 티어는 사용량 제한이 있다. 유료는 Power 월 20달러, Maximum 월 100달러다. 무료라도 시작할 때 결제 카드를 등록해야 한다. [TechCrunch](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/) SiliconANGLE은 무료 한도를 주당 1억 토큰으로 전했다. [SiliconANGLE](https://siliconangle.com/2026/09/08/meta-debuts-its-secure-by-design-personal-ai-agent-muse/) 유료 티어의 토큰 한도는 Meta 1차 자료에서 확인하지 못했다.

### 경쟁 제품과 비교하면 무료 입구가 차이다

| 제품 | 브라우저 대행을 쓰는 최저 조건 | 실행 위치 | 지역·상태 |
|---|---|---|---|
| Meta Muse | 무료(카드 등록 필요) | Meta 클라우드 VM | 미국·캐나다 |
| OpenAI ChatGPT agent | Plus 월 20달러, 월 40회 | 확인 못함 | Pro는 월 400회 |
| Anthropic Claude in Chrome | Pro 월 20달러 | 사용자 브라우저 | 8월 26일 정식 출시 |
| Google Gemini Spark | AI Ultra 월 100달러 | 확인 못함 | 미국 한정 베타 |

ChatGPT agent 한도와 요금은 [OpenAI 도움말](https://help.openai.com/en/articles/11752874-chatgpt-agent) 기준이다. OpenAI는 9월 10일부터 Pro 200달러 신규 가입을 일시 중단했다. Claude는 [Claude 가격](https://claude.com/pricing), Gemini Spark는 [Google 발표](https://blog.google/products-and-platforms/products/google-one/google-ai-subscriptions/) 기준이다. xAI Grok의 에이전트 요금은 1차 자료를 확인하지 못했다.

### 제약 1: 대형 쇼핑몰이 막을 수 있다

아마존은 9월 21일 Muse의 대리 구매를 차단했다. 아마존은 Muse가 신원을 밝히지 않고 고객 자격증명을 수집할 수 있다고 주장했다. Meta는 Muse가 비밀번호와 결제수단을 볼 수 없다고 반박했다. [GeekWire](https://www.geekwire.com/2026/amazon-blocks-metas-muse-ai-assistant-in-new-standoff-over-agentic-shopping/) 쇼핑 대행이 목적이면 자주 쓰는 쇼핑몰의 차단 여부부터 확인한다.

### 제약 2: 신뢰는 기술보다 이력의 문제다

TechCrunch는 Meta의 2019년 FTC 50억 달러 제재와 Cambridge Analytica 이력을 들어 소비자 신뢰를 관건으로 짚었다. [TechCrunch](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/) [Yahoo Tech](https://tech.yahoo.com/ai/article/metas-ai-agent-muse-is-chasing-chatgpts-app-store-rise--and-hit-no-1-with-fewer-downloads-152809095.html)가 인용한 Oppenheimer 설문에서 Meta에 비밀번호를 맡기겠다는 응답은 8%였다. Gartner 조사(미국 소비자 322명)에서도 AI에 구매 결정을 맡기겠다는 응답은 저관여 품목조차 최대 11%였다. [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-27-gartner-survey-finds-consumers-want-ai-shopping-help-but-not-ai-purchase-decisions) 두 조사 모두 탐색은 맡겨도 결정은 직접 하겠다는 결과다.


## 5. 실제로 어떻게 시작하나

1. muse.ai나 앱에서 Meta 계정으로 로그인한다(웹은 전화번호).
2. 결제 카드를 등록한다. 무료 티어도 필요하다.
3. 커넥터를 하나만 연결한다. 이메일은 읽기 전용으로 시작한다.
4. 결제 없는 작업을 맡긴다. 예: "다음 주 금요일 저녁 행사 3곳 찾아 비교표로 정리해줘."
5. 승인 요청이 오면 범위를 고른다. Meta는 1회, 세션, 작업, 기간 한정, 영구 중 선택하게 한다.
6. 감사 로그에서 Muse가 방문한 사이트와 한 행동을 확인한다.

로그인 흐름은 [Engadget 가이드](https://www.engadget.com/2256577/how-to-get-started-with-meta-s-new-ai-agent-muse/), 커넥터 흐름은 [ThursdAI 핸즈온 영상](https://www.youtube.com/watch?v=q_PKk3MiR9Y) 기준이다. 이 영상에서 Muse는 행사 티켓을 찾고 폼을 채운 뒤 Stripe Link 결제 승인을 요청하고 구매를 끝냈다. 다른 리뷰어는 영화 티켓 찾기는 성공했지만 신발 쇼핑 같은 브라우저 조작은 실패했다고 평가했다. [리뷰 영상](https://www.youtube.com/watch?v=2UwemqPkJSQ)

**성공 기준**: 1주일 동안 결과를 직접 검토한 시간이 작업을 혼자 했을 때보다 짧으면 권한을 한 단계 넓힌다.

## 6. 도입 전 체크리스트

### 신뢰·프라이버시·결제 리스크를 먼저 따진다

Meta는 프롬프트 인젝션을 "업계의 미해결 문제"로 인정했다. 웹페이지에 숨긴 지시로 에이전트를 조종하는 공격이다. Meta는 "Muse가 때때로 실수할 것"이라고도 밝혔다. 버그바운티는 최대 30만 달러, 한 사용자를 겨냥한 인젝션 성공은 최대 13만 달러다. [Meta 보안 블로그](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse) 이 보상 규모는 Meta도 위험을 실재로 본다는 신호다.

결제는 두 겹이다. 구매 전 사용자 확인을 거치고, Stripe Link가 일회용 카드번호를 만든다. [SiliconANGLE](https://siliconangle.com/2026/09/08/meta-debuts-its-secure-by-design-personal-ai-agent-muse/) 일회용 번호는 원번호 노출을 줄이지만 잘못된 승인까지 막지는 못한다.

데이터 정책은 Meta 발표 기준이다. 대화와 데이터를 광고 시스템과 공유하지 않고 모델 학습에서 빠질 수 있으며, 학습한 정보를 지우는 Forget 기능이 있다고 Meta는 밝혔다. 학습용 추론 기록은 개인정보를 지운 뒤 쓴다고 설명했다. 이 정책을 외부 감사로 검증한 자료는 찾지 못했다.

출시 직후 보안 결함 보도도 있다. Reuters는 내부 테스트에서 가드레일 우회로 iCloud 사진이 노출된 사례를 보도했다. [Reuters](https://www.carriermanagement.com/news/2026/09/09/291788.htm) 9월 21일에는 Patrick Wardle이 감염된 Mac에서 Muse를 탈취하는 제로데이를 공개했다. [Runtime Wire](https://runtimewire.com/article/meta-muse-mac-flaw-linked-iphone-access) Meta의 공식 대응은 확인하지 못했다.

### 실행 전·중·후 확인 항목

- [ ] 거주 지역이 미국 또는 캐나다인지 확인했다.
- [ ] 결제 한도가 낮은 카드를 따로 등록했다.
- [ ] 모델 학습 opt-out 설정을 켰다.
- [ ] 금융·건강 커넥터는 첫 달에 연결하지 않았다.
- [ ] 승인 범위를 "영구" 대신 "1회"나 "작업"으로 골랐다.
- [ ] 자주 쓰는 쇼핑몰이 Muse를 막는지 확인했다.
- [ ] 감사 로그를 주 1회 열어 예상 밖 행동을 찾았다.
- [ ] 같은 작업을 ChatGPT agent나 Claude in Chrome과 한 번 비교했다.

## 7. 출처와 조사 범위

- [Meta, Introducing Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) · [Meta, Muse 보안 접근법](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)

조사 기준일은 2026년 9월 22일이다. Meta 1차 자료에 경쟁사 가격 페이지, 매체 보도, 핸즈온 영상 2편을 대조했고 나머지 원문은 본문 링크에 있다. OpenAI 도움말 본문은 접근이 막혀 검색 결과로 확인했다. muse.ai 가격 페이지는 로그인이 필요해 유료 토큰 한도를 확인하지 못했다. Muse는 직접 시험하지 않았다.

<!-- nav-start -->
---

← [이전 2026-09-13](<20260913-AI-심층분석-fable-5-1-사용-방법>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-09-23](<20260923-AI-심층분석-메타-muse>) →
<!-- nav-end -->
