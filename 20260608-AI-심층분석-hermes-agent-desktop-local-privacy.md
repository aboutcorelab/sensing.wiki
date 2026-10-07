# Hermes Agent Desktop — 내 컴퓨터에서 도는 AI 비서: 로컬·프라이버시 관점 심층 분석

*📅 2026-06-08 · 🔖 HermesAgent, HermesDesktop, NousResearch, 로컬AI, 프라이버시, 오픈소스, 데스크톱AI, AI에이전트*

---

## 1. Executive Summary — AI 비서가 검은 명령어 창을 벗어나 보통 사람 책상으로 내려왔다

Hermes Agent Desktop은 데이터를 클라우드로 보내지 않고 내 컴퓨터에서 도는 클릭형 AI 비서다.

**상황**: Nous Research가 2026년 6월 2일 자율 에이전트 Hermes Agent의 데스크톱 앱(v0.15.2)을 macOS·Windows·Linux 공개 프리뷰로 출시했다([The Decoder](https://the-decoder.com/nous-research-releases-hermes-desktop-an-open-source-ai-agent-for-every-platform/), [digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026)).
**판단**: 그동안 개발자 전용 터미널 도구였던 "스스로 일하는 AI"가 일반 사용자도 클릭만으로 쓰는 단계에 진입했고, 핵심 차별점은 화려한 기능보다 "내 데이터가 기기를 떠나지 않는다"는 프라이버시 약속이다.
**액션**: 민감 문서를 다루는 사람은 무료로 한 번 깔아 로컬 모델과 짝지어 시험하고, 마케터·PM은 "프라이버시"를 모호한 카피가 아니라 검증 가능한 구조(로컬 실행·코드 공개)로 증명하는 메시징을 준비하라.
**신뢰도**: 중간 — 확인한 핵심 출처 14개(공식 1차 Nous Research·GitHub, NVIDIA 공식, The Decoder·MarkTechPost 교차). 출시·기능은 1차 확인됐으나 "데이터가 안 나간다"는 약속은 사용 설정에 따라 달라지므로 §2-4에서 별도 검증한다.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (이전 대비) | 기준/출처 |
|------|------|---------------|----------|
| 데스크톱 출시 | 2026-06-02 공개 프리뷰 (v0.15.2, MIT) | CLI 단독 → GUI 추가 | [digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026) |
| GitHub 스타 | 약 180,000 | +40K (2026-05-13 140K → 5월 말) | [NVIDIA](https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/) |
| OpenRouter 일일 토큰 | 2,240억 (글로벌 1위) | OpenClaw 1,860억 추월 (2026-05-10) | [MarkTechPost](https://www.marktechpost.com/2026/05/10/openclaw-vs-hermes-agent-why-nous-researchs-self-improving-agent-now-leads-openrouters-global-rankings/) |
| 실행 백엔드 | 5종(로컬·Docker·SSH·Singularity·Modal) | 모델 락인 없음 | [digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026) |
| 연결 가능 모델 | 300+ (Nous Portal) + OpenAI 호환 엔드포인트·로컬 vLLM | 무료·유료 혼합 | [The Decoder](https://the-decoder.com/nous-research-releases-hermes-desktop-an-open-source-ai-agent-for-every-platform/) |
| 앱 비용 / 라이선스 | 무료 / MIT 오픈소스 | n/a | [GitHub](https://github.com/nousresearch/hermes-agent) |

**Top Takeaways**

- 데스크톱 앱은 터미널 없이 더블클릭으로 켜지고, macOS 12+·Windows 10·11 네이티브 설치 파일을 제공해 별도 리눅스 환경(WSL)이 필요 없다([digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026)).
- 오른쪽 미리보기 패널이 AI가 보는 웹페이지·파일·도구 출력을 실시간으로 보여줘, "AI가 무슨 일을 하는지 안 보인다"는 불안을 줄인다([MarkTechPost](https://www.marktechpost.com/2026/06/03/nous-research-releases-hermes-desktop-a-native-cross-platform-front-end-for-hermes-agent-v0-15-2-with-streaming-tool-output/)).
- Nous Research는 공식 페이지에서 "모든 데이터가 당신의 기기에 남고, 텔레메트리·추적·클라우드 종속이 없다"고 못 박는다([Nous Research](https://hermes-agent.nousresearch.com/desktop)).
- 다만 OpenAI 같은 클라우드 모델에 연결하면 그 대화는 외부로 나간다. "로컬 앱"과 "완전 로컬"은 다르며, 프라이버시는 결국 사용자가 고른 모델·백엔드에 달렸다(§2-4).
- 경쟁 자가 호스팅 에이전트 OpenClaw는 2026년 3월 나흘간 CVE 9건(최고 CVSS 9.9)을 겪은 반면, Hermes는 같은 시점 에이전트 고유 CVE 0건과 프롬프트 인젝션 방어를 내세운다([innFactory](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/)).

![Hermes가 NVIDIA RTX PC와 워크스테이션에서 도는 모습을 소개하는 화면](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260603/20260603_marketing_key_content_01.webp)
*(스스로 진화하는 Hermes 에이전트를 소개하는 NVIDIA 발표 화면, 출처: https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/)*

이 리포트가 답하는 질문은 셋이다. 이게 일반인에게 무엇을 바꾸나, "내 컴퓨터에서 돈다"는 약속은 어디까지 진짜인가, 그리고 마케터·실무자는 이 흐름에서 무엇을 해야 하나.

---

## 2. 핵심 내용 — "클릭으로 쓰는 로컬 AI"가 프라이버시 불안을 어떻게 건드리나

이 섹션은 차례로 답한다. 데스크톱 앱이 무엇을 바꿨나(정의·배경), 일상에서 누구에게 쓸모 있나(시나리오), "데이터가 안 나간다"는 어디까지 진짜인가(현실 체크), 경쟁 도구와 무엇이 다른가(비교).

### 2-1. 터미널을 치우자 진입장벽이 무너졌다

Hermes Agent Desktop은 같은 엔진에 보통 사람이 쓰는 그래픽 화면(GUI)만 새로 씌운 버전이다. 에이전트(agent)는 질문에 답만 하는 챗봇과 달리 일을 여러 단계로 쪼개 웹을 검색하고 파일을 열고 프로그램을 돌리는 AI다. 지금까지 이런 에이전트는 대부분 검은 명령어 창(터미널)에 키보드로 명령을 쳐야 하는 개발자용 도구였다.

데스크톱 앱은 그 진입장벽을 치웠다. macOS 12 이상과 Windows 10·11용 네이티브 설치 파일을 받아 더블클릭하면 끝이고, 윈도우에서 별도 리눅스 환경을 깔 필요도 없다([digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026)). 가장 눈에 띄는 변화는 오른쪽 미리보기 패널이다. AI가 지금 보는 웹페이지·파일·작업 결과가 실시간으로 흐르고, 응답도 한 글자씩 스트리밍된다([MarkTechPost](https://www.marktechpost.com/2026/06/03/nous-research-releases-hermes-desktop-a-native-cross-platform-front-end-for-hermes-agent-v0-15-2-with-streaming-tool-output/)).

운전에 비유하면, 기존 AI 도구가 목적지만 찍고 눈 감은 채 도착하는 택시라면 이 앱은 운전석 옆에서 길을 같이 보는 느낌이다. 텔레그램·디스코드·슬랙·왓츠앱·시그널·이메일·터미널 등 같은 비서를 메신저로도 부를 수 있어, 밖에서 보낸 지시를 집 컴퓨터의 비서가 처리한다([Nous Research](https://hermes-agent.nousresearch.com/desktop)).

**왜 진짜 중요한가**: 기능이 늘어서가 아니라 "쓸 수 있는 사람"이 늘었기 때문이다. [조직] 비전공 직원도 AI에게 일을 위임할 수 있게 된다. [산업] 로컬 에이전트 시장의 잠재 고객이 개발자에서 일반 사용자로 확장된다. [패러다임] AI 사용의 기본 인터페이스가 "클라우드 챗봇 한 칸"에서 "내 기기에서 일하는 비서"로 갈라지기 시작한다.

### 2-2. 민감 문서를 다루는 사람에게 가장 먼저 와닿는다

추상적 기능보다 일상 시나리오가 가치를 보여준다. 세 장면을 보자.

- **민감 문서를 다루는 직장인**: 계약서·인사 자료·미공개 기획안을 클라우드 챗봇에 붙여넣기 꺼려지는 사람이, 로컬 모델과 짝지은 Hermes Desktop에 문서를 던져 요약·교정·표 정리를 시킨다. 파일이 기기 밖으로 나가지 않는 설정이면 업로드 자체가 없다.
- **개인정보를 걱정하는 일반 사용자**: 가족 의료 기록 정리, 개인 가계부 분석처럼 남의 서버에 올리기 싫은 일을 맡긴다. 코드가 MIT로 공개돼 있어 무엇을 어떻게 처리하는지 들여다볼 수 있다는 점이 안심 요소다([GitHub](https://github.com/nousresearch/hermes-agent)).
- **비용을 아끼려는 사람**: Ollama·LM Studio·llama.cpp로 로컬 모델을 띄우면 토큰 과금 없이 비용 $0, 오프라인에서도 동작한다([NVIDIA](https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/)). 어려운 작업만 클라우드 모델로 넘기는 혼합 운용도 가능하다.

**왜 진짜 중요한가**: [조직] "AI 쓰지 마라"는 보안 정책과 "AI 써서 빨라져라"는 생산성 요구 사이의 충돌을 로컬 실행이 부분적으로 푼다. [산업] 프라이버시가 기능 목록의 한 줄이 아니라 구매 결정의 1순위가 되는 고객층이 또렷해진다.

### 2-3. 쓸수록 똑똑해지지만, 그 투명성은 아직 숙제다

Hermes의 간판 기능은 자기 개선이다. 도구를 여러 번 써야 하는 작업을 끝내면 그 과정을 스스로 되짚어 "다음에 또 쓸 방법"을 기억 파일로 저장하고, Curator라는 백그라운드 기능이 주기적으로 쓸모없어진 기억을 정리한다([Nous Research](https://hermes-agent.nousresearch.com/)). NVIDIA도 이 자기 진화 스킬을 Hermes의 4대 차별 요소 중 하나로 공식 검증했다([NVIDIA](https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/)).

![Hermes Agent의 자기개선 루프와 계층형 메모리 구조 도식](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260603/20260603_marketing_architecture_02.webp)
*(Hermes Agent의 자기개선 루프·계층형 메모리·예약 실행 구조, 출처: https://www.turingpost.com/p/hermes)*

다만 프라이버시 관점에서 보면 "AI가 내 작업을 기억 파일로 저장한다"는 말은 곧 "내 행동 패턴이 기기 어딘가에 쌓인다"는 뜻이기도 하다. 그 메모리가 어디에 저장되고 어떻게 지워지는지의 투명성, 그리고 자기 학습이 시간이 지나며 정말 우상향하는지를 길게 보여주는 데이터는 아직 부족하다([digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026)). 신기능인 만큼 며칠이 아니라 몇 주 곁에 두고 지켜보는 게 맞다.

### 2-4. 현실 체크 — "로컬 앱"과 "완전 로컬"은 다르다

이 리포트에서 가장 중요한 한 문장이다. 데스크톱 앱이라고 자동으로 안전하지 않다.

Nous Research는 공식 페이지에서 "모든 데이터가 기기에 남고 텔레메트리·추적·클라우드 종속이 없다"고 명시한다([Nous Research](https://hermes-agent.nousresearch.com/desktop)). 이는 앱 자체의 설계 약속으로, 로컬 모델·로컬 백엔드로 돌릴 때 성립한다. 그러나 같은 앱이 Nous Portal·OpenAI·OpenRouter 같은 클라우드 엔드포인트에도 연결되며, 클라우드 모델을 고르면 그 대화 내용은 해당 회사 서버로 나간다([The Decoder](https://the-decoder.com/nous-research-releases-hermes-desktop-an-open-source-ai-agent-for-every-platform/)). 즉 프라이버시 수준은 앱이 아니라 사용자가 고른 모델·백엔드 조합이 결정한다.

| 구분 | 완전 로컬 운용 (로컬 모델+로컬 백엔드) | 클라우드 모델 연결 운용 |
|------|------|------|
| 데이터 위치 | 기기 안에 머묾 | 모델 제공사 서버로 전송 |
| 비용 | $0 (전기·하드웨어 제외) | 토큰 과금 발생 가능 |
| 오프라인 | 가능 | 불가 |
| 성능 | 하드웨어·로컬 모델 품질에 좌우 | 최상위 추론 모델 사용 가능 |
| 안심 포인트 | 업로드 자체가 없음 | 약관·보존정책에 의존 |

추가로 챙길 현실은 셋이다. 첫째, 로컬에서 풀스피드로 돌리려면 좋은 그래픽카드가 권장되며 일반 사무용 PC에서는 버겁다([NVIDIA](https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/)). 둘째, 직접 돌리는 만큼 설정과 보안을 스스로 챙겨야 한다. 셋째, 지금은 정식 출시 전 공개 프리뷰라 안정성이 완벽하지 않다([digitalapplied](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026)).

**왜 진짜 중요한가**: [조직] "로컬이니까 무조건 안전" 식 오해가 오히려 보안 사고를 부른다 — 운용 가이드가 메시징보다 먼저다. [패러다임] 프라이버시는 켜고 끄는 스위치가 아니라 모델·백엔드 선택마다 달라지는 스펙트럼이라는 인식이 자리 잡아야 한다.

### 2-5. 경쟁·대안 비교 — 편의·프라이버시·자율성의 삼각 트레이드오프

같은 "내 컴퓨터 AI" 범주 안에서도 도구마다 무게중심이 다르다.

| 도구 | 정체 | 프라이버시 | 편의성(비전공자) | 자율 실행(일까지 처리) |
|------|------|-----------|-----------------|----------------------|
| Hermes Agent Desktop | 자가 호스팅 자율 에이전트 + GUI | 로컬 시 높음(설정 의존) | 중상(클릭형, 단 프리뷰) | 높음(웹·파일·서브에이전트) |
| OpenClaw | 게이트웨이형 자가 호스팅 에이전트 | 로컬 시 높음(보안 이력 주의) | 중 | 높음 |
| LM Studio / Jan | 로컬 LLM 실행 GUI 앱 | 높음(순수 로컬) | 높음 | 낮음(주로 대화) |
| ChatGPT·Claude 데스크톱 | 클라우드 모델 클라이언트 | 낮음(서버 전송·보존) | 매우 높음 | 중(에이전트 기능 확대 중) |

핵심 구도는 이렇다. LM Studio·Jan은 순수 로컬 대화에 강하지만 "일까지 대신 처리"하는 자율성은 약하다([NextPj](https://nextpj.net/blog/run-private-ai-locally-2026-guide)). 클라우드 ChatGPT·Claude는 편의성과 추론 품질이 최상이지만 프롬프트가 데이터센터로 가고 무료·플러스 등급은 30일 보관·학습 활용 가능성이 따른다([freeacademy](https://freeacademy.ai/blog/local-llms-vs-cloud-llms-ollama-privacy-comparison-2026)). Hermes Desktop은 "자율 실행 + 로컬 프라이버시"를 한 앱에서 노린다는 점이 차별점이지만, 그 대가로 설정 부담과 하드웨어 요구를 짊어진다.

대표적 경쟁자 OpenClaw와의 보안 대비는 시사적이다. OpenClaw는 2026년 3월 나흘 동안 CVE 9건(한 건은 CVSS 9.9)을 기록했고 스킬 마켓 ClawHub 초기 스캔에서 약 12%(2,857건 중 341건)가 악성으로 분류됐다. 반면 Hermes는 같은 시점 에이전트 고유 CVE 0건, 컨테이너 강화(읽기 전용 루트 파일시스템·리눅스 권한 축소)·서브에이전트 네임스페이스 격리·프롬프트 인젝션 방어를 내세운다([innFactory](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/), [Lushbinary](https://lushbinary.com/blog/best-self-hosted-ai-agents-hermes-openclaw-ironclaw-compared/)). 자가 호스팅 에이전트에서 "프라이버시"는 데이터 위치만이 아니라 공급망 보안까지 포함한다는 신호다.

**왜 진짜 중요한가**: [산업] 로컬 AI 시장이 "대화형 앱(LM Studio·Jan)"과 "자율 에이전트(Hermes·OpenClaw)" 두 갈래로 갈리며, 후자는 편의성을 얻는 대신 보안 표면적이 넓어진다. [조직] 도구 선택 기준이 "기능이 많은가"에서 "내 위험 허용도와 하드웨어에 맞는가"로 이동한다.

![Hermes Agent — 쓸수록 함께 자라는 에이전트 소개 화면](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260603/20260603_marketing_person_02.webp)
*(Hermes Agent — 쓸수록 함께 자라는 에이전트, 출처: https://hermes-agent.nousresearch.com/)*

---

## 3. 인사이트 — 프라이버시는 기능이 아니라 신뢰의 언어가 된다

이 흐름이 일반 사용자와 그들을 공략하는 마케터·PM에게 무엇을 뜻하는지 세 계층으로 본다.

### 3-1. [조직] "안 쓴다"와 "마음껏 쓴다" 사이의 제3지대가 열렸다 (Tier 0 — 즉시 체감)

지금까지 민감 정보를 다루는 개인·팀의 선택지는 둘이었다. AI를 포기하거나, 위험을 감수하고 클라우드에 올리거나. 로컬 자율 에이전트는 "자율 실행은 누리되 데이터는 기기에 둔다"는 제3지대를 만든다. 이건 추상적 보안 담론이 아니라, 계약서를 요약시킬지 말지 망설이던 한 사람의 일상 결정을 바꾸는 수준의 변화다([Nous Research](https://hermes-agent.nousresearch.com/desktop)).

> "The agent that grows with you." — Nous Research, Hermes Agent 공식 태그라인([GitHub](https://github.com/nousresearch/hermes-agent))

### 3-2. [산업] 마케팅의 무게중심이 "더 똑똑함"에서 "더 안심됨"으로 이동한다 (Tier 1 — 분기별 흐름)

클라우드 AI의 성능 경쟁이 상향 평준화되면서, 차별화 축이 "얼마나 똑똑한가"에서 "내 데이터를 어떻게 다루는가"로 옮겨간다. Hermes Desktop이 화려한 벤치마크 대신 "데이터가 안 나간다"를 전면에 건 것은 이 전환의 신호다. 마케터에게 시사점은 분명하다. 프라이버시를 모호한 형용사("안전한 AI")로 포장하지 않고 검증 가능한 구조(로컬 실행·오픈소스·텔레메트리 없음)로 번역해 보여줄 때만 신뢰가 산다([freeacademy](https://freeacademy.ai/blog/local-llms-vs-cloud-llms-ollama-privacy-comparison-2026)).

### 3-3. [패러다임] "AI를 빌려 쓴다"에서 "AI를 소유한다"로의 정서 변화 (Tier 2 — 구조적 전환)

클라우드 구독이 기본값이던 시대에 "무료·오픈소스로 내 기기에서 도는 비서"는 소유의 감각을 되살린다. 18만 스타를 3개월여 만에 모으고 OpenRouter 1위에 오른 흐름은 단순 기능 인기가 아니라, AI를 남의 서버에서 빌리는 것이 아니라 내 것으로 두고 싶다는 정서적 수요의 표출에 가깝다([explainx](https://explainx.ai/blog/hermes-agent-openrouter-number-one-ranking-nous-research-2026)). 다만 이 정서가 "로컬이면 무조건 안전"이라는 과신으로 굳으면 오히려 독이 된다. 다음 국면의 과제는 소유의 자유와 거기 따라붙는 책임(설정·보안)을 함께 가르치는 일이다.

---

## 4. 향후 전망 — 편의가 따라잡으면 대중화, 아니면 다시 마니아 도구

### 단기·중기·장기 시나리오 (Three Horizons)

- **단기(즉시~3개월)**: 공개 프리뷰 안정화가 관건이다. 설치·설정 마찰이 줄면 비전공 사용자의 첫 유입이 늘지만, 프리뷰 단계 버그가 첫인상을 깎을 위험도 크다.
- **중기(3~12개월)**: 로컬 모델 품질과 소형화(예: NVIDIA가 제시한 Qwen 3.6 35B가 이전 120B급 성능을 약 20GB로 구현 — [검증: 중간])가 일반 PC에서 쓸 만한 수준에 닿느냐가 대중화의 분수령이다([NVIDIA](https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/)).
- **장기(1년+)**: "프라이버시 우선 로컬 에이전트"가 별도 카테고리로 자리 잡을지, 아니면 클라우드 진영이 온디바이스 옵션을 흡수하며 다시 통합될지가 갈린다.

### 리스크와 대응

- **리스크: 하드웨어 장벽** → 대응: 혼합 운용(중요 작업만 로컬, 나머지는 클라우드) 가이드를 표준화한다.
- **리스크: "로컬=안전" 과신** → 대응: 모델·백엔드별 데이터 흐름을 명시하는 투명한 설정 UX와 사용자 교육.
- **리스크: 프리뷰 불안정** → 대응: 정식 출시 전까지는 비핵심 업무부터 시범 적용한다.

### 권장 액션 (Action Tiers)

| 시점 | 일반 사용자 | 마케터·PM |
|------|-------------|-----------|
| 즉시(Now) | 무료로 설치해 로컬 모델과 짝지어 민감하지 않은 작업부터 시험 | "프라이버시"를 검증 가능한 구조(로컬·오픈소스·텔레메트리 없음)로 번역한 메시지 초안 |
| 다음(Next) | 자주 쓰는 작업 1~2개를 로컬 운용으로 굳히고 메모리 저장 위치 확인 | 타깃을 "민감 문서 직장인·프라이버시 우려 개인"으로 좁혀 시나리오 기반 콘텐츠 제작 |
| 이후(Later) | 정식 출시 후 클라우드 혼합 운용으로 활용 범위 확장 | 로컬 vs 클라우드 트레이드오프를 정직하게 비교하는 신뢰형 포지셔닝 구축 |

### 예측과 기각 조건 (Predictions Calibration)

- **예측**: 2026년 12월까지 Hermes Desktop이 정식(stable) 버전으로 전환된다. **기각 조건**: 2026년 말까지 여전히 "프리뷰" 라벨이 유지되면 기각.
- **예측**: 향후 6개월 내 LM Studio·Jan 등 순수 로컬 도구도 자율 에이전트 기능을 강화해 경계가 흐려진다. **기각 조건**: 6개월간 해당 도구들이 대화형에 머무르면 기각.

### CTA

민감 정보를 자주 다루거나 AI가 실제로 일하는 모습을 직접 보고 싶다면 무료 프리뷰를 로컬 모델과 함께 한 번 시험해 볼 만하다. 단, "내 컴퓨터 앱"이라는 사실만으로 안심하지 말고, 어떤 모델·백엔드를 쓰는지에 따라 데이터가 어디로 가는지를 먼저 확인하라.

### 회고 — 지난 분석 대비 무엇이 달라졌나

이전 Hermes 분석(2026-04·05)이 프레임워크의 성장·성능에 초점을 뒀다면, 이번 6월 데스크톱 출시는 무게중심을 "성능"에서 "접근성과 프라이버시"로 옮겼다. 6월 3일 일반 소개 시점에 비해, 본 분석은 "로컬 앱 ≠ 완전 로컬"이라는 현실 체크와 OpenClaw 대비 보안 우위를 추가로 검증했다. 다음 점검 시점에는 정식 출시 여부와 자기 학습 메모리의 투명성 개선을 확인한다.

---

## 용어 풀이 (Glossary)

- **에이전트(Agent)**: 질문에 답만 하는 챗봇과 달리, 일을 여러 단계로 쪼개 웹 검색·파일 처리·프로그램 실행까지 스스로 하는 AI.
- **로컬 실행(Local)**: AI 모델을 남의 서버가 아니라 내 컴퓨터에서 직접 돌리는 방식. 데이터가 기기를 떠나지 않을 수 있다.
- **로컬 LLM 런타임(Ollama·LM Studio·llama.cpp)**: 내 컴퓨터에 AI 모델을 띄워주는 프로그램.
- **텔레메트리(Telemetry)**: 앱이 사용 기록을 만든 회사로 몰래 보내는 것. "텔레메트리 없음"은 그런 전송이 없다는 뜻.
- **백엔드(Backend)**: 에이전트가 실제 작업을 돌리는 실행 환경(로컬·Docker·SSH 등). 무엇을 고르냐에 따라 격리·보안 수준이 달라진다.
- **공개 프리뷰(Public Preview)**: 정식 출시 전 누구나 미리 써보는 단계. 기능은 쓸 수 있지만 안정성은 완성 전.
- **MIT 라이선스**: 누구나 무료로 쓰고 코드를 들여다보며 고칠 수 있는 오픈소스 라이선스.
- **CVE**: 공개된 보안 취약점에 붙는 공식 식별 번호. 수가 많고 점수(CVSS)가 높을수록 위험.

---

## 참고 자료

1. [Hermes Desktop 공식 페이지 (Nous Research)](https://hermes-agent.nousresearch.com/desktop)
2. [Hermes Agent — The Agent That Grows With You (Nous Research 공식)](https://hermes-agent.nousresearch.com/)
3. [GitHub — NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)
4. [Nous Research releases Hermes Desktop, an open-source AI agent for every platform (The Decoder)](https://the-decoder.com/nous-research-releases-hermes-desktop-an-open-source-ai-agent-for-every-platform/)
5. [Nous Research Releases Hermes Desktop, a Native Cross-Platform Front-End for Hermes Agent v0.15.2 (MarkTechPost)](https://www.marktechpost.com/2026/06/03/nous-research-releases-hermes-desktop-a-native-cross-platform-front-end-for-hermes-agent-v0-15-2-with-streaming-tool-output/)
6. [Hermes Desktop v0.15.2: Open Agent Gets a Native UI (Digital Applied)](https://www.digitalapplied.com/blog/hermes-desktop-v0-15-2-nous-research-open-source-agent-2026)
7. [Hermes Unlocks Self-Improving AI Agents, Powered by NVIDIA RTX PCs and DGX Spark (NVIDIA)](https://blogs.nvidia.com/blog/rtx-ai-garage-hermes-agent-dgx-spark/)
8. [Hermes Agent Hits #1 on OpenRouter Global Rankings (explainx)](https://explainx.ai/blog/hermes-agent-openrouter-number-one-ranking-nous-research-2026)
9. [OpenClaw vs. Hermes Agent: An Honest Comparison (innFactory)](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/)
10. [Best Self-Hosted AI Agents 2026: Hermes·OpenClaw·Ironclaw Compared (Lushbinary)](https://lushbinary.com/blog/best-self-hosted-ai-agents-hermes-openclaw-ironclaw-compared/)
11. [Local LLMs vs Cloud LLMs in 2026: Privacy, Speed & Cost Compared (freeacademy)](https://freeacademy.ai/blog/local-llms-vs-cloud-llms-ollama-privacy-comparison-2026)
12. [Run Private AI Locally 2026 — Ollama vs LM Studio vs Jan (NextPj)](https://nextpj.net/blog/run-private-ai-locally-2026-guide)
13. [Nous Research Ships Hermes Desktop Across Mac, Windows, Linux (AI Weekly)](https://aiweekly.co/alerts/nous-research-ships-hermes-desktop-across-mac-windows-linux)
14. [OpenClaw vs Hermes Agent: Why Nous Research's Self-Improving Agent Now Leads OpenRouter's Global Rankings (MarkTechPost)](https://www.marktechpost.com/2026/05/10/openclaw-vs-hermes-agent-why-nous-researchs-self-improving-agent-now-leads-openrouters-global-rankings/)

<!-- nav-start -->
---

← [이전 2026-06-08](<20260608-AI-심층분석-agentic-ai-software-engineering>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-06-08](<20260608-AI-심층분석-openai-super-app>) →
<!-- nav-end -->
