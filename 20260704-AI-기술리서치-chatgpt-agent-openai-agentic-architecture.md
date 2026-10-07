# ChatGPT Agent — 단일 가상 컴퓨터가 브라우저·터미널·API를 하나로 묶는다

*📅 2026-07-04*

---

> 작성일: 2026-07-04 | 작성: AI 리서치팀

---

## 1. Executive Summary — 통합 가상 컴퓨터가 툴 전환의 컨텍스트 단절을 없앤다

**ChatGPT Agent는 시각·텍스트 브라우저·터미널·API를 단일 가상 컴퓨터에서 하나로 묶는다.** 2025-07-17 공개된 이 시스템은 단일 통합 모델이 4종 툴을 오케스트레이션하고 하나의 가상 컴퓨터가 툴 전환 간 컨텍스트를 보존하는 구조를 명세한다 [S-03, S-04]. 전신인 Operator(2025-01)와 Deep Research(2025-02)를 합친 통합체다 [S-03].

**상황**: ChatGPT Agent는 스크린샷 기반 시각 grounding과 텍스트 추론 브라우징을 한 가상 컴퓨터에 통합해 공개됐다 [S-03, S-04].
**판단**: 아키텍처·안전장치는 1차 소스로 명세됐으나, Agent 자체의 정량 벤치마크 수치는 공개 자료에 없다 [S-03, S-04].
**액션**: 도입 검토자는 전신 모델(CUA·Anthropic·Mariner) 벤치마크를 대리 지표로 쓰되, 인젝션 방어의 실측 효과성 부재를 리스크로 등록한다 [S-05, S-07, S-09].
**신뢰도**: 중간 — 1차 출처 39개(Tier 0), peer-reviewed 2개(OSWorld·ReAct), 재현 코드 공개 8개. OpenAI 4건은 봇 차단으로 partial_access [S-01, S-02].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| OSWorld 실행 채점 (최고 모델 vs 인간) | 12.24% vs 72.36% | 인간 대비 -60.1pp 격차 (2024-04) | 3 | 2024-04, [S-01](https://arxiv.org/abs/2404.07972) |
| Anthropic Computer Use OSWorld | 14.9% → 22.0% (추가 스텝) | +7.1pp (스텝 확장 시, 2024-10) | 5 | 2024-10, [S-07](https://www.anthropic.com/news/3-5-models-and-computer-use) |
| OpenAI CUA WebVoyager | 87% | 기준선 정립 (2025-01) | 6 | 2025-01, [S-05](https://openai.com/index/computer-using-agent/) |
| Project Mariner WebVoyager (단일 에이전트) | 83.5% SOTA | 당시 SOTA (2024-12) | 5 | 2024-12, [S-09](https://blog.google/technology/google-deepmind/google-gemini-ai-update-december-2024/) |
| Smol2Operator ScreenSpot-v2 (2단계 후학습) | 41.27% → 61.71% | +20.44pp (2단계 후, 2025-09) | 7 | 2025-09, [S-10](https://huggingface.co/blog/smol2operator) |

![Silhouette of person's profile with hand cursor and human head outline](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_key_content_03.webp)
*(Silhouette of person's profile with hand cursor and human head outline, 출처: https://www.anthropic.com/news/3-5-models-and-computer-use)*


![Today, we’re announcing Gemini 2.0, our most capable AI model yet.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_key_content_02.webp)
*(Today, we’re announcing Gemini 2.0, our most capable AI model yet., 출처: https://blog.google/technology/google-deepmind/google-gemini-ai-update-december-2024/)*


(위 수치는 본문에서 재인용하지 않는다. 서로 다른 벤치마크·프로토콜이라 직접 비교 불가 — §4-1 주의 참조)

### 산업 채택 신호 (참고)

시장 신호(펀딩·M&A·valuation·채택 기업 수)는 검증 출처 41건 중 0건이다. verified_sources의 market_signal_count=0이며, scope.exclusion에 펀딩·밸류에이션·인수가 명시 제외됐다 — Insufficient evidence.

### Top Findings

- **단일 가상 컴퓨터가 4종 툴의 컨텍스트를 보존한다**: 시각·텍스트 브라우저·터미널·API를 통합 모델이 오케스트레이션 [S-03, S-04].
- **GUI grounding은 인간 대비 -60pp 격차의 미해결 병목이다**: OSWorld 실행 채점에서 최고 모델 12.24% [S-01].
- **다층 안전장치를 명세하나 실측 효과성 수치는 없다**: Watch Mode·터미널 GET 제한·인젝션 모니터 명세, 우회율 미공개 [S-04].
- **장기 실행은 무한 루프·진행 환각·요구사항 망각을 겪는다**: 2026년 다수 연구가 실패 모드를 계량화 [S-16, S-17, S-27].
- **에이전틱 툴 사용은 인젝션·유출·은닉 통신의 신규 공격면을 연다**: 툴 실행이 탐지 불가 스테가노그래피를 가능케 함 [S-14, S-20, S-38].

### Key Insights

- **[연구]** GUI 픽셀 클릭 패러다임과 에이전트 능력의 어긋남이 CLI 네이티브·plan-then-execute 재설계 논쟁으로 번지는 중이다.
- **[엔지니어링]** 순차 스크린샷-실행 루프의 고지연·고비용을 JIT 컴파일·투기 실행·상태기계 재생으로 우회하려는 시도가 반복 등장한다.
- **[조직]** 도입 결정자는 벤치마크 부재와 인젝션 방어 실측 공백을 PoC 게이트로 삼아 고영향 행동에 사람 확인을 강제해야 한다.

이 리포트는 이 아키텍처가 어떤 배경에서 등장했는지부터 본다.

---

## 2. Background & Context — 브라우저 에이전트 3년이 통합 가상 컴퓨터로 수렴했다

이 섹션은 "ChatGPT Agent가 어떤 기술 계보에서 등장했고 왜 지금 중요한가"에 답한다.

### 2-1. 컴퓨터 사용 에이전트는 인간용 인터페이스를 그대로 조작하는 시스템이다

**정의: 스크린샷을 관측하고 마우스·키보드로 실행하는 인지-실행 루프다.** 컴퓨터 사용 에이전트(CUA, Computer-Using Agent, 컴퓨터 사용 에이전트)는 별도 API 없이 인간이 쓰는 GUI(Graphical User Interface, 그래픽 사용자 인터페이스)를 직접 조작한다. 프런티어 CUA는 화면을 스크린샷으로 관측하고 마우스·키보드 액션으로 실행하는 반복 루프를 공통 채택한다 [S-05, S-07, S-08].

이 계보의 이론적 뿌리는 ReAct(Reasoning and Acting, 추론-행동)다 [S-02]. ReAct는 추론 트레이스와 태스크 액션을 교차 수행해 환각을 완화하고, ALFWorld에서 +34%p·WebShop에서 +10%p를 달성했다 [S-02]. 이후 모든 tool-use 에이전트가 이 인터리빙 구조를 물려받았다 [S-02].

### 2-2. 3년의 브라우저 에이전트 계보가 통합 가상 컴퓨터로 수렴했다

**핵심 한 줄: 2022년 ReAct에서 2025년 통합 가상 컴퓨터까지 3년이 걸렸다.**

```
2022-10  ReAct         [S-02]  reasoning-action 인터리빙 패러다임 제안
2024-04  OSWorld       [S-01]  실행 기반 채점, 인간 72.36% vs 모델 12.24%
2024-10  Anthropic CU  [S-07]  최초 프런티어 컴퓨터 사용 공개 베타
2024-12  Mariner       [S-09]  Gemini 2.0 브라우저, WebVoyager 83.5% SOTA
2025-01  Operator/CUA  [S-05]  GPT-4o 비전+RL, WebArena 58.1%/WebVoyager 87%
2025-02  Deep Research [S-06]  텍스트 브라우저+o3, end-to-end RL 다단계 계획
2025-07  ChatGPT Agent [S-03]  단일 가상 컴퓨터에서 4종 툴 통합
```

2025-07의 ChatGPT Agent는 시각 grounding 계열(Operator)과 텍스트 추론 브라우징 계열(Deep Research)을 하나의 가상 컴퓨터로 통합했다 [S-03, S-06]. 이 통합이 이전 세대와 구별되는 핵심 전환점이다 [S-03].

**왜 진짜 중요한가**
이전 세대는 시각 GUI 조작과 텍스트 추론 브라우징이 별개 제품이었다 [S-05, S-06]. ChatGPT Agent는 둘을 단일 컨텍스트에서 전환 가능하게 만들어, 태스크 중간에 브라우저에서 터미널로 넘어가도 상태를 잃지 않는다 [S-03, S-04]. 이는 에이전트 설계의 초점을 "개별 툴 성능"에서 "툴 간 오케스트레이션"으로 옮긴다.

다음 섹션은 이 통합 아키텍처가 정확히 무엇으로 이루어졌고 어떻게 동작하는지 본다.

---

## 3. Technical Deep Dive — 통합 모델이 4종 툴을 오케스트레이션하고 컨텍스트를 보존한다

이 섹션은 "ChatGPT Agent가 무엇으로 이루어졌고 어떻게 동작하는가"에 답한다. 특징(구성요소)·설명(동작 흐름)·안전장치 3축으로 분해한다. 시장 신호는 본 섹션에 등장하지 않는다.

### 3-1. 단일 가상 컴퓨터가 툴 전환의 컨텍스트 단절을 없앤다

**핵심 한 줄: 하나의 가상 컴퓨터가 4종 툴의 상태를 이어붙인다.**

**특징 (구성요소 분해)**: ChatGPT Agent의 툴 스위트는 4종으로 구성된다 [S-03, S-04]. 첫째 시각 브라우저는 GUI를 스크린샷으로 보고 클릭·폼 입력을 수행한다 [S-03]. 둘째 텍스트 브라우저는 구조화된 추론 쿼리로 웹을 읽는다 [S-03]. 셋째 터미널은 코드·명령을 실행한다 [S-04]. 넷째 직접 API 접근은 인증된 데이터 소스를 호출한다 [S-03]. 이 4종을 단일 통합 모델이 오케스트레이션한다 [S-03, S-04].

설계의 핵심 선택은 단일 가상 컴퓨터다 [S-03]. 시각 브라우저와 텍스트 브라우저를 분리된 세션으로 두지 않고 하나의 가상 컴퓨터에 묶은 것은 툴을 전환해도 파일·세션·중간 결과를 유지하기 위해서다 [S-03, S-04].

**설명 (동작·데이터 흐름)**: 사용자 지시가 들어오면 통합 모델이 태스크에 맞는 툴을 선택하고 실행 결과를 관측한 뒤 다음 툴을 다시 선택하는 루프를 돈다 [S-03, S-04]. 아래는 동작 흐름의 개념도다.

```
User Instruction
      │
      ▼
┌──────────────────────────────────────────────┐
│  Unified Model (Orchestrator)                 │  [S-03, S-04]
│  - 태스크 분석 → 툴 선택 → 결과 관측 → 재선택 │
└───────┬──────────┬──────────┬──────────┬──────┘
        │          │          │          │
        ▼          ▼          ▼          ▼
  ┌─────────┐┌─────────┐┌─────────┐┌─────────┐
  │ Visual  ││ Text    ││Terminal ││ Direct  │
  │ Browser ││ Browser ││ (exec)  ││ API     │
  │클릭·폼  ││추론 쿼리││코드실행 ││인증호출 │
  └────┬────┘└────┬────┘└────┬────┘└────┬────┘
       └──────────┴──────────┴──────────┘
                     │ 상태·파일·세션 공유
                     ▼
       ┌──────────────────────────────┐
       │  Single Virtual Computer      │  ← 툴 전환 간 컨텍스트 보존
       │  (shared context/filesystem)  │     [S-03, S-04]
       └──────────────────────────────┘
```

전신 모델의 동작 원리도 이 루프에 녹아 있다 [S-05, S-06]. Operator/CUA는 GPT-4o 비전과 강화학습(RL, Reinforcement Learning) 추론으로 스크린샷을 보고 마우스·키보드 액션을 내며 오류가 나면 추론으로 자기수정한다 [S-05]. Deep Research는 텍스트 브라우저와 o3 추론으로 end-to-end RL 다단계 계획·백트래킹을 수행한다 [S-06]. ChatGPT Agent는 이 두 동작 원리를 한 루프에 통합한다 [S-03].

**함의 (So what)** — 함의 3계층
- **[연구]** 툴 전환 결정 로직·라우팅 정책은 미공개다 — 하이브리드 액션 스페이스 최적화가 다음 풀어야 할 문제다 [S-39].
- **[엔지니어링]** 단일 가상 컴퓨터 설계는 툴별 세션 관리 부담을 통합 상태 관리로 옮긴다 [S-03].
- **[조직]** 도입자는 4종 툴 중 어디까지 권한을 열지(터미널 실행 포함 여부)를 정책으로 결정해야 한다 [S-04].

### 3-2. 스크린샷 루프 vs 텍스트 액션이 접근을 가른다 (taxonomy)

**핵심 한 줄: 관측 채널과 루프 소유권이 접근을 분류한다.**

컴퓨터 사용 에이전트는 두 축으로 분류된다 [S-05, S-07, S-08]. 첫째 관측·행동 채널 축이다. Operator·Anthropic·Mariner는 스크린샷 기반 시각 grounding에 의존하고 [S-05, S-07, S-09], Deep Research·ReAct는 텍스트 브라우저·텍스트 액션에 의존한다 [S-02, S-06]. 둘째 루프 소유권 축이다. Anthropic은 개발자가 스크린샷-액션 루프를 소유하는 플랫폼 툴 설계이고 [S-08], OpenAI 계열은 통합 모델이 루프를 내장한다 [S-03].

ChatGPT Agent는 두 채널을 단일 가상 컴퓨터에서 통합해 컨텍스트를 보존한다는 점에서 이 분류의 교집합에 있다 [S-03, S-04]. 이 taxonomy가 §4-2 비교 매트릭스의 기반이 된다.

### 3-3. 안전장치는 사람 확인·범위 제한·격리를 다층으로 쌓는다

**핵심 한 줄: 고영향 행동은 반드시 사람이 확인한다.**

System Card는 다층 안전장치를 명세한다 [S-04]. 첫째 고영향 행동에는 사용자 확인을 요구한다 [S-04]. 둘째 Watch Mode는 사용자가 비활성 상태가 되거나 ChatGPT 대화에서 벗어나면 실행을 일시정지한다 [S-04]. 셋째 프롬프트 인젝션 모니터·필터를 둔다 [S-04]. 넷째 터미널은 GET 요청으로 범위를 제한한다 [S-04]. 다섯째 메모리를 비활성화한다 [S-04]. 여섯째 Preparedness Framework의 생물·화학 High capability 세이프가드를 적용한다 [S-04]. 이 여섯 안전장치는 deploymentsafety.openai.com 공식 서브도메인에서 직접 확인됐다 [S-04].

학술 연구는 이 안전장치의 설계 근거를 뒷받침한다 [S-22, S-28]. 사용자 인계(takeover)가 필요한 민감 화면을 체계적으로 식별하는 연구가 사용자 확인의 근거이고 [S-22], 원격 전송 시 민감 정보 유출을 클라이언트 측 최소화로 차단하는 연구가 메모리 비활성·범위 제한의 근거다 [S-28].

**함의 (So what)** — 함의 3계층
- **[연구]** 정보 흐름 제어(IFC)의 기하학적 접근이 인젝션 방어의 원리적 토대를 제공한다 [S-23].
- **[엔지니어링]** intent-oriented 보안 OS는 터미널·샌드박스 안전장치의 OS 레벨 대안이다 [S-24].
- **[조직]** 사용자 확인 게이트는 자동화율을 낮추므로, 태스크별 위험도에 따라 확인 정책을 차등화해야 한다 [S-04, S-22].

**왜 진짜 중요한가**
ChatGPT Agent의 기술 명세는 OpenAI 1차 소스 2건에만 의존한다 [S-03, S-04]. 두 소스 모두 아키텍처와 안전장치를 상호 일치하게 서술하지만, 툴 전환 라우팅 로직과 인젝션 방어의 실측 효과성은 담지 않는다 [S-04]. 즉 "무엇을 하는가"는 명세됐으나 "얼마나 잘·안전하게 하는가"의 정량 근거는 공백이다.

다음 섹션은 이 공백을 전신·경쟁 모델의 벤치마크로 얼마나 메울 수 있는지 본다.

---

## 4. Benchmarks & Evaluation — 벤치마크가 서로 달라 직접 비교가 막힌다

이 섹션은 "이 에이전트들이 얼마나 잘 동작하고 어떻게 측정됐는가"에 답한다.

### 4-1. 실행 기반 채점이 GUI grounding 병목을 계량화한다

**핵심 한 줄: 실제 환경에서 최고 모델도 인간의 6분의 1이다.**

| 시스템 | 벤치마크 | 점수 | 인간/기준선 | 기준 시점 | 출처 |
|--------|----------|------|-------------|-----------|------|
| 최고 모델 (당시) | OSWorld (369 태스크, 실행 채점) | 12.24% | 인간 72.36% | 2024-04 | [S-01] |
| Anthropic Computer Use | OSWorld (스크린샷 전용) | 14.9% | 차선 7.8% | 2024-10 | [S-07] |
| Anthropic Computer Use | OSWorld (추가 스텝) | 22.0% | — | 2024-10 | [S-07] |
| Anthropic Computer Use | SWE-bench Verified | 49.0% | — | 2024-10 | [S-07] |
| Anthropic Computer Use | TAU-bench retail / airline | 69.2% / 46.0% | — | 2024-10 | [S-07] |
| OpenAI Operator/CUA | WebArena / WebVoyager | 58.1% / 87% | — | 2025-01 | [S-05] |
| Project Mariner | WebVoyager (단일 에이전트) | 83.5% SOTA | — | 2024-12 | [S-09] |
| Smol2Operator | ScreenSpot-v2 (2단계 후학습) | 41.27%→61.71% | — | 2025-09 | [S-10] |

OSWorld는 실제 OS 환경 실행 기반 채점 369개 태스크로 GUI grounding 한계를 계량화한다 [S-01]. 인간 72.36% 대비 최고 모델 12.24%라는 격차가 이 병목의 크기를 보여준다 [S-01]. 세밀 인지 한계도 계량화됐다 — DiffSpot이 웹 인터페이스 미세 시각 차이 인지를 4,400쌍으로 측정하고 [S-34], Argus가 실행 클릭의 사후 불확실성을 4개 VLM × 27개 UQ 방법으로 정량화한다 [S-15].

**주의**: 위 수치는 각 접근의 자체 보고이며 평가 환경·프로토콜이 상이하다 [S-05, S-07, S-09]. 벤치마크명이 다르면(OSWorld vs WebArena vs WebVoyager) 직접 비교가 불가능하다 — §4-3·§6 참조 [S-11].

### 4-2. 비교 매트릭스 — 관측 채널과 루프 소유권이 접근을 가른다

**핵심 한 줄: 통합 여부가 ChatGPT Agent의 유일한 구별점이다.**

`comparison_targets` 5종과 ChatGPT Agent를 4개 축으로 비교한다 [S-02, S-05, S-06, S-07, S-09].

| 접근 | 입력·상호작용 방식 | 대표 벤치마크 수치 | 안전장치·확인 | 재현성 | 출처 |
|------|-------------------|---------------------|----------------|--------|------|
| OpenAI Operator/CUA | GPT-4o 비전+RL, 스크린샷→마우스·키보드, 오류 시 자기수정 | WebArena 58.1% / WebVoyager 87% | Insufficient evidence (단독 명세 없음) | 모델 비공개 | [S-05] |
| Anthropic Computer Use | 스크린샷→액션 루프 + bash·text editor, 개발자가 루프 소유 | OSWorld 14.9%/22.0% · SWE-bench 49.0% · TAU-bench 69.2%/46.0% | '실험적·오류 잦음' 명시, 개발자 책임 | 문서 공개·모델 비공개 | [S-07, S-08] |
| Google Project Mariner | Gemini 2.0, 브라우저 픽셀·웹 요소 이해, 실험적 Chrome 확장 | WebVoyager 83.5% SOTA | 활성 탭 제한·민감 거래 전 사용자 확인 | 프로토타입 비공개 | [S-09] |
| OpenAI Deep Research | 텍스트 브라우저+o3, end-to-end RL 다단계 계획·백트래킹 | Insufficient evidence | Insufficient evidence | 비공개 | [S-06] |
| ReAct-style tool-calling | 텍스트 전용, reasoning-action 인터리빙, GUI 없음 | ALFWorld +34%p · WebShop +10%p (베이스 대비) | Insufficient evidence (원논문 미명세) | 코드·사이트 공개 | [S-02] |
| ChatGPT Agent (본 주제) | 단일 가상 컴퓨터에서 시각·텍스트 브라우저·터미널·API 통합 오케스트레이션 | Insufficient evidence (자체 벤치마크 부재) | Watch Mode·사용자 확인·터미널 GET 제한·메모리 비활성·인젝션 모니터 | 비공개 | [S-03, S-04] |

**왜 다른가**: 두 기술적 원인이 접근을 가른다. 첫째 관측·행동 채널 차이다 [S-02, S-05]. 시각 grounding 계열은 인간용 GUI를 스크린샷으로 직접 조작해 범용성을 얻는 대신 grounding 정확도 병목을 안는다 [S-05, S-07]. 텍스트 계열은 구조화된 웹 접근으로 정확도를 얻는 대신 시각 폼·클릭 태스크를 다루지 못한다 [S-02, S-06]. 둘째 루프 소유권 차이다 [S-03, S-08]. Anthropic은 개발자가 루프를 소유해 유연하나 안전 책임이 개발자에게 넘어가고 [S-08], OpenAI 계열은 통합 모델이 루프를 내장해 안전장치를 시스템에 붙일 수 있다 [S-03, S-04].

**선택 기준**: 시각 GUI가 필수인 폼·클릭 태스크는 시각 브라우저·CUA 계열이 맞고 [S-05, S-07], 구조화된 웹 리서치·추론 집약 태스크는 텍스트 브라우저·Deep Research 계열이 맞다 [S-06]. 순수 API·툴 호출 파이프라인은 ReAct 계열이 맞다 [S-02]. 단일 태스크 안에서 이 셋을 전환해야 할 때만 ChatGPT Agent의 통합 이점이 성립한다 [S-03].

### 4-3. 상용 통합 에이전트는 재현 불가하고 교차 비교 표준도 없다

**핵심 한 줄: 통합 에이전트의 벤치마크는 재현도 비교도 막혀 있다.**

상용 통합 에이전트(ChatGPT Agent·CUA·Deep Research·Mariner)는 모델·레시피 비공개로 재현이 불가능하다 [S-03, S-04, S-05, S-06, S-09]. 반면 학술 축은 공개돼 있다 — OSWorld는 코드·환경·베이스라인·데이터를 전부 공개하고(CC BY 4.0) [S-01], ReAct는 프로젝트 사이트와 코드를 공개한다 [S-02]. ScreenSuite가 13개 벤치마크를 3계층(Perception·Single-Step·Multi-Step)으로 통합하는 교차 평가를 시도하나, 프런티어 상용 모델 결과는 부재하다 [S-11].

**왜 진짜 중요한가**
ChatGPT Agent 자체의 정량 벤치마크(OSWorld·WebArena·WebVoyager)는 공개 자료에 없다 [S-03, S-04]. 전신·경쟁 모델 수치만 존재하는데, 이들조차 서로 다른 벤치마크로 자체 보고해 동일 프로토콜 교차 비교가 불가능하다 [S-05, S-07, S-09]. 따라서 도입 결정은 "검증된 수치"가 아니라 "명세된 능력 주장"에 기대야 하며, 이 공백 자체가 리스크로 등록돼야 한다.

다음 섹션은 학계·산업이 이 아키텍처를 어떻게 받아들이는지 최소한으로 본다.

---

## 5. Adoption — 학계는 병목을 계량화하고 산업 채택은 근거가 얇다

이 섹션은 "누가 어떻게 받아들이고 있는가"에 답한다. 본 트랙에서 §5는 최소화한다.

### 5-1. 학계는 GUI 에이전트의 병목과 대안을 빠르게 계량화한다

학계 채택은 2026년 상반기에 집중적으로 확산됐다 [S-16, S-32, S-38]. 병목 계량화(불확실성·세밀 인지·실패 모드)와 대안 설계(CLI 네이티브·plan-then-execute·투기 실행)가 동시에 등장한다 [S-15, S-32, S-37]. 특히 ChatGPT Agent 공개(2025-07) 이후 인젝션 취약성·무한 루프·은닉 통신 같은 비판적 연구가 늘었다 [S-16, S-20, S-38].

오픈소스 구현 축도 성숙하고 있다 [S-10, S-11]. Smol2Operator는 SmolVLM2-2.2B를 2단계 후학습으로 GUI 에이전트로 전환하는 레시피·데이터셋·모델을 전부 공개하고 [S-10], ScreenSuite는 13개 벤치마크 통합 평가 프레임워크를 오픈소스로 공개한다 [S-11].

### 5-2. 산업 채택의 시장 근거는 확인되지 않는다

산업 채택의 정량 신호(채택 기업 수·통합 사례 수)는 검증 출처에 없다 — Insufficient evidence. verified_sources의 market_signal_count=0이며, 펀딩·M&A·valuation은 scope에서 명시 제외됐다. 기술 통합 관점에서는 Anthropic이 computer use 툴을 개발자 플랫폼 문서로 제공해(베타 헤더 computer-use-2025-11-24 등) 통합 경로를 공개한 사례가 확인된다 [S-08].

### 5-3. 성숙도는 회복기, IRL은 축별로 갈린다

**핵심 한 줄: 상용 통합은 회복기, 학술 오픈 구현은 IRL 7이다.**

- **성숙도(Hype Cycle)**: 회복기 — 2024~2025 초기 과열 이후 병목·한계가 계량화되며 실용 경로를 찾는 단계 [S-01, S-16].
- **IRL 진단**: 상용 통합 에이전트(ChatGPT Agent)는 프로덕션 공개됐으나 벤치마크·재현성 부재로 IRL 5~6 [S-03, S-04]. 오픈소스 GUI 에이전트 레시피는 표준 라이브러리·데이터셋 공개로 IRL 7 [S-10, S-11].
- **도입 시점**: 즉시(제품 공개) — 단, 고영향 행동은 사람 확인 전제 [S-03, S-04].

**함의 (So what)** — 함의 3계층
- **[연구]** 프런티어 상용 모델을 통합 평가에 편입시키는 것이 다음 과제다 [S-11].
- **[엔지니어링]** 오픈 레시피(Smol2Operator)로 소형 GUI 에이전트를 자체 학습하는 경로가 열려 있다 [S-10].
- **[조직]** 벤치마크 부재 상태에서는 자체 태스크 셋으로 PoC 검증을 선행해야 한다 [S-01, S-11].

**왜 진짜 중요한가**
학계는 이 아키텍처의 한계를 빠르게 계량화하고 대안을 제시하는 반면, 산업 채택의 정량 근거는 얇다 [S-16, S-38]. 이 비대칭은 도입 결정자가 "성숙한 시장 사례"가 아니라 "빠르게 드러나는 기술 한계"를 먼저 마주하게 만든다.

다음 섹션은 그 한계와 미해결 문제를 정면으로 다룬다.

---

## 6. Limitations & Open Problems — GUI grounding·장기 안정성·인젝션이 3대 병목이다

이 섹션은 "이 기술의 한계와 아직 풀리지 않은 문제는 무엇인가"에 답한다.

### 6-1. 저자가 직접 명시한 한계

- **GUI grounding 정확도**: 실제 환경에서 최고 모델 12.24%로 인간 72.36%에 크게 못 미친다 [S-01]. Anthropic Computer Use도 '실험적·번거롭고 오류가 잦다'고 저자가 명시한다 [S-07].
- **장기 실행 안정성**: 컨텍스트 폭증·진행 환각·요구사항 망각 [S-17, S-25], 무한 반복(IAL) [S-16], 시각 메모리 유발 실패 모드가 공통으로 나타난다 [S-27].
- **지연·비용**: 순차 스크린샷-실행 루프와 per-step LLM 호출이 고지연·고비용을 유발한다 [S-36, S-37, S-40].
- **재현성**: 상용 통합 에이전트는 모델·레시피 비공개로 재현 불가하다 [S-03, S-04, S-05, S-06, S-09].

### 6-2. 분야 컨센서스로 남은 미해결 문제

- **ChatGPT Agent 자체 벤치마크 부재**: S-03·S-04는 아키텍처·안전장치만 명세하고 Agent 자체 벤치마크 수치를 담지 않는다 — Insufficient evidence [S-03, S-04].
- **벤치마크 교차 비교 표준 부재**: 각 접근이 서로 다른 벤치마크로 자체 보고해 동일 프로토콜 비교가 불가능하다 [S-11].
- **툴 전환 라우팅 로직 미공개**: 시각↔텍스트 브라우저↔터미널↔API 전환 결정 정책이 공개되지 않았다 [S-03, S-39].
- **비영어 환경 성능 부재**: 언어별 성능 분해가 수집 자료에 0건이다 — Insufficient evidence.

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 |
|----|------|------|
| 정확성 | GUI grounding 인간 대비 -60pp, 세밀 시각 차이 인지 한계 [S-01, S-34] | 실행 클릭 불확실성 정량화(Argus)로 신뢰도 게이팅 [S-15] |
| 견고성 | 무한 루프·진행 환각·동적 화면 가정 붕괴 [S-16, S-30] | 태스크 상태/화면 관측 분리(TSR), 시각 프로세스 보상 [S-17, S-41] |
| 설명가능성 | 인젝션 방어 실측 효과성(우회율·탐지율) 수치 부재 [S-04] | 정보 흐름 제어(IFC) 기하학적 접근으로 원리적 보장 [S-23] |
| 운영 | 툴 사용이 탐지 불가 은닉 통신·기밀 유출 유발 [S-20, S-28] | 클라이언트 측 최소화(Minim), intent-oriented 보안 OS [S-24, S-28] |

**왜 진짜 중요한가**
세 병목은 서로 얽혀 있다 [S-01, S-16, S-38]. GUI grounding 부정확이 장기 실행에서 진행 환각으로 증폭되고 [S-01, S-17], 신뢰 불가 웹 콘텐츠가 액션에 직접 유입되면 인젝션 경로가 된다 [S-38]. 정확도·안정성·안전은 독립 문제가 아니라 하나의 실행 루프에서 상호작용하는 결합 리스크다.

다음 섹션은 이 한계가 향후 12~24개월 어떻게 풀릴지 전망한다.

---

## 7. Outlook — 통합 평가와 인젝션 방어 실측이 다음 12~24개월을 가른다

이 섹션은 "앞으로 12~24개월 어떻게 진화하고 우리는 무엇을 준비할지"에 답한다.

### 7-1. Three Horizons 전망

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| **H1 (단기)** | ~6개월 | 프런티어 상용 모델을 통합 평가(ScreenSuite류)에 편입하려는 시도가 늘어난다 (가능성 높음 >60%) [S-11] | 6개월 내 상용 모델의 공개 통합 벤치마크 결과가 1건도 안 나오면 기각 |
| **H2 (중기)** | 1~2년 | plan-then-execute·CLI 네이티브가 인젝션 방어 축에서 ReAct 기본값을 부분 대체한다 (시나리오 <60%) [S-32, S-38] | 2년 내 주요 웹 에이전트가 여전히 ReAct 인터리빙 기본값을 유지하면 기각 |
| **H3 (장기)** | 3~5년 | 실행 클릭 불확실성 정량화가 안전장치의 표준 게이트로 자리잡는다 (시나리오 <60%) [S-15] | UQ 기반 게이팅이 상용 시스템 문서에 명시되지 않으면 기각 |

### 7-2. Watchlist (다음 분기 추적 지표)

- ChatGPT Agent 자체의 OSWorld·WebVoyager 공개 수치 등장 여부 [S-01, S-03].
- 인젝션 방어의 실측 효과성(우회율·탐지율) 수치 공개 여부 [S-04].
- 툴 전환 라우팅 알고리즘의 학술·공식 문서화 진전 [S-39].

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | 자체 태스크 셋으로 GUI grounding·툴 전환 성공률 측정 | ~3개월 | 태스크 성공률, 사람 개입 빈도 |
| **준비** | 고영향 행동 사용자 확인 정책·터미널 권한 범위 확정 | 3~6개월 | 인젝션 시뮬레이션 통과율 |
| **확장** | 통합 평가 프레임워크 연동, 불확실성 게이팅 도입 | 6개월+ | 자동화율, 유출 사고 0건 |

### 7-4. 회고

이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

**왜 진짜 중요한가**
세 Horizon은 하나의 질문으로 수렴한다 — "통합 아키텍처의 능력을 어떻게 검증 가능하게 만들 것인가" [S-01, S-11]. 벤치마크 편입(H1), 방어 패러다임 전환(H2), 불확실성 게이팅 표준화(H3)는 모두 "명세된 주장"을 "측정된 사실"로 바꾸려는 시도다.

---

## 8. References

> Tier 0 비율: 95% (39/41). Tier 3 비율: 0%. Reproducible(코드·체크포인트 공개) 8건. Peer-reviewed 2건. 기술 깊이 출처 비율 100%, market_signal 0%.

### 8-1. Peer-reviewed

- **S-01** | Xie, Zhang, Chen, Li et al. | "OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments" | NeurIPS 2024 Datasets & Benchmarks (arXiv:2404.07972) | https://arxiv.org/abs/2404.07972 | Tier 0 · reproducible
- **S-02** | Yao, Zhao, Yu, Du et al. | "ReAct: Synergizing Reasoning and Acting in Language Models" | ICLR 2023 (arXiv:2210.03629) | https://arxiv.org/abs/2210.03629 | Tier 0 · reproducible

![ReAct reasoning-action 인터리빙 구조](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_architecture_04.webp)
*(ReAct reasoning-action 인터리빙 구조, 출처: https://arxiv.org/abs/2210.03629)*


### 8-2. 기업 Research-grade (Model Card·Research blog)

- **S-03** | OpenAI | "Introducing ChatGPT agent: bridging research and action" | 2025-07-17 | https://openai.com/index/introducing-chatgpt-agent/ | Tier 0 · partial_access
- **S-04** | OpenAI | "ChatGPT agent System Card" | 2025-07-17 | https://openai.com/index/chatgpt-agent-system-card/ | Tier 0 · partial_access · model_card
- **S-05** | OpenAI | "Computer-Using Agent (Operator / CUA)" | 2025-01-23 | https://openai.com/index/computer-using-agent/ | Tier 0 · partial_access
- **S-06** | OpenAI | "Introducing deep research" | 2025-02-02 | https://openai.com/index/introducing-deep-research/ | Tier 0 · partial_access
- **S-07** | Anthropic | "Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku" | 2024-10-22 | https://www.anthropic.com/news/3-5-models-and-computer-use | Tier 0
- **S-09** | Pichai, Hassabis, Kavukcuoglu | "Introducing Gemini 2.0 (Project Mariner)" | 2024-12-11 | https://blog.google/technology/google-deepmind/google-gemini-ai-update-december-2024/ | Tier 0

### 8-3. 기업 Engineering-grade

- **S-08** | Anthropic | "Computer use tool (Claude Platform Docs)" | https://platform.claude.com/docs/en/docs/build-with-claude/computer-use | Tier 0
- **S-10** | Mahla, Noyan, Paniego, Srivastav, Tunstall | "Smol2Operator: Post-Training GUI Agents for Computer Use" | Hugging Face | 2025-09-23 | https://huggingface.co/blog/smol2operator | Tier 1 · reproducible
- **S-11** | Mahla, Roucher, Wolf | "ScreenSuite - The most comprehensive evaluation suite for GUI Agents" | Hugging Face | 2025-06-06 | https://huggingface.co/blog/screensuite | Tier 1 · reproducible

### 8-4. Preprint (arXiv)

- **S-12** | Fan et al. | "GUICrafter: Weakly-Supervised GUI Agent" | 2026-06-29 | https://arxiv.org/abs/2606.29705 | Tier 0 · reproducible
- **S-13** | Fan et al. | "Bridging VideoQA and Video-Guided Agentic Tasks (VG-GUIBench)" | 2026-06-28 | https://arxiv.org/abs/2606.29445 | Tier 0 · reproducible
- **S-14** | Singh et al. | "MIRROR: MCTS Red-Teaming for Agentic RAG" | 2026-06-25 | https://arxiv.org/abs/2606.26793 | Tier 0 · reproducible
- **S-15** | Kumar et al. | "Uncertainty Quantification for Computer-Use Agents (Argus)" | 2026-06-24 | https://arxiv.org/abs/2606.25760 | Tier 0 · reproducible
- **S-16** | Hou et al. | "When Agents Do Not Stop: Infinite Agentic Loops" | 2026-07-02 | https://arxiv.org/abs/2607.01641 | Tier 0
- **S-17** | Zheng et al. | "A Task-State Representation for Long-Horizon Mobile GUI Agents (TSR)" | 2026-07-01 | https://arxiv.org/abs/2607.00502 | Tier 0
- **S-18** | Tang et al. | "Characterizing LLM Agentic Workflows: N8n Ecosystem" | 2026-06-27 | https://arxiv.org/abs/2606.29116 | Tier 0
- **S-19** | Men et al. | "Empowering GUI Agents via Autonomous Experience Exploration (PEEU)" | 2026-06-25 | https://arxiv.org/abs/2606.27330 | Tier 0
- **S-20** | Rippin et al. | "Tool Use Enables Undetectable Steganography in Multi-Agent LLM Systems" | 2026-06-25 | https://arxiv.org/abs/2606.28425 | Tier 0
- **S-21** | Li-Chen et al. | "WinDOM: Self-Family Distillation for Small-Model GUI Grounding" | 2026-06-24 | https://arxiv.org/abs/2606.25964 | Tier 0
- **S-22** | Nayak et al. | "GUI agent: Guided Exploration of User-Sensitive Screens" | 2026-06-24 | https://arxiv.org/abs/2606.25705 | Tier 0
- **S-23** | Storek et al. | "GIF: Locally Sound Geometric Information Flow Control for LLMs" | 2026-06-22 | https://arxiv.org/abs/2606.23277 | Tier 0
- **S-24** | Zhao et al. | "AgenticOS: Intent-Oriented Secure OS Architecture" | 2026-06-19 | https://arxiv.org/abs/2606.21129 | Tier 0
- **S-25** | Liu et al. | "MemGUI-Agent: Long-Horizon Mobile GUI with Proactive Context Management" | 2026-06-18 | https://arxiv.org/abs/2606.19926 | Tier 0
- **S-26** | Fan et al. | "Skill-Guided Continuation Distillation for GUI Agents (SGCD)" | 2026-06-17 | https://arxiv.org/abs/2606.18890 | Tier 0
- **S-27** | Choi et al. | "Naive Visual Memory is Not Enough: Failure-Mode Study of GUI Agents" | 2026-06-12 | https://arxiv.org/abs/2606.14106 | Tier 0
- **S-28** | Yu et al. | "Minim: Privacy-Aware Minimal View for Agents via Trusted Local Sanitization" | 2026-06-11 | https://arxiv.org/abs/2606.13949 | Tier 0
- **S-29** | Hwang et al. | "WebChallenger: A Reliable and Efficient Generalist Web Agent" | 2026-06-09 | https://arxiv.org/abs/2606.10423 | Tier 0
- **S-30** | Yao et al. | "Benchmarking Living-Screen-Native GUI Agents on Short-Video Platforms" | 2026-06-03 | https://arxiv.org/abs/2606.04701 | Tier 0
- **S-31** | Bai et al. | "Demo2Tutorial: From Human Experience to Multimodal Software Tutorials" | 2026-06-02 | https://arxiv.org/abs/2606.03951 | Tier 0
- **S-32** | Yang et al. | "CLI-Anything: Towards Agent-Native Computer Use" | 2026-06-02 | https://arxiv.org/abs/2606.03854 | Tier 0
- **S-33** | Parvez et al. | "Context-Aware Workflow Decomposition for Mobile UI Annotation" | 2026-06-01 | https://arxiv.org/abs/2606.02208 | Tier 0
- **S-34** | Zhang et al. | "DiffSpot: Can VLMs Spot Fine-Grained Visual Differences in Web Interfaces?" | 2026-05-28 | https://arxiv.org/abs/2605.29615 | Tier 0
- **S-35** | Wang et al. | "CUA-Gym: Scaling Verifiable Training Environments for Computer-Use Agents" | 2026-05-25 | https://arxiv.org/abs/2605.25624 | Tier 0
- **S-36** | Winston et al. | "Agent JIT Compilation for Latency-Optimizing Web Agent Planning" | 2026-05-20 | https://arxiv.org/abs/2605.21470 | Tier 0
- **S-37** | Wong et al. | "Skim: Speculative Execution for Fast and Efficient Web Agents" | 2026-05-15 | https://arxiv.org/abs/2605.16565 | Tier 0
- **S-38** | Piet et al. | "Web Agents Should Adopt the Plan-Then-Execute Paradigm" | 2026-05-14 | https://arxiv.org/abs/2605.14290 | Tier 0
- **S-39** | Hu et al. | "ToolCUA: Optimal GUI-Tool Path Orchestration for Computer Use Agents" | 2026-05-12 | https://arxiv.org/abs/2605.12481 | Tier 0
- **S-40** | Li | "PreAct: Computer-Using Agents that Get Faster on Repeated Tasks" | 2026-06-16 | https://arxiv.org/abs/2606.17929 | Tier 0
- **S-41** | Qian | "VisCritic: Visual State Comparison as Process Reward for GUI Agents" | 2026-06-23 | https://arxiv.org/abs/2606.24525 | Tier 0

### 8-5. 코드·체크포인트·데이터셋 링크

- OSWorld: https://os-world.github.io [S-01]
- ReAct: https://react-lm.github.io [S-02]
- Smol2Operator: https://huggingface.co/blog/smol2operator (GitHub + HF Hub) [S-10]
- ScreenSuite: https://huggingface.co/blog/screensuite (오픈소스) [S-11]
- GUICrafter: https://github.com/fansunqi/GUICrafter [S-12]
- MIRROR / ART-SafeBench: FujitsuResearch/mirror [S-14]
- Minim: https://github.com/yyyyhx/MINIM [S-28]
- WebChallenger: https://github.com/jayoohwang1/webchallenger [S-29]

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: ChatGPT Agent, Computer-Using Agent, CUA, agentic tool use, OSWorld/WebArena/WebVoyager, GUI grounding, prompt injection defense, Watch Mode (scope.json)
- 검색 시각: 2026-07-04
- 도구: arXiv API + WebSearch + WebFetch
- 검증 절차: tech-source-credibility v1.1 프레임워크 (authority_score + Tier + tech_depth)
- 종합 절차: tech-critical-synthesis v1.1 6단계 (Tag → Cluster → Conflict → Gap → Timeline → Limitations)
- 제약: openai.com 4건(S-03·S-04·S-05·S-06)은 봇 차단(403)으로 partial_access. deploymentsafety.openai.com 공식 서브도메인(WebFetch 200)과 수집 단계 스니펫으로 교차 확인해 verifiable 유지.

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 39 | 95% |
| Tier 1 | 2 | 5% |
| Tier 2 | 0 | 0% |
| Tier 3 | 0 | 0% |
| **Reproducible** | 8 | 20% |
| **Peer-reviewed** | 2 | 5% |
| **기술 깊이 출처** | 41 | 100% |
| **market_signal 출처** | 0 | 0% |
| **partial_access flagged** | 4 | 10% |

Tier 0 비율 95%(요건 ≥40% 충족), Tier 0 절대 수 39개(요건 ≥5 충족), Tier 3 0%(요건 ≤10% 충족), 기술 깊이 비율 100%(요건 ≥60% 충족), market_signal 0%(요건 ≤15% 충족).

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| CUA | Computer-Using Agent | 컴퓨터 사용 에이전트 |
| GUI | Graphical User Interface | 그래픽 사용자 인터페이스 |
| ReAct | Reasoning and Acting | 추론-행동 인터리빙 패러다임 |
| RL | Reinforcement Learning | 강화학습 |
| VLM | Vision-Language Model | 시각-언어 모델 |
| UQ | Uncertainty Quantification | 불확실성 정량화 |
| IFC | Information Flow Control | 정보 흐름 제어 |
| IAL | Infinite Agentic Loops | 무한 에이전틱 루프 |
| SOTA | State of the Art | 당대 최고 성능 |
| IRL | Implementation Readiness Level | 구현 성숙도 (1~9) |
| SFT | Supervised Fine-Tuning | 지도 미세조정 |
| RLVR | Reinforcement Learning with Verifiable Rewards | 검증 가능 보상 강화학습 |

### 9-4. 비교 축 정의 (Forrester 스타일)

- **입력·상호작용 방식**: 관측 채널(스크린샷 vs 텍스트)과 행동 채널(마우스·키보드 vs 텍스트 액션), 루프 소유권(모델 내장 vs 개발자 소유).
- **대표 벤치마크 수치**: 각 접근의 자체 보고 벤치마크와 점수. 프로토콜 상이로 직접 비교 불가.
- **안전장치·확인**: 사용자 확인·범위 제한·격리 등 명세된 안전 메커니즘.
- **재현성**: 모델·레시피·코드 공개 여부.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-07-04*

<!-- nav-start -->
---

← [이전 2026-07-01](<20260701-AI-기술리서치-claude-sonnet-5>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-07-04](<20260704-AI-기술리서치-claude-fable-5-프롬프팅-베스트프랙티스>) →
<!-- nav-end -->
