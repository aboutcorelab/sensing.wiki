# [AI 심층분석] Google I/O 2026 — 100건의 발표로 본 행동(action) 인프라 시대의 개막

*📅 2026-05-24*

---

## 1. Executive Summary — Google I/O 2026은 프롬프트 시대의 종료를 공식 선언했다

**Google I/O 2026은 프롬프트 시대를 끝낸 키노트다.**

이 섹션은 "I/O 2026의 100건 발표가 산업에 던진 단일 메시지가 무엇인가"에 답한다. Alphabet·Google CEO Sundar Pichai는 2026년 5월 19일 Mountain View Shoreline Amphitheater에서 7,000명의 현장 청중을 두고 2시간 키노트를 열었다. 그는 첫 문장으로 "10년 전 회사를 AI First로 전환했다. 오늘 우리는 prompt(프롬프트, 명령어 입력)에서 action(행동, 실행)으로의 전환을 가속한다"고 못 박았다. 이날 발표된 100건의 AI 관련 항목은 4개 축으로 묶인다. 첫째, Gemini 3.5 Flash라는 토큰 단가·속도 동시 재정의. 둘째, Spark·Antigravity·Managed Agents 3계층 에이전트 스택. 셋째, SynthID·C2PA 통합으로 들어선 콘텐츠 출처(provenance) 표준. 넷째, Android XR 안경·Universal Cart·Gmail Live가 묶어내는 상시 자율 자동화 표면이다. 이 4개 축은 각각 다른 발표처럼 보이지만 한 가지 결론으로 수렴한다. Google은 모델 회사를 넘어 행동 인프라(action infrastructure) 회사로 정체성을 옮긴다.

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|---|---|---|---|
| I/O 2026 AI 발표 총 건수 | 100건 | +22% vs I/O 2025(82건) | blog.google '100 things we announced' |
| Gemini 3.5 Flash 출력 속도 | 4× (다른 frontier 모델 대비) | 신규 (Flash 시리즈 첫 frontier급) | Google DeepMind Model Card |
| Flash 출력 토큰 가격 | $9.00 / 1M tokens | 약 50% 낮음 (비교 frontier 대비) | Google AI Studio Pricing |
| Google 2026 CapEx 가이던스 | $180~190B | +38% YoY (vs 2025 $130B대) | Alphabet IR / Google Cloud Blog |
| 엔터프라이즈 절감 주장 | $1B / 연 | 1T tokens/day 워크로드 80% 이전 가정 | VentureBeat / Google Cloud |
| TPU 8t (학습용) 성능 | 3× compute, 2× perf/W | vs 전세대 Ironwood (TPU v7) | Google Cloud Next '26 |
| Gartner 엔터프라이즈 앱 AI 에이전트 탑재율 | 40% (2026 말 예상) | vs <5% in 2025 | Gartner Press 2025-08-26 |

**정보원 신뢰도**

| 등급 | 출처 | 비고 |
|---|---|---|
| 높음 | Google·Google DeepMind·Google Cloud 공식 블로그, Alphabet IR | 1차 발표 자료 |
| 높음 | Gartner, McKinsey, Stanford HAI, HBR, Bain | 권위 기관 검증 데이터 |
| 중간 | TechCrunch, VentureBeat, 9to5Google, Cybernews | 키노트 직접 취재 |
| 중간 | DataCamp, Everest Group, C2PA Viewer | 산업 분석 보충 |

**왜 진짜 중요한가.** 한국의 마케터·PM·임원은 보통 신규 모델 발표를 "벤치마크 몇 점 올라갔는가"로 읽어왔다. 그러나 I/O 2026의 본질은 모델이 아니라 그 위에 놓이는 에이전트 게이트웨이(Agent Gateway)·결제 프로토콜(AP2, Agent Payments Protocol)·출처 표준(SynthID·C2PA)이다. 즉 의사결정 단위가 "어떤 모델을 쓸까"에서 "어떤 행동 표준에 우리 워크플로우를 올릴까"로 이동했다. 이 변화를 6~12개월 안에 읽지 못하면 2027년의 자동화 캐파(capacity, 처리량)에서 두 단계 뒤처진다.

다음 섹션은 100건을 4개 축으로 분해해 무엇이 정말 새로운지 정리한다.

## 2. 핵심 내용 — 100건을 4개 축으로 압축하면 단일한 그림이 보인다

이 섹션은 "I/O 2026의 100건 발표를 어떤 4개 축으로 읽어야 하는가"에 답한다. 가격·인프라(축 1)가 토큰 경제를 다시 설정하고, 에이전트 스택(축 2)이 그 위에 행동 계층을 쌓고, 콘텐츠 표준(축 3)이 출력물의 진위를 책임지고, Android·검색·자동화(축 4)가 사용자가 만나는 표면을 모두 에이전트화한다. 네 축은 서로 인용 관계로 묶인다.

### 2-1. 가격·인프라 — Gemini 3.5 Flash가 토큰 경제를 다시 설정했다

**Flash가 frontier가 됐다. Pro가 아닌 Flash가 기준 모델이다.**

Google은 Gemini 3.5 Flash를 "frontier intelligence와 action을 결합한 시리즈의 첫 모델"로 발표했다. 출력 토큰 처리 속도 기준 다른 frontier 모델 대비 4배 빠르며, Gemini 3.1 Pro를 코딩·에이전트 벤치마크에서 능가한다는 것이 Google의 공식 표현이다. 가격은 입력 $1.50 / 1M tokens, 출력 $9.00 / 1M tokens, 캐시 입력 $0.15 / 1M tokens다.

```
Gemini 3.5 Flash 벤치마크 (상대 비교, 출처: DataCamp·NxCode 종합)

SWE-Bench Pro (실세계 코딩)
  Opus 4.7     ████████████████████████████ 64.3%
  GPT-5.5      █████████████████████████    58.6%
  Flash 3.5    ███████████████████████      55.1%

MCP Atlas (Agentic Tool Use)
  Flash 3.5    █████████████████████████████████  83.6%
  Gemini 3.1 P █████████████████████████████      75.3%

Terminal-Bench 2.1
  GPT-5.5      ███████████████████████████████ 78.2%
  Flash 3.5    ██████████████████████████████  76.2%
  Gemini 3.1 P █████████████████████████       70.3%
```

**[조직]** 마케팅 자동화 팀이 LLM 호출 비용을 줄이려 1.5~2년 기다려온 "Flash가 Pro급 능력에 도달"이라는 시나리오가 현실화됐다. 동일 워크플로우를 Pro에서 Flash로 옮기면 토큰 단가는 절반, 응답 지연(latency)은 1/3 수준으로 떨어진다. VentureBeat는 Google의 주장을 인용해, 1조(1T) 토큰/일 워크로드의 80%를 Flash·기타 frontier 조합으로 이전하면 연 $1B을 절감할 수 있다고 보도했다.

**[산업]** Google AI Ultra 요금제가 재편됐다. 기존 최상위 티어가 $250에서 $200으로 인하됐고(Gemini 앱·Antigravity 사용량이 AI Pro의 20배), 신규 $100/월 진입 티어가 신설됐다(Pro의 5배 사용량). 이는 OpenAI Pro($200), Anthropic Max($100~200) 라인업과 정면 가격 경쟁이다. **[패러다임]** Google은 같은 날 2026년 CapEx를 $180B~190B로 가이드했다. 8세대 TPU는 처음으로 학습용 TPU 8t와 추론용 TPU 8i로 분리됐고, TPU 8t는 전세대 Ironwood(TPU v7) 대비 3배 raw compute·2배 perf/W를 달성한다. Anthropic이 1차 40만 칩(약 $10B)·2차 60만 칩(GCP rent 약 $42B RPO) 규모로 Ironwood를 도입한 사실은 "TPU가 Nvidia GPU 대안이 됐다"는 신호다.

**왜 진짜 중요한가.** Flash가 토큰 단가의 새 바닥을 깐 동시에 Google이 추론(inference) 인프라를 분리·확장하면서, 2027년의 추론 단가는 또 한 단계 떨어질 가능성이 크다. 한국 기업이 지금 LLM 도입을 미루고 있다면, 비용을 이유로 한 미루기는 더 이상 유효한 핑계가 아니다. 다음은 그 위에 올라가는 에이전트 계층이다.

### 2-2. 에이전트 — Spark·Antigravity·Managed Agents 3계층 스택이 완성됐다

**Google이 처음으로 소비자·개발자·엔터프라이즈 3계층 에이전트 스택을 동시에 공개했다.**

| 계층 | 제품 | 대상 사용자 | 핵심 차별점 |
|---|---|---|---|
| 소비자 | Gemini Spark | 개인·SMB | 24/7 백그라운드 작동, Gmail/Docs/Sheets 기본 통합, MCP로 Uber·OpenTable·Lyft·Zillow·Instacart 등 30+ 서드파티 연결 |
| 개발자 | Antigravity 2.0 | 개발자·팀 | 데스크탑 앱, 에이전트 cohort 오케스트레이션, IDE 통합 |
| 엔터프라이즈 | Managed Agents API + Agent Gateway | 기업 IT | 격리된 ephemeral VM, DLP(Data Loss Prevention) 강제, 자격증명 노출 차단 |

**[조직]** Spark는 "당신을 대신해 행동한다(act on your behalf)"는 한 줄로 요약된다. 다음 주 미국 AI Ultra 가입자부터 롤아웃되며, 여름 동안 Workspace 비즈니스 고객 대상 프리뷰가 열린다. TechCrunch는 Spark가 사실상 "Gmail에 들어간 personal agent"라며, OpenAI ChatGPT Operator·Anthropic Computer Use에 대한 Google의 정면 대응이라 평가했다.

**[산업]** Managed Agents API는 Antigravity가 가진 에이전트 harness(러닝타임)를 단일 API 호출로 제공한다. Google AI Studio Lead Logan Kilpatrick은 "API 호출 한 번으로 완전히 프로비저닝된 에이전트와 원격 샌드박스를 받게 된다"고 설명했다. 같은 날 ADK 2.0(Agent Development Kit)가 함께 발표돼, 로컬 프로토타이핑과 클라우드 배포가 공유 프로토콜 위에서 돌아간다.

**[패러다임]** Agent Gateway는 모든 에이전트 트래픽이 통과해야 하는 네트워크 강제점이다. Symantec(Broadcom Enterprise Security Group)이 첫 ISV 파트너로 합류해 DLP 스캐닝을 게이트웨이 레이어에서 강제한다. 즉 "에이전트가 어떤 데이터에 접근했고 어디로 보냈는가"가 인프라 레벨에서 감사된다. Bain & Company는 같은 주 발행한 Cloud Next 분석에서 이를 "agentic enterprise control plane"이라 명명했다.

```
3계층 스택 데이터 흐름

[User] → Spark (consumer agent)
              ↓ MCP
       30+ 서드파티 (Uber·OpenTable·Zillow ...)
              ↓
[Developer] → Antigravity 2.0 (IDE + orchestrator)
              ↓ Managed Agents API
[Enterprise] → Agent Gateway (DLP·DLP·자격증명 vault)
              ↓
       Gemini 3.5 Flash + tools + remote sandbox
```

**왜 진짜 중요한가.** 한국 기업이 "에이전트는 아직 실험 단계"라고 판단하던 2025년 후반의 상황은 더 이상 적용되지 않는다. Google이 한꺼번에 3계층 스택을 깐 의미는 "엔터프라이즈가 거버넌스 없이 에이전트를 도입할 변명이 사라졌다"는 것이다. 다음은 그 행동의 결과물(콘텐츠)을 어떻게 표시할 것인가의 문제다.

### 2-3. 콘텐츠 표준 — SynthID와 C2PA가 한 묶음으로 묶였다

**Google·OpenAI·NVIDIA·ElevenLabs·Kakao가 같은 날 같은 표준을 채택했다.**

Google은 SynthID 워터마크와 C2PA(Coalition for Content Provenance and Authenticity, 콘텐츠 출처·진위 연합) Content Credentials를 Google Search, Chrome, Gemini, Lens, Circle to Search에 전면 확대 통합한다고 발표했다. 두 표준은 보완 관계다. C2PA는 파일 메타데이터에 "누가, 어떤 도구로, 언제, 어떤 편집을 했는가"를 기록하고, SynthID는 픽셀·오디오 파형 안에 영구 워터마크를 박는다. 메타데이터가 손실돼도 워터마크는 남고, 워터마크가 약해져도 메타데이터는 남는 이중 레이어다.

**[조직]** 마케팅 팀이 AI 생성 이미지·비디오를 캠페인에 쓸 때, 2026년 하반기부터 Search·Chrome이 이를 자동으로 라벨링한다. C2PA Viewer는 같은 날 "OpenAI도 SynthID를 채택했고, NVIDIA·ElevenLabs·Kakao가 동조했다"고 보도했다. 즉 자사 콘텐츠가 "AI 생성"으로 표시되는 것을 막을 수 없다.

**[산업]** Adobe·Microsoft·Meta가 이미 C2PA 위원회 멤버였고, Google·OpenAI 합류로 사실상의 표준 경쟁이 종결됐다. **[패러다임]** "AI 콘텐츠 = 무표시"의 시대가 끝났다. Glitchwire는 이를 "ungoverned AI content 시대의 종료 신호"라 표현했다.

**왜 진짜 중요한가.** 한국 광고·미디어 기업이 SynthID·C2PA 대응 워크플로우를 구축하지 않으면, 2026년 4분기부터 Google Search·Chrome에서 자사 콘텐츠가 "출처 미상" 또는 "AI 생성 — 검증 불가"로 표시될 수 있다. 다음은 사용자가 직접 만나는 표면이다.

### 2-4. Android·검색·자동화 — XR 안경·Universal Cart·Gmail Live가 자율 자동화 표면을 묶는다

**검색·쇼핑·이메일·하드웨어가 동시에 에이전트화됐다.**

Android XR 인텔리전트 안경은 가을 출시된다. 두 가지 폼팩터(audio glasses, display glasses)로 분리됐고, Samsung·Qualcomm 공동 플랫폼 위에 Gentle Monster·Warby Parker가 디자인 파트너로 합류했다. 사용자는 "Hey Google"로 Gemini를 호출하거나 측면 탭으로 활성화해, Uber 호출·Mondly 언어 학습 등 폰의 앱 기능을 음성으로 실행한다. Apple Vision Pro의 폐쇄형 모델 대비 개방형 안경 폼팩터가 가진 차별점이다.

Universal Cart는 Search, Gemini, YouTube, Gmail을 가로지르는 단일 카트다. 사용자가 어디서든 상품을 추가하면 카트가 백그라운드에서 가격 추적·재입고 알림·딜 검색을 수행한다. AP2(Agent Payments Protocol) v0.2가 "Human Not Present" 결제를 지원해, 한정판 티켓이 풀리는 순간 에이전트가 자율 구매를 실행한다. Google은 같은 날 AP2를 FIDO Alliance에 기증해 표준화를 가속한다고 발표했다. McKinsey는 agentic commerce 시장이 2030년 $5T 규모에 이를 것이라 추정한다.

Gmail Live와 Docs Live는 음성 대화형 인터페이스다. "내 비행기 게이트가 어디지?", "이번 주 아이 학교 일정은?" 같은 자연어 질문에 받은편지함 전체를 검색해 답한다. Docs Live는 "thought partner"로 작동해, 사용자 허가 하에 Gmail·Drive·Chat·웹에서 맥락을 끌어와 초고를 함께 쓴다. Workspace 비즈니스 고객에게 이번 여름 프리뷰가 열린다.

**[조직]** 마케팅·세일즈·고객지원 팀의 "받은편지함 처리 시간"이 구조적으로 단축된다. **[산업]** Universal Cart가 표준이 되면 "어디서 사느냐"보다 "에이전트가 어디 카트에 넣었느냐"가 전환의 핵심 변수가 된다. **[패러다임]** Android XR이 안경 폼팩터에서 살아남으면, 모바일 이후 10년의 다음 컴퓨팅 표면이 결정된다.

**왜 진짜 중요한가.** 한국 e커머스·앱 사업자는 "검색 트래픽이 떨어진다"는 2025년의 우려를 이제 "내 상품이 Universal Cart에 들어가는 데이터 표준을 따르고 있는가"로 바꿔야 한다. 다음 섹션은 이 네 축이 조직·산업·패러다임 차원에서 어떤 의미인지 정리한다.

## 3. 인사이트 — 조직·산업·패러다임 3계층에서 의미가 동시에 바뀐다

이 섹션은 "이 발표를 마케터·PM·임원이 각자 어떻게 해석해야 하는가"에 답한다. 같은 100건의 발표를 (a) 자기 조직의 R&R 변화, (b) 자기 산업의 경쟁 구도, (c) 디지털 패러다임 자체의 이동이라는 세 렌즈로 분리해 본다.

### 3-1. 조직 차원 — Agent Manager라는 신규 역할이 정식화된다

**[조직]** HBR은 2026년 2월 "To Thrive in the AI Era, Companies Need Agent Managers"에서 Salesforce 사례를 소개했다. 지원팀의 "support agent manager"가 사람이 아닌 에이전트 fleet을 관리하며, 학습·적응 패턴을 모니터링한다. **[조직]** 같은 잡지 3월 호 "To Scale AI Agents Successfully, Think of Them Like Team Members"는 에이전트에 역할·경계·책임·평가 주기를 부여해야 한다고 권고한다. **[조직]** McKinsey 2026 State of AI Trust 보고서는 현재 23%의 조직이 한두 개 기능에서 에이전틱 AI를 스케일 중이고, 39%가 실험 중이며, 동시에 74%가 inaccuracy(부정확성), 72%가 cybersecurity(보안)를 가장 큰 리스크로 꼽는다고 발표했다.

이 세 데이터를 묶으면 결론은 단순하다. 한국 기업의 인사·재무·법무 부서는 향후 12개월 안에 "에이전트 도입 가이드라인" 그 다음 단계, 즉 "에이전트 운영 매뉴얼·KPI·인시던트 대응 절차"를 갖춰야 한다. Spark·Antigravity·Managed Agents가 한꺼번에 풀린 지금, 사용자가 IT 부서를 거치지 않고 에이전트를 띄울 수 있는 길이 열렸다. HBR은 이를 "agent sprawl"이라 부른다.

### 3-2. 산업 차원 — Agent Stack 표준 전쟁이 본격 시작됐다

**[산업]** Google은 MCP(Model Context Protocol, Anthropic 제안)·A2A(Agent-to-Agent)·AP2(Agent Payments Protocol) 세 개의 개방형 프로토콜을 동시에 밀고 있다. MCP는 도구 연결, A2A는 에이전트 간 통신, AP2는 결제다. Gartner는 2025년 8월 "2026년 말까지 엔터프라이즈 앱의 40%가 task-specific AI 에이전트를 탑재할 것"이라 예측했고, 베스트 케이스로 "2035년 agentic AI가 전체 엔터프라이즈 SW 매출의 30%인 $450B를 점할 것"이라 전망했다.

**[산업]** Amazon·Meta·Microsoft·Salesforce·Stripe가 UCP(Universal Commerce Protocol) Tech Council에 합류했다. Google이 AP2를 FIDO Alliance에 기증한 이유는 명백하다. 단일 회사가 결제 표준을 소유하면 채택이 안 된다. 그래서 표준 자체를 공개하고, 그 위의 implementation(구현)에서 경쟁한다. **[산업]** 한편 Gartner는 같은 2025년 6월 "2027년까지 agentic AI 프로젝트의 40% 이상이 비용·불분명한 가치·리스크 통제 실패로 취소될 것"이라는 경고도 함께 내놨다.

**[산업]** 한국 기업이 묻어야 할 질문은 "어느 표준에 베팅할 것인가"가 아니라 "MCP·A2A·AP2 세 표준에 동시에 노출돼도 운영이 가능한 아키텍처인가"다. Bain & Company는 이를 "control plane을 누가 소유하는가의 문제"라 정의했다.

### 3-3. 패러다임 차원 — Search·Browser·OS의 경계가 무너진다

**[패러다임]** Google이 25년 만에 Search 박스를 재설계했다는 발표는 단순한 UI 개편이 아니다. AI Mode가 Gemini 3.5 Flash를 기본 모델로 글로벌 확대됐고, Search 안에서 정보 에이전트(information agent)를 24/7 백그라운드로 돌릴 수 있게 됐다. **[패러다임]** Chrome은 SynthID·C2PA를 렌더링 계층에서 검증한다. **[패러다임]** Android XR은 OS 레이어에서 Gemini를 호출한다.

세 변화를 합치면 한 가지 그림이 보인다. Google이 보유한 Search(웹 인덱스), Chrome(브라우저), Android(OS)라는 세 표면이 모두 "Gemini가 행동하는 환경"으로 통합된다. 이는 Microsoft가 Copilot으로 Windows·Edge·Office를 묶은 것과 같은 통합이지만, Google의 표면은 사용자 도달 범위가 다르다. Stanford HAI 2026 AI Index가 보고한 "OSWorld 벤치마크가 12% → 66.3%로 상승, 인간 대비 6%p 격차"라는 데이터가 이 변화의 기술적 토대다. 컴퓨터 작업을 자동화할 수 있는 능력이 production-ready 수준에 도달했다는 의미다.

### 3-4. Founder Quote

키노트의 단일 인용으로 이번 발표의 정체성을 응축할 수 있다.

> "Omni는 입력을 단순히 이어 붙이는 것이 아니다. 입력들 사이에서 추론하고 일관된 결과물을 만들어낸다. 이것이 우리가 world model이라 부르는 이유다."
>
> — Demis Hassabis, Google DeepMind CEO, Google I/O 2026 키노트 (출처: 9to5Google Live Blog, Decrypt 인용)

**왜 진짜 중요한가.** Hassabis가 "world model"을 정식 명명한 것은 Google이 멀티모달을 "여러 입력의 처리"에서 "물리·인과 추론 위에서의 생성"으로 재정의했음을 뜻한다. 한국의 마케팅·콘텐츠 기업은 단순 텍스트-비디오 변환 도구로 Gemini Omni를 인식해서는 안 된다. 이것은 광고·교육·시뮬레이션·로보틱스가 같은 모델 위에서 작동하기 시작했음을 가리킨다. 다음 섹션은 이 변화가 12개월·2~3년·5년+ 지평에서 무엇을 의미하는지 정리한다.

## 4. 향후 전망 — 12개월·2~3년·5년+ 지평에서 한국 기업이 지금 잡아야 할 것

이 섹션은 "지금 무엇을 시작하고 무엇을 보류해야 하는가"에 답한다.

### 4-1. Three Horizons — H1·H2·H3 전망

**H1 (즉시 ~ 12개월)**

Spark가 미국에서 시작해 글로벌로 확장된다. Universal Cart가 Search·Gemini 앱에서 일반 사용자에게 도달한다. Gemini 3.5 Flash가 사실상의 기본 모델이 돼, OpenAI GPT-4.1 mini·Anthropic Claude Haiku 3.5와 토큰 단가 경쟁이 격화된다. 한국에서는 네이버·카카오의 자체 LLM 라인업이 가격 압력을 받는다. SynthID·C2PA 라벨링이 Chrome에서 가시화된다.

**H2 (2~3년)**

Android XR 안경이 audio·display 두 폼팩터로 확산된다. Apple Vision Pro 후속과 정면 경쟁한다. Agent Gateway가 엔터프라이즈 거버넌스 표준으로 자리잡는다. Gartner 예측대로 엔터프라이즈 앱의 40%가 task-specific 에이전트를 탑재한다. AP2 위에서 agentic commerce가 본격화돼, McKinsey가 추정한 $5T 시장의 초기 형성이 시작된다.

**H3 (5년+)**

TPU 9·10세대와 Nvidia Blackwell·Rubin 후속이 서로 다른 시장 세그먼트(학습 vs 추론, 클라우드 vs 엣지)를 점유한다. world model이 광고·교육·로보틱스 시뮬레이션·자율주행으로 전이된다. agentic AI가 전체 엔터프라이즈 SW 매출의 30% 수준에 근접한다(Gartner 베스트 케이스). 한국 산업이 "한국형 에이전트 표준"을 가질지, MCP·A2A·AP2에 통합될지가 결정된다.

### 4-2. 리스크와 대응

| 리스크 | 심각도 | 대응 |
|---|---|---|
| Agent sprawl — 통제되지 않는 에이전트 난립 | 높음 | Agent Gateway·DLP 도입, 에이전트 카탈로그 의무화 |
| Vendor lock-in — Google 스택 전면 의존 | 중간 | MCP/A2A/AP2 표준 우선 채택, 멀티 클라우드 전략 |
| 보안·자격증명 노출 | 높음 | 격리된 ephemeral VM, Agent Gateway에서의 자격증명 vault화 |
| 부정확성·환각 | 높음 | 인간 승인 경계(human-in-the-loop) 명시, KPI에 정확도 지표 추가 |
| Agentic AI 프로젝트 취소 (Gartner 40%+ 경고) | 중간 | 작게 시작, 6주 단위 ROI 검증, 비용 가시화 |
| 콘텐츠 출처 미라벨링 → 신뢰 손상 | 중간 | SynthID·C2PA 워크플로우 즉시 도입 |

### 4-3. Action Tiers — Now / Next / Later

**Now (다음 2주)**

마케터·PM은 자사 LLM 호출 워크로드 중 Pro/Sonnet 등급에 머물러 있는 작업을 식별하고, Flash·Haiku급으로 마이그레이션 가능한 비중을 측정한다. 비용 절감 가설을 1주일 안에 수치로 제시한다.

비전공 임원은 사내에 "Agent Manager"라는 신규 역할 정의 초안을 IT·인사 부서에 요청한다. Salesforce·HBR 사례를 직접 인용해 R&R·KPI 템플릿을 만든다.

콘텐츠·홍보 부서는 SynthID·C2PA 라벨링 워크플로우의 현 상태를 점검하고, AI 생성 콘텐츠 비중과 라벨링 갭을 파악한다.

**Next (3~6개월)**

PM은 Managed Agents API로 사내 1개 워크플로우(예: 영업 리드 자동 분류, 마케팅 자료 자동 큐레이션)를 PoC로 구축한다. Gemini 3.5 Flash + MCP 30+ 서드파티 중 자사 필수 SaaS(Slack·Notion·Salesforce 등) 통합 가능 여부를 확인한다.

기획팀은 Universal Cart·AP2가 자사 e커머스 채널에 미칠 영향을 시나리오로 작성한다. "에이전트가 우리 상품을 카트에 담는가"의 데이터 표준(상품 메타데이터·재고·가격) 정합성을 점검한다.

R&D·이노베이션 팀은 Android XR 안경 출시(가을)에 맞춰 자사 앱·서비스의 안경 인터페이스 적합성을 평가한다. "음성 한 줄로 호출되는 기능"이 무엇인지 우선순위를 매긴다.

**Later (6~18개월)**

CIO·CISO는 Agent Gateway 패턴(또는 동등한 통제점)을 사내 보안 아키텍처에 반영한다. DLP·자격증명·감사로그가 단일 게이트웨이를 통과하는 구조를 설계한다.

CMO·CTO는 멀티 에이전트 오케스트레이션의 거버넌스 모델을 정한다. 사내 에이전트 카탈로그·라이프사이클 관리·은퇴(retirement) 기준을 문서화한다.

CEO·이사회는 2027년 예산 사이클에서 "에이전트 인프라"를 별도 회계 항목으로 분리할지 결정한다. Bain의 "agentic enterprise control plane" 프레임을 의사결정 도구로 검토한다.

### 4-4. CTA — 실무자별 단일 액션

- 마케터: 이번 주 Gemini 3.5 Flash + Universal Cart 시나리오를 자사 캠페인에 적용했을 때의 매출·전환 영향을 1페이지로 정리한다.
- PM: 다음 스프린트에 Managed Agents API PoC 1건을 백로그에 등록한다.
- 비전공 임원: Agent Manager 역할 정의서 v0.1을 2주 안에 작성한다.
- CIO·CISO: Agent Gateway 도입 검토를 30일 내 의사결정 항목으로 올린다.

### 4-5. 회고 — 이 리포트가 빗나갈 수 있는 지점

이 리포트는 Google이 발표한 100건이 시장에서 채택되는 것을 전제로 한다. 그러나 (a) Gartner가 경고한 "agentic AI 프로젝트 40%+ 취소" 시나리오가 현실화되면 본 리포트의 H1·H2 예측은 보수적으로 재조정돼야 한다. (b) MCP·A2A·AP2 중 하나가 사실상 폐기되거나 OpenAI·Microsoft·Amazon이 경쟁 표준을 강제하면, "표준 전쟁의 종결" 메시지는 다시 열린 전쟁으로 돌아간다. (c) Android XR 안경의 소비자 채택이 Apple Vision Pro 초기 곡선처럼 정체되면 H2의 폼팩터 가설은 늦춰진다. (d) 미·중 칩 규제·EU AI Act 2단계가 본격화되면 글로벌 롤아웃 일정이 6~12개월 밀린다. 본 리포트는 발표 5일차 시점의 분석이며, 90일 후 재검토가 필요하다.

---

## Appendix A. Glossary (약어 사전)

- **AI Studio**: Google이 제공하는 LLM 프로토타이핑·앱 개발 통합 환경
- **ADK 2.0 (Agent Development Kit 2.0)**: Google이 발표한 에이전트 개발 표준 라이브러리
- **AP2 (Agent Payments Protocol)**: Google이 제안한 에이전트 결제 표준, FIDO Alliance에 기증
- **A2A (Agent-to-Agent)**: 에이전트 간 통신을 위한 개방형 프로토콜
- **Agent Gateway**: 에이전트의 모든 트래픽이 통과하는 네트워크 강제점 (보안·감사용)
- **C2PA (Coalition for Content Provenance and Authenticity)**: 콘텐츠 출처·진위 표준 컨소시엄과 그 사양
- **CapEx (Capital Expenditure)**: 자본적 지출, 인프라 투자 규모
- **DLP (Data Loss Prevention)**: 데이터 유출 방지 기술·정책
- **MCP (Model Context Protocol)**: Anthropic이 제안한 LLM-도구 연결 표준
- **OSWorld**: 운영체제 위 실제 컴퓨터 작업을 측정하는 에이전트 벤치마크
- **RPO (Remaining Performance Obligations)**: 잔여 이행 의무, 클라우드 계약 미실현 매출 잔액
- **SynthID**: Google이 개발한 픽셀·오디오 워터마크 기술
- **SWE-Bench**: 실제 GitHub 이슈 기반 코딩 능력 벤치마크
- **TCO (Total Cost of Ownership)**: 총 소유 비용
- **TPU (Tensor Processing Unit)**: Google 자체 설계 AI 가속기
- **UCP (Universal Commerce Protocol)**: 에이전트 간 커머스 통신 표준
- **Universal Cart**: Search·Gemini·YouTube·Gmail을 가로지르는 단일 쇼핑 카트

## Appendix B. 카테고리별 발표 상세 (100선 중 핵심 32선)

**가격·인프라 (6선)**
1. Gemini 3.5 Flash 출시 ($1.50/$9.00/M tokens)
2. Google AI Ultra $100 진입가 신설, 기존 $250 → $200
3. TPU 8t (학습용) 발표 (3× compute, 2× perf/W vs Ironwood)
4. TPU 8i (추론용) 발표 (1,152 chips/pod, 3× SRAM)
5. 2026 CapEx $180~190B 가이던스
6. Anthropic-Google 다년 TPU 계약 (~$52B 규모)

**에이전트 (9선)**
7. Gemini Spark (24/7 personal agent)
8. Antigravity 2.0 desktop app
9. Managed Agents API
10. Agent Gateway (네트워크 강제점)
11. ADK 2.0 (Agent Development Kit)
12. MCP 30+ 서드파티 통합 (Uber·OpenTable·Lyft·Zillow·Instacart 등)
13. AP2 v0.2 (Human Not Present payments)
14. AP2 FIDO Alliance 기증
15. Symantec DLP × Agent Gateway 통합

**콘텐츠 표준 (4선)**
16. SynthID Chrome 통합
17. C2PA Google Search 검증
18. Gemini·Lens·Circle to Search 라벨링
19. OpenAI·NVIDIA·ElevenLabs·Kakao 채택 동조

**Android·검색·자동화 (7선)**
20. Android XR audio glasses (가을 출시)
21. Android XR display glasses (후속)
22. Samsung·Gentle Monster·Warby Parker 파트너십
23. AI Mode Search 글로벌 확대 (Flash 기본 모델)
24. Search agents (24/7 정보 에이전트)
25. Universal Cart (Search·Gemini·YouTube·Gmail)
26. Gmail Live, Docs Live, Keep Live (음성 인터페이스)

**멀티모달 미디어 (4선)**
27. Gemini Omni (world model)
28. Gemini Omni Flash (10s clips, YouTube Shorts)
29. Veo·Nano Banana·Genie 통합
30. Stitch Design Tool

**개발자 (2선)**
31. Android 네이티브 Kotlin vibe coding (AI Studio)
32. Cloud Run 원클릭 배포, Firebase 통합

## Appendix C. 출처 목록

**Tier 0 (1차·권위 기관)**
- [100 things we announced at Google I/O 2026](https://blog.google/innovation-and-ai/technology/ai/google-io-2026-all-our-announcements/) — Google
- [Google I/O 2026: Sundar Pichai's opening keynote](https://blog.google/innovation-and-ai/sundar-pichai-io-2026/) — Google
- [I/O 2026 developer highlights](https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/) — Google
- [Innovations from Google I/O 26 on Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/innovations-from-google-io-26-on-google-cloud) — Google Cloud
- [Intelligent eyewear with Gemini is coming this fall](https://blog.google/products-and-platforms/platforms/android/android-xr-io-2026/) — Google
- [Google Shopping introduces Universal Cart](https://blog.google/products-and-platforms/products/shopping/google-shopping-cart/) — Google
- [Making it easier to understand how content was created and edited](https://blog.google/innovation-and-ai/products/identifying-ai-generated-media-online/) — Google
- [Announcing Agent Payments Protocol (AP2)](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol) — Google Cloud
- [Gemini 3.5 Flash Model Card](https://deepmind.google/models/model-cards/gemini-3-5-flash/) — Google DeepMind
- [Advancing content provenance for a safer, more transparent AI ecosystem](https://openai.com/index/advancing-content-provenance/) — OpenAI
- [Gartner Predicts 40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) — Gartner
- [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) — Gartner
- [State of AI trust in 2026: Shifting to the agentic era](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era) — McKinsey
- [The 2026 AI Index Report](https://hai.stanford.edu/ai-index/2026-ai-index-report) — Stanford HAI
- [Beware the Agentic Convergence Trap](https://hbr.org/2026/05/beware-the-agentic-convergence-trap) — HBR
- [To Scale AI Agents Successfully, Think of Them Like Team Members](https://hbr.org/2026/03/to-scale-ai-agents-successfully-think-of-them-like-team-members) — HBR
- [To Thrive in the AI Era, Companies Need Agent Managers](https://hbr.org/2026/02/to-thrive-in-the-ai-era-companies-need-agent-managers) — HBR
- [Google Cloud Next 2026: The Agentic Enterprise Control Plane Comes into View](https://www.bain.com/insights/google_cloud_next_2026_the_agentic_enterprise_control_plane_comes_into_view/) — Bain & Company
- [Google's agent payments protocol (AP2)](https://www.everestgrp.com/googles-agent-payments-protocol-ap2-a-new-chapter-in-agentic-commerce-blog/) — Everest Group
- [AI 에이전트 개발 동향 및 국내 경쟁력 분석](https://eiec.kdi.re.kr/policy/domesticView.do?ac=0000193894) — KDI 한국개발연구원

![[핵심 내용] We're introducing new tools to take your ideas from a prompt to a production-ready application, including updates to Google Antigravity, an enhance...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260524/20260524_marketing_key_content_01.webp)
*[핵심 내용] We're introducing new tools to take your ideas from a prompt to a production-ready application, including updates to Google Antigravity, an enhance...*
*출처: [Building the agentic future: Developer highlights from I/O 2026](https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/)*


![[아키텍처] The image shows a colorful abstract design with the Google I/O 2026 logo.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260524/20260524_marketing_architecture_01.webp)
*[아키텍처] The image shows a colorful abstract design with the Google I/O 2026 logo.*
*출처: [Making it easier to understand how content was created and edited](https://blog.google/innovation-and-ai/products/identifying-ai-generated-media-online/)*


**Tier 1~2 (테크 미디어·산업 분석)**
- [Google says Gemini 3.5 Flash can slash enterprise AI costs by more than $1 billion a year](https://venturebeat.com/technology/google-says-gemini-3-5-flash-can-slash-enterprise-ai-costs-by-more-than-1-billion-a-year) — VentureBeat
- [Google pushes agentic AI at I/O 2026 with Gemini Omni, Antigravity 2.0](https://cybernews.com/ai-news/google-io-2026-gemini-omni-antigravity-agentic-ai/) — Cybernews
- [Google introduces Gemini Spark, a 24/7 agentic assistant with Gmail integration](https://techcrunch.com/2026/05/19/google-introduces-gemini-spark-a-24-7-agentic-assistant-with-gmail-integration/) — TechCrunch
- [Everything Google announced at I/O 2026](https://9to5google.com/2026/05/19/google-io-2026-news/) — 9to5Google
- [Google I/O '26 Fills Out Enterprise Agent Stack with Managed Agents, ADK 2.0](https://virtualizationreview.com/articles/2026/05/19/google-io-26-fills-out-enterprise-agent-stack-with-managed-agents-adk-2,-d-,0.aspx) — Virtualization Review
- [Gemini 3.5 Flash: Google's Fastest Agentic Model](https://www.datacamp.com/blog/gemini-3-5-flash) — DataCamp
- [OpenAI and Google Align on C2PA and SynthID](https://c2paviewer.com/articles/openai-google-c2pa-synthid-2026) — C2PA Viewer
- [Google TPU 8t and 8i: 121 Exaflops, $21B Nvidia Challenge](https://tech-insider.org/google-tpu-8t-8i-broadcom-mediatek-nvidia-2026/) — Tech Insider
- [Google Unveils Gemini Omni — A Next-Gen AI Video Builder](https://decrypt.co/368393/google-unveils-gemini-omni-next-gen-ai-video-builder-simulate-world) — Decrypt
- [Stanford AI Index 2026: AI Agents Jump from 12% to 66% Task Success](https://arahi.ai/blog/stanford-ai-index-2026-ai-agents-task-success) — Arahi AI (Stanford 인용)

![[아키텍처] Google followed its Cloud Next '26 Gemini Enterprise Agent Platform rollout and its Antigravity CLI transition with a broader I/O 2026 agent-develo...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260524/20260524_marketing_architecture_02.webp)
*[아키텍처] Google followed its Cloud Next '26 Gemini Enterprise Agent Platform rollout and its Antigravity CLI transition with a broader I/O 2026 agent-develo...*
*출처: [Google I/O '26 Fills Out Enterprise Agent Stack with Managed Agents, ADK 2.0 -- Virtualization Review](https://virtualizationreview.com/articles/2026/05/19/google-io-26-fills-out-enterprise-agent-stack-with-managed-agents-adk-2,-d-,0.aspx)*

<!-- nav-start -->
---

← [이전 2026-05-24](<20260524-AI-심층분석-gemini-spark>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-05-26](<20260526-AI-심층분석-multi-agent-subagent>) →
<!-- nav-end -->
