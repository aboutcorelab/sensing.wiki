# Perplexity Computer 심층 분석 리포트
**AI 운영체제를 향한 Perplexity의 가장 야심찬 도전**

> 작성일: 2026-03-13 | 작성: 어바웃코어랩 AI 마케팅 분석팀 | 분류: Marketing Report

---

## Executive Summary

**목적**: 2026년 2~3월 연속 발표된 Perplexity Computer 제품군을 분석하여, AI 에이전트 시장의 판도 변화와 국내 기업의 전략적 대응 방향을 제시한다.

### Situation (상황)
Perplexity AI는 2026년 2월 25일 Perplexity Computer를 출시하고, 3월 11일 Ask 2026 개발자 컨퍼런스에서 Personal Computer(Mac mini 로컬 에이전트)와 Computer for Enterprise를 추가 발표했다. 기업 가치 212억 달러, ARR 2억 달러, 월간 활성 사용자 4,500만 명의 AI 검색 스타트업이 AI 운영체제 영역으로 전략적 피벗을 선언한 것이다.

### Complication (문제)
기존 AI 에이전트(OpenAI Operator, Anthropic Claude Computer Use)는 단일 회사의 모델에 국한되어 작업별 최적 모델을 선택하지 못한다. 2025년 1월 기업 쿼리의 90%가 2개 모델에 집중되었으나, 12월에는 상위 단일 모델이 25% 미만으로 분산되었다. 이는 기업 현장에서 이미 멀티모델 오케스트레이션의 필요성이 구조적으로 대두하고 있음을 보여준다.

### Resolution (결론/권고)
Perplexity Computer는 19개 이종 AI 모델을 단일 인터페이스에서 자동 라우팅하는 '멀티모델 메타 레이어' 전략으로 이 공백을 파고든다. **기업 의사결정자는 즉시 대기 목록 등록과 엔터프라이즈 파일럿을 검토하고, 데이터 거버넌스 정책을 선제적으로 점검해야 한다.**

---

## 주요 관심 이슈

| 구분 | 내용 |
|------|------|
| 출시일 | 2026년 2월 25일 (Perplexity Computer), 2026년 3월 11일 (Personal Computer / Computer for Enterprise) |
| 핵심 제품 | Perplexity Computer / Personal Computer / Computer for Enterprise / Agent API |
| 가격 | Max 월 200달러(10,000 credits) / Enterprise Pro 월 40달러 / Enterprise Max 월 325달러 |
| 통합 모델 수 | 19개 (OpenAI, Anthropic, Google, xAI, NVIDIA 등) |
| 앱 통합 수 | 400개 이상 |
| 경쟁 제품 | OpenAI Operator, Anthropic Claude Computer Use |

---

## 배경 및 현황

### Perplexity의 성장 궤적

Perplexity AI는 창립 3년 만에 AI 검색 분야의 이례적 성장을 기록했다. 2023년 3월 월간 활성 사용자 200만 명에서 2026년 초 4,500만 명으로 급증했으며, ARR은 2024년 말 8,000만 달러에서 2026년 2월 약 2억 달러로 성장했다([DemandSage](https://www.demandsage.com/perplexity-ai-statistics/)). Series E-6까지 누적 투자금 15억 달러를 조달했고, 기업 가치는 212억 달러에 달한다.

![DemandSage](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260313/20260313_item_01.webp)
*출처: [DemandSage](https://www.demandsage.com/perplexity-ai-statistics/)*


2025년 5월 한 달 기준 처리 쿼리 수 7.8억 건, 일평균 3천만 건이다. 전년 대비 전체 성장률이 800%에 달하며, 인도에서만 2025년 2분기 YoY 640% 성장을 기록하는 등 국제 확장도 가속 중이다.

### 전략적 피벗의 맥락

2026년 1월 Microsoft와 3년 7억 5천만 달러 규모의 Azure 파트너십을 체결해 GPU 인프라와 다수 frontier 모델에 대한 접근권을 확보했다. 이 파트너십은 단순한 모델 이용을 넘어, 멀티모델 오케스트레이션 플랫폼으로의 전환을 위한 인프라 구축이었음이 Ask 2026 컨퍼런스에서 사후적으로 명확해졌다.

Ask 2026 컨퍼런스는 이 전략의 공개 선언이었다. 총 13개 제품과 기능이 발표되었으며, 핵심 메시지는 CEO Aravind Srinivas의 한 문장으로 요약된다.

> "전통 OS는 지시를 받지만, AI OS는 목표를 받는다."
> — Aravind Srinivas, Perplexity AI CEO

---

## 심층 분석

### 1. 기술 분석: 19개 모델 오케스트레이션 아키텍처

Perplexity Computer의 기술적 핵심은 단일 모델이 아닌 이종 멀티모델 자동 라우팅이다([Perplexity 공식 블로그](https://www.perplexity.ai/hub/blog/introducing-perplexity-computer)). 각 모델은 역할이 명확히 분담된다.

| 모델 | 역할 |
|------|------|
| Opus 4.6 | 코어 추론 엔진, 코딩 작업 |
| Gemini | 심층 리서치, 서브에이전트 생성 |
| Nano Banana (Google Gemini 2.5 Flash 기반) | 이미지 생성 |
| Veo 3.1 | 영상 제작 |
| Grok | 경량·속도 중심 작업 |
| ChatGPT (OpenAI 최신 모델) | 장문 컨텍스트 처리, 광범위 검색 |

시스템은 복잡한 목표를 입력받으면 서브태스크로 분해하고, 각 서브태스크에 가장 적합한 모델을 자동으로 배정해 병렬 실행한다. 19개 모델이 동시에 작동하며, 결과를 통합해 사용자에게 제시하는 방식이다.

#### Personal Computer 아키텍처

Personal Computer는 하드웨어가 아닌 소프트웨어다([9to5Mac](https://9to5mac.com/2026/03/11/perplexitys-personal-computer-is-a-cloud-based-ai-agent-running-on-mac-mini/)). Mac mini 위에서 항상 실행되는 앱이 브릿지 역할을 수행하며, AI 처리는 Perplexity의 보안 클라우드 서버에서 이루어진다.

![9to5Mac](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260313/20260313_item_02.webp)
*출처: [9to5Mac](https://9to5mac.com/2026/03/11/perplexitys-personal-computer-is-a-cloud-based-ai-agent-running-on-mac-mini/)*


```
[사용자 Mac mini] ← 로컬 앱(브릿지) ↔ [Perplexity 보안 클라우드 서버]
       ↓                                          ↓
   로컬 파일·앱·세션               19개 AI 모델 오케스트레이션
       ↓
Gmail / Slack / GitHub / Notion / Salesforce (24/7 연결)
```

민감한 작업은 명시적 승인이 필요하고, 모든 세션에 감사 추적과 킬스위치가 제공된다. 사용자는 인터넷을 통해 어디서든 원격 제어가 가능하다.

#### Agent API와 MCP 이탈

CTO Denis Yarats는 Ask 2026 컨퍼런스에서 Anthropic의 MCP(Model Context Protocol)에서 벗어나 전통 API와 CLI 방식으로 전환한다고 선언했다([Awesome Agents](https://awesomeagents.ai/news/perplexity-agent-api-mcp-shift/)). MCP의 문제점은 두 가지다.

![Awesome Agents](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260313/20260313_item_03.webp)
*출처: [Awesome Agents](https://awesomeagents.ai/news/perplexity-agent-api-mcp-shift/)*


첫째, 컨텍스트 윈도우 소비 과다다. 모든 도구 정의, 파라미터 스키마, 응답 형식이 모델의 작업 메모리를 잠식하며, 장기 대화에서 오버헤드가 누적된다. 둘째, 복잡한 인증 체계다.

대안인 Agent API는 2026년 2월부터 일반 제공 중이다. OpenAI 호환 문법을 사용하며 단일 API 키로 OpenAI, Anthropic, Google, xAI, NVIDIA 모델에 접근한다. 웹 검색 등 빌트인 툴이 포함되어 있어 개발자는 클라이언트 측 복잡성 없이 에이전틱 워크플로우를 구축할 수 있다([The New Stack](https://thenewstack.io/perplexity-agent-api/)).

---

### 2. 시장/비즈니스 분석: 엔터프라이즈 진출과 경쟁 구도

#### Computer for Enterprise의 포지셔닝

Perplexity는 Computer for Enterprise를 통해 Microsoft 365 Copilot, Salesforce Einstein을 직접 겨냥한다([VentureBeat](https://venturebeat.com/technology/perplexity-takes-its-computer-ai-agent-into-the-enterprise-taking-aim-at)). 핵심 연동 서비스는 다음과 같다.

**협업/생산성**: Gmail, Outlook, Slack, Notion, Linear, GitHub
**데이터/분석**: Snowflake, Databricks
**CRM/영업**: Salesforce, HubSpot

Slack 채널에서 @computer를 쿼리하면 동일한 오케스트레이션 엔진이 작동하며, 웹 인터페이스나 모바일 앱으로 대화를 이어갈 수 있다([The Register](https://www.theregister.com/2026/03/12/perplexity_extends_cloud_computer_to_enterprise/)).

엔터프라이즈 보안 기능으로는 SOC 2 Type II 준수, SAML SSO, 감사 로그, 샌드박스 쿼리 실행이 포함된다. Perplexity 자체 내부 연구 결과, 16,000건 이상의 쿼리를 분석한 4주간 실험에서 160만 달러 노동 비용 절감과 3.2년 분량의 업무 처리 효과가 보고되었다(단, 독립적 제3자 검증 미완료).

#### 경쟁사 비교

| 구분 | Perplexity Computer | Claude Computer Use | OpenAI Operator |
|------|--------------------|--------------------|-----------------|
| 모델 | 19개 이종 모델 자동 라우팅 | Anthropic 단일 모델 | GPT 단일 모델 |
| 실행 환경 | 클라우드 샌드박스 | 로컬/클라우드 | 클라우드 |
| 강점 | 사용 편의성, 멀티모델 | 자율성, 복잡한 코딩 | GPT 생태계 통합 |
| 가격 | 월 200달러(Max) | 별도 과금 | 별도 과금 |
| 엔터프라이즈 | Computer for Enterprise | Claude Enterprise | ChatGPT Enterprise |

([trysliq.com](https://www.trysliq.com/blog/perplexity-computer-vs-claude-cowork-vs-openclaw), [VentureBeat](https://venturebeat.com/technology/perplexity-launches-computer-ai-agent-that-coordinates-19-models-priced-at))

Perplexity Computer의 핵심 베팅은 단일 모델 충성이 아닌 최적 모델 자동 선택이다. 2025년 기업 현장에서 목격된 모델 분산 현상은 이 베팅이 시장 현실과 정합성이 있음을 시사한다.

---

### 3. 실전 활용 사례

#### 제품 개발 자동화
목표 '제품 사이트 런칭'을 입력하면 다음 단계가 자동 실행된다. 경쟁사 리서치(Gemini 담당) → UI 와이어프레임(Nano Banana 담당) → 백엔드 코딩(Opus 4.6 담당) → 결제 통합 → Vercel 자동 배포([The AI Corner](https://www.the-ai-corner.com/p/perplexity-computer-complete-guide)).

#### 재무 분석 리포트
P/E 비율, 성장률, 마진, 배당, 부채, 거시경제 리스크를 종합 분석한 후 장기 투자자용 웹페이지를 자동 생성한다.

#### 엔터프라이즈 운영 자동화
Slack에서 @computer 쿼리 → Snowflake 데이터웨어하우스 직접 조회 → 분석 보고서 자동 생성 → 관련 팀원에게 Slack 알림 발송.

#### Personal Computer 상시 에이전트
사용자 부재 중에도 Gmail을 모니터링하다가 특정 조건(예: VIP 클라이언트 이메일) 충족 시 자동으로 초안 작성 및 캘린더 예약 처리.

#### 실제 도입 사례
USADA(미국 반도핑 기관) 교육팀은 학습 방법론 및 스포츠 과학 인사이트 수집에 활용했으며, 법무팀은 자격증 프로그램용 연습 문제 생성에 사용했다([The AI Corner](https://www.the-ai-corner.com/p/perplexity-computer-complete-guide)).

---

## 전략적 인사이트

### 인사이트 1: AI 에이전트의 '메타 레이어' 전쟁

Perplexity Computer는 특정 AI 모델 개발이 아닌, 모든 AI 모델을 최적으로 배분하는 '메타 레이어' 포지션을 선점하려 한다. 이는 모델 개발 경쟁이 아닌 오케스트레이션 경쟁으로 전선을 이동시키는 전략이다. AWS가 클라우드 인프라 레이어를 장악한 것처럼, Perplexity는 AI 에이전트 인프라 레이어를 장악하려 한다.

### 인사이트 2: 엔터프라이즈 소프트웨어 시장의 재편 신호

단 5명의 엔터프라이즈 영업팀으로 Microsoft와 Salesforce에 도전하는 Perplexity의 전략은 제품 주도 성장(PLG) 모델이 엔터프라이즈 시장에서도 유효해지고 있음을 보여준다. 내부 ROI 데이터(4주 160만 달러 절감, 3.2년치 업무 처리)가 독립 검증을 통과한다면, 기존 엔터프라이즈 소프트웨어의 비용 정당성은 근본적으로 흔들릴 수 있다.

### 인사이트 3: 'AI PC' 경쟁의 재정의

Microsoft, Apple, 삼성이 하드웨어 기반 'AI PC'를 출시하는 동안, Perplexity는 Mac mini 위에서 실행되는 소프트웨어로 동일한 가치를 제공한다. 이는 AI PC 경쟁이 하드웨어가 아닌 소프트웨어 레이어에서 결판날 수 있음을 시사한다.

---

## 리스크 분석

### 리스크 1: 개인정보 및 데이터 보안 (심각도: 높음)

Perplexity AI는 수집 데이터의 36%를 제3자와 공유한다([pcmatic.com](https://www.pcmatic.com/blog/the-dark-side-of-perplexity-ai-privacy-risks-you-should-know/)). CEO 자신이 Comet 브라우저를 통한 사용자 행동 데이터 수집 의도를 공개 인정했으며, LayerX는 Comet 브라우저의 CometJacking 취약점을 공식 경고했다. 기업이 재무·법률·의료 등 민감 데이터를 처리할 경우, LLM 학습 재활용 가능성과 규제 위반(GDPR, HIPAA 등) 리스크가 실재한다.

**대응 방안**: 도입 전 데이터 처리 계약(DPA) 검토, 민감 데이터는 엔터프라이즈 격리 환경에서만 처리, SOC 2 Type II 감사 보고서 요청 및 검토 필수.

### 리스크 2: 규제 및 저작권 리스크 (심각도: 중간)

Perplexity는 과거 콘텐츠 무단 사용으로 미디어 업계(Britannica 등)와 법적 분쟁을 겪었다. Computer가 외부 파일과 앱에 광범위하게 접근하면서 유사 분쟁이 엔터프라이즈 환경으로 확산될 가능성이 있다.

**대응 방안**: 접근 허용 앱과 파일의 범위를 최소화하는 원칙(최소 권한 원칙) 적용, 법무팀과 함께 사용 범위 사전 검토.

### 리스크 3: 단일 공급업체 의존 리스크 (심각도: 중간)

Computer for Enterprise 도입 기업은 Perplexity의 가격 정책 변경, 서비스 장애, 사업 중단에 취약해진다. 현재 엔터프라이즈 영업팀이 5명에 불과해 대규모 기업 지원 역량이 검증되지 않았다.

**대응 방안**: 핵심 업무 프로세스는 멀티벤더 전략 유지, SLA(서비스 수준 계약) 명문화, 단계적 파일럿 도입 후 전사 확대.

---

## 결론 및 전망

Perplexity Computer는 AI 검색 스타트업이 AI 운영체제 시장을 선점하려는 가장 야심찬 시도다. 19개 이종 모델 자동 라우팅, Personal Computer를 통한 상시 로컬 에이전트, Computer for Enterprise를 통한 엔터프라이즈 업무 자동화는 각각 독립적으로도 주목할 만하지만, 세 제품이 하나의 생태계로 연결될 때 파괴력이 배가된다.

단기적으로는 2026년 중 Pro 플랜(월 20달러) 확대와 Windows 지원이 예정되어 있어 접근성이 대폭 향상될 것으로 보인다. Agent API 생태계 확장도 개발자 커뮤니티의 빠른 채택을 이끌고 있다.

장기적으로는 ARR 6억 5,600만 달러(230% 성장) 목표 달성 여부가 핵심 지표다. 이를 위해 Computer 생태계가 핵심 성장 엔진이 되어야 하며, Big Tech(Microsoft, Google, Apple)의 대응 속도와 규제 환경이 최대 변수다.

### 기업 의사결정자를 위한 액션 아이템

1. **즉시 실행**: Perplexity Personal Computer 대기 목록 등록 (https://www.perplexity.ai/personal-computer-waitlist)
2. **2주 내**: Computer for Enterprise 엔터프라이즈 파일럿 신청 및 ROI 시뮬레이션
3. **1개월 내**: 사내 데이터 거버넌스 정책 검토 — 외부 AI 에이전트에 공유 가능한 데이터 범위 명문화
4. **분기 내**: Agent API 기반 내부 자동화 파일럿 (개발팀 + 운영팀 협업)

---

## 참고 자료

| 소스 | Tier | 링크 |
|------|------|------|
| Perplexity 공식 블로그 — Introducing Computer | Tier 0 | https://www.perplexity.ai/hub/blog/introducing-perplexity-computer |
| Perplexity 공식 블로그 — Everything is Computer | Tier 0 | https://www.perplexity.ai/hub/blog/everything-is-computer |
| VentureBeat — Computer for Enterprise 분석 | Tier 1 | https://venturebeat.com/technology/perplexity-takes-its-computer-ai-agent-into-the-enterprise-taking-aim-at |
| VentureBeat — 19개 모델, 월 200달러 런칭 | Tier 1 | https://venturebeat.com/technology/perplexity-launches-computer-ai-agent-that-coordinates-19-models-priced-at |
| TechCrunch — 멀티모델 베팅 분석 | Tier 1 | https://techcrunch.com/2026/02/27/perplexitys-new-computer-is-another-bet-that-users-need-many-ai-models/ |
| 9to5Mac — Personal Computer Mac mini 구조 | Tier 1 | https://9to5mac.com/2026/03/11/perplexitys-personal-computer-is-a-cloud-based-ai-agent-running-on-mac-mini/ |
| The Next Web — 24/7 에이전트 분석 | Tier 1 | https://thenextweb.com/news/perplexity-personal-computer-enterprise |
| The Register — Enterprise 확장 | Tier 1 | https://www.theregister.com/2026/03/12/perplexity_extends_cloud_computer_to_enterprise/ |
| Awesome Agents — CTO MCP 이탈 선언 | Tier 3 | https://awesomeagents.ai/news/perplexity-agent-api-mcp-shift/ |
| DemandSage — 2026 통계 | Tier 3 | https://www.demandsage.com/perplexity-ai-statistics/ |
| The AI Corner — 19개 모델 가이드 | Tier 3 | https://www.the-ai-corner.com/p/perplexity-computer-complete-guide |
| trysliq — 경쟁사 비교 | Tier 3 | https://www.trysliq.com/blog/perplexity-computer-vs-claude-cowork-vs-openclaw |
| pcmatic — 프라이버시 리스크 | Tier 3 | https://www.pcmatic.com/blog/the-dark-side-of-perplexity-ai-privacy-risks-you-should-know/ |
| The New Stack — Agent API | Tier 3 | https://thenewstack.io/perplexity-agent-api/ |

---

*본 리포트는 공개된 정보를 기반으로 작성되었으며, Perplexity AI의 내부 데이터(ROI 수치 등)는 독립적으로 검증되지 않았다.*

<!-- nav-start -->
---

← [이전 2026-03-13](<20260313-AI-심층분석-deepseek-v4>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-03-14](<20260314-AI-심층분석-openclaw>) →
<!-- nav-end -->
