# OpenRouter — 통합 LLM 게이트웨이 심층 분석

*📅 2026-05-27*

---

> 작성일: 2026-05-27 | 작성: AI 리서치팀

## 1. Executive Summary — OpenRouter가 "통합 API + BYOK 1M 무료"로 LLM 게이트웨이의 디폴트가 됐다

**상황**: OpenRouter는 2026-05-26 CapitalG 리드 **Series B $113M**을 발표했고, 주간 처리 토큰이 25T(월 100T)로 6개월 만에 5배 늘었다.
**판단**: 단일 OpenAI 호환 API로 400+ 모델·60+ 프로바이더를 묶고, BYOK(Bring Your Own Key) 1M req/월 무료를 풀어 **유료 가맹**과 **무료 BYOK** 두 갈래 진입을 동시에 잡았다.
**액션**: 모델 비교·폴백·멀티 벤더 라우팅이 필요한 조직은 OpenRouter를 1차 게이트웨이로 PoC(Proof of Concept, 개념 검증)한다. 인프라 통제·가드레일이 1급 조건이면 LiteLLM/Portkey도 함께 평가한다.
**신뢰도**: 높음 — OpenRouter 공식 발표·Sacra·Yahoo Finance·PitchBook 4건과 [Gartner 2026 Hype Cycle for Agentic AI](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai)로 시장 맥락 교차 검증.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | 기준/출처 |
|------|------|----------|
| 처리 규모 | **월 100T (주 25T)** · 연 약 1 quadrillion 토큰(annualized) · 6개월 5배 성장 | 2026-05, [Menlo VC](https://menlovc.com/perspective/openrouter-now-processes-more-than-a-quadrillion-tokens-a-year/) · [OpenRouter PR](https://finance.yahoo.com/sectors/technology/articles/openrouter-raises-113-million-capitalg-131500093.html) |
| 사용자·카탈로그 | **8M+** 사용자 · **400+ 모델 / 60+ 프로바이더** · 단일 OpenAI 호환 API | 2026-05, [openrouter.ai](https://openrouter.ai/) |
| 수수료·BYOK | pay-as-you-go **5.5%** / BYOK **1M req/월 무료** (초과 5%) · Free Tier 25+ 모델·50 req/일 | 2026, [OpenRouter Pricing](https://openrouter.ai/pricing) |
| 펀딩 누계 | **Seed+A $40M** (2025-06, a16z·Menlo) → **Series B $113M** (2026-05-26, CapitalG 리드 + NVIDIA·MongoDB·Snowflake·Databricks Ventures) | 2026, [Yahoo](https://finance.yahoo.com/sectors/technology/articles/openrouter-raises-113-million-capitalg-131500093.html) · [NFTgators](https://www.nftgators.com/a16z-and-menlo-ventures-co-lead-40m-series-a-for-ai-startup-openrouter/) |
| 매출·밸류 | ARR(Annual Recurring Revenue, 연간반복매출) **약 $50M** (25/10 $10M → 5배) · valuation **$1.3B** (1년 2배+) | 2026, [Sacra](https://sacra.com/c/openrouter/) · [TechCrunch](https://techcrunch.com/2026/05/26/openrouter-more-than-doubles-valuation-to-1-3b-in-a-year/) |

![[핵심 내용] Transparent pricing for OpenRouter. Pay only for what you use with access to 400+ AI models. Free tier, Pay-as-you-go, and Enterprise plans available.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_marketing_key_content_01.webp)
*[핵심 내용] Transparent pricing for OpenRouter. Pay only for what you use with access to 400+ AI models. Free tier, Pay-as-you-go, and Enterprise plans available.*
*출처: [Pricing | OpenRouter](https://openrouter.ai/pricing)*


![[인물] Human-in-the-Loop Tools for the Agent SDK](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_marketing_person_02.webp)
*[인물] Human-in-the-Loop Tools for the Agent SDK*
*출처: [OpenRouter](https://openrouter.ai/)*


![[인물] The unified interface for LLMs. Find the best models & prices for your prompts](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_marketing_person_01.webp)
*[인물] The unified interface for LLMs. Find the best models & prices for your prompts*
*출처: [OpenRouter](https://openrouter.ai/)*


**핵심 트렌드 3줄** (단정문 + 수치)
- **단일 API + 멀티 프로바이더가 산업 표준이 되고 있다** — 400+ 모델·60+ 프로바이더를 OpenAI SDK 호환 인터페이스로 묶고, 한 프로바이더 장애 시 다른 프로바이더로 자동 폴백한다.
- **BYOK 무료 100만이 시장 진입 장벽을 낮췄다** — 자기 API 키를 가진 사용자는 매달 1M req까지 무료, 그 후 5% 수수료라 단가 부담이 다른 게이트웨이 대비 가볍다.
- **자본·인프라·데이터가 동시에 따라붙었다** — CapitalG 리드 Series B에 NVIDIA NVentures·MongoDB·Snowflake·Databricks Ventures 등이 합류해 엔터프라이즈 진입을 빠르게 받을 인프라가 갖춰졌다.

---

## 2. 제품 구조 — 라우팅 정책이 단일 API의 진짜 가치다

**성숙도**: 회복기(Slope of Enlightenment), 안정기까지 6~12개월(H1)

**핵심 데이터**: OpenAI SDK 호환 인터페이스 하나로 60+ 프로바이더의 400+ 모델에 접근하되, 진짜 가치는 **요청 단위로 라우팅 정책을 선언**할 수 있다는 점이다([OpenRouter Docs — Provider Routing](https://openrouter.ai/docs/guides/routing/provider-selection)). 기본은 **가격 가중치 부하 분산**: 직전 30초간 안정한 프로바이더 중 저가 옵션을 **역제곱(1/3² = 1/9) 가중치**로 선택. 한 프로바이더 실패 시 다른 프로바이더로 자동 폴백한다. 카탈로그 수치는 [Key Metrics](#한눈에-보는-핵심-지표) 참조.

### 2-1. 라우팅 컨트롤 매트릭스 — 코드 한 줄로 정책을 바꾼다

| 컨트롤 | 동작 |
|--------|------|
| `sort: price / throughput / latency` | 부하 분산을 끄고 해당 기준 1위 프로바이더부터 시도 |
| `:nitro` (모델명 접미) | `sort=throughput` 단축어 — tokens/sec 최대 우선 |
| `:floor` (모델명 접미) | `sort=price` 단축어 — 최저가 우선 |
| `preferred_min_throughput`, `preferred_max_latency` | 5분 롤링 윈도우 기반 p50/p75/p90/p99 임계. 미달은 deprioritize, 폴백으로만 유지 |
| `order`, `allow_fallbacks` | 특정 프로바이더 시퀀스 강제. `allow_fallbacks=false`면 명시한 프로바이더만 시도 |
| `only` / `ignore` | 화이트리스트·블랙리스트 (계정 설정 + 요청 설정 병합) |
| `data_collection: "deny"`, `zdr: true` | 프롬프트 로깅·학습 활용 프로바이더 차단, Zero Data Retention 엔드포인트만 |
| `require_parameters`, `enforce_distillable_text` | 요청 파라미터 미지원·증류 금지 모델 자동 제외 |
| `quantizations: [int4/int8/fp8/fp16/bf16/fp32]` | 양자화 정밀도 필터 |
| `max_price` | 백만 토큰당 상한 가격 (프롬프트/완료 분리) |

### 2-2. 가격·성능 동시 필터링 — 진짜 차별점

`partition: "none"` + 성능 임계를 조합하면 **여러 모델 fallback 체인 안에서 p90 처리량 ≥ 50 tokens/s를 만족하는 최저가 옵션**을 자동으로 찾는다. 사내 SLA(서비스 수준 협약)와 비용 동시 만족이 한 API 호출로 가능해진다.

### 2-3. 최근 5월 출시 (2026)
- **2026-05-08**: Agent SDK용 Human-in-the-Loop 도구 — 에이전트 흐름에 사람 승인 게이트
- **2026-05-07**: 모든 모델에 일관된 웹 검색·Fetch 지원 — 모델별 도구 차이를 게이트웨이가 흡수
- **2026-05-04**: GPT-5.5 가격 분석 공유
- 추가: **Presets** — LLM 설정(라우팅·시스템 프롬프트·파라미터)을 코드에서 분리해 웹 콘솔에서 관리, 코드는 preset 이름만 참조

**[함의]** "모델 스위칭 비용 0"보다 한 단계 깊다 — **라우팅 정책을 코드 라인이 아니라 데이터로 다룬다**. 비용·성능·데이터 정책이 한 객체로 선언되고, 모델·프로바이더는 그 안에서 자동 선택된다. 멀티 벤더·SLA·데이터 거버넌스를 동시에 묶을 수 있는 인터페이스다.

**지켜볼 것**: 한국 리전 엣지 노드 추가 여부, Anthropic·OpenAI 신규 모델 게이트웨이 반영 속도(48h 내), Presets 협업·승인 흐름 강화 여부.

---

## 3. 가격 — 5.5% 플랫폼 수수료와 BYOK 1M/월 무료가 두 갈래 진입 전략이다

**성숙도**: 회복기, 가격 안정화 6~12개월(H1)

**데이터 근거**: 두 가지 진입 모델이 공존한다.

| 진입 모델 | 단가·한도 | 적용 시나리오 |
|----------|----------|--------------|
| **Pay-as-you-go (게이트웨이 키)** | 플랫폼 수수료 **5.5%** + 프로바이더 정가 | OpenRouter 크레딧으로 결제, 단일 청구 |
| **BYOK (자기 키)** | **월 1M req 무료**, 초과 시 5% 수수료. 자기 키로 프로바이더에 직접 결제 | 이미 Anthropic·OpenAI 등 직계약 있는 조직, 게이트웨이 부가가치만 사용 |
| **Free Tier** | 25+ 무료 모델, **50 req/일** ($10 충전 시 1000 req/일 상향) | 평가·취미·소규모 PoC |

펀딩·매출·BYOK 정책 출처는 [Key Metrics](#한눈에-보는-핵심-지표) 마지막 두 행 참조.

**[함의]** 자기 키가 있으면 사실상 게이트웨이 부가가치(폴백·라우팅·관측)를 **거의 무료**로 받는다. 단가 부담은 5.5%로 낮은 편이고, 이미 직계약을 갖춘 엔터프라이즈는 BYOK로 lock-in 위험을 회피하면서 멀티 벤더 운영을 즉시 얹을 수 있다.

**지켜볼 것**: BYOK 1M 한도 정책의 지속성(Series B 이후 변동 가능), 5.5% 수수료의 향후 조정.

---

## 4. 경쟁 구도 — LiteLLM·Portkey·Helicone이 결을 달리하며 분기한다

**성숙도**: 과열기(Peak of Inflated Expectations) — [Gartner 2026 Hype Cycle](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) 분류 내 AI 게이트웨이/플랫폼.

**데이터 근거 — 4종 비교**

| 도구 | 모델 | 강점 | 약점 |
|------|------|------|------|
| **OpenRouter** | 매니지드 클라우드, 5.5% 수수료, BYOK 1M 무료 | 즉시 사용, 400+ 모델·폴백·엣지 | 매니지드 lock-in 일부, 자체 호스팅 불가 |
| **LiteLLM** | 오픈소스 자체 호스팅 | 수수료 0, 인프라 완전 통제, 100+ 프로바이더 | 운영 비용 자기 부담 (~월 $20~50 VPS), 가시성 별도 |
| **Portkey** | 매니지드 + 오픈소스 (2026-03 Apache 2.0) | 가드레일·PII 마스킹·jailbreak 탐지·감사 로그 | 월 $49~ 플랫폼 비용, 모델 카탈로그 OpenRouter보다 좁음 |
| **Helicone** | 매니지드 가벼운 프록시 | 관측·비용 추적·로깅 1급, 어떤 프로바이더에도 부착 가능 | 라우팅은 보조 — OpenRouter 대체 아닌 보완재 |

기업 AI 에이전트 도입률·전망은 [Gartner](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) 자료 참조 — 17% 도입·42% 12개월 예정·27년말 40% 프로젝트 취소 전망.

**[함의]** 도구 선택은 단일 축이 아니라 4축으로 갈린다. (1) 운영 통제 — LiteLLM, (2) 가드레일·안전 — Portkey, (3) 관측·로깅 — Helicone, (4) 매니지드 편의·모델 다양성 — OpenRouter. 사내 정책·규모·인력이 결정 변수다.

**지켜볼 것**: Portkey 오픈소스의 카탈로그 확장 속도, AWS Bedrock·Vercel AI Gateway 등 클라우드 1차 사업자 진입.

---

## 5. 결정 — 매니지드 편의가 필요하면 OpenRouter, 통제·가드레일이 필요하면 대안 선택

**Three Horizons 전망**

- **H1 (~6개월)**: OpenRouter BYOK로 사내 멀티 모델 라우팅 PoC 1건 (Anthropic + Google + OpenAI 동일 워크플로 비교). 자기 API 키 활용, 단가 부담 ~0.
- **H2 (1~2년)**: 사내 AI 게이트웨이 표준 결정. 가드레일·감사 요건이 강한 부서엔 Portkey 병용 검토. 자체 호스팅 필요 부서엔 LiteLLM.
- **H3 (3~5년)**: AWS Bedrock·Vercel AI Gateway·하이퍼스케일러 1차 사업자가 합류한 시장에서 OpenRouter의 매니지드 우위 지속 여부 추적.

**[전망]** 2027년까지 사내 LLM 호출의 절반 이상이 게이트웨이 경유로 갈 가능성이 높다. 단, Gartner는 27년말까지 에이전트 프로젝트 **40%가 비용·가치·리스크 통제 미흡으로 취소**될 것으로 봐, PoC에서 폴백 성공률·단가·로그 완결성을 측정 가능 형태로 잡지 않으면 같은 운명을 따른다.

### 리스크 — 대응 병기

| 리스크 | 대응 |
|--------|------|
| 매니지드 lock-in (게이트웨이 의존) | BYOK 모드 우선, 모델 호출 코드는 OpenAI SDK 호환 — 자체 호스팅 LiteLLM으로 1주일 내 마이그레이션 가능 |
| 데이터 정책 위반 (민감 프롬프트 노출) | OpenRouter 화이트리스트(신뢰 프로바이더만) + 자사 분류기로 사전 마스킹 |
| 폴백 품질 차이 (대체 모델 정확도) | 폴백 정책에 모델 동등성 기준 명시, 통과율 측정 |
| 가격 변동(5.5% 수수료 조정) | BYOK 비중을 50%+ 유지해 노출 최소화 |

### 행동 요청 (CTA)
- **다음 단계**:
  1. OpenRouter BYOK 1M 무료로 멀티 모델 라우팅 PoC. Anthropic·OpenAI·Gemini 동일 태스크 통과율·지연·비용 측정. **책임자**: AI 도입 담당. **일정**: 2주.
  2. 데이터 정책(화이트리스트·로깅·감사) 초안 — 민감 워크플로는 Portkey 가드레일 병용 평가. **일정**: 4주.
  3. LiteLLM 자체 호스팅 옵션 백업 계획 — 게이트웨이 lock-in 회피용 매뉴얼. **일정**: 4주.
- **후속 보고 시점**: 2026-06-24 (PoC 1차 결과)

## 출처

1. [OpenRouter 공식 — openrouter.ai](https://openrouter.ai/) — 2026-05
2. [OpenRouter Pricing](https://openrouter.ai/pricing) — 2026
3. [OpenRouter — 1M Free BYOK Announcement](https://openrouter.ai/announcements/1-million-free-byok-requests-per-month) — 2025-10
4. [OpenRouter Raises $113M Series B (Yahoo Finance)](https://finance.yahoo.com/sectors/technology/articles/openrouter-raises-113-million-capitalg-131500093.html) — 2026-05-26
5. [Sacra — OpenRouter revenue, valuation & funding](https://sacra.com/c/openrouter/) — 2026
6. [Portkey vs LiteLLM vs OpenRouter (PkgPulse)](https://www.pkgpulse.com/guides/portkey-vs-litellm-vs-openrouter-llm-gateway-2026) — 2026
7. [Best LLM Gateways 2026 — Braintrust](https://www.braintrust.dev/articles/best-llm-gateways-2026) — 2026
8. [Gartner 2026 Hype Cycle for Agentic AI](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) — 2026

![[핵심 내용] Portkey vs LiteLLM vs OpenRouter compared for LLM routing in 2026. Provider fallbacks, cost control, observability, self-hosting, and unified API f...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_marketing_key_content_03.webp)
*[핵심 내용] Portkey vs LiteLLM vs OpenRouter compared for LLM routing in 2026. Provider fallbacks, cost control, observability, self-hosting, and unified API f...*
*출처: [Portkey vs LiteLLM vs OpenRouter: LLM Gateway 2026](https://www.pkgpulse.com/guides/portkey-vs-litellm-vs-openrouter-llm-gateway-2026)*


![[핵심 내용] Compare top LLM gateways: Braintrust Gateway, OpenRouter, LiteLLM, Helicone, Inworld Router, and Portkey.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260527/20260527_marketing_key_content_02.webp)
*[핵심 내용] Compare top LLM gateways: Braintrust Gateway, OpenRouter, LiteLLM, Helicone, Inworld Router, and Portkey.*
*출처: [6 best LLM gateways for developers in 2026 - Articles - Braintrust](https://www.braintrust.dev/articles/best-llm-gateways-2026)*


---
*본 리포트는 AI 리서치팀이 발행했다.*
*생성 날짜: 2026-05-27*

<!-- nav-start -->
---

← [이전 2026-05-26](<20260526-AI-심층분석-multi-agent-subagent>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-05-29](<20260529-AI-심층분석-claude-opus-4-8>) →
<!-- nav-end -->
