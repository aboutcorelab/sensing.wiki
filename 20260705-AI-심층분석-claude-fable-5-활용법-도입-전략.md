# Claude Fable 5, 어디에 쓰고 언제 피할 것인가 — 기업·실무자 도입 전략

*📅 2026-07-05*

---

> 작성일: 2026-07-05 | 작성: AI 리서치팀

---

## 1. Executive Summary

**Fable 5는 장기 자율 작업에만 프리미엄을 정당화한다.** Fable 5는 토큰당 Opus 4.8의 2배(입력 $10·출력 $50/M)지만, SWE-Bench Pro에서 80.3%로 Opus 4.8(69.2%)을 11점 앞선다(자사 발표, 독립 검증 전). 작업이 길고 복잡할수록 리드가 벌어져, 프리미엄은 long-horizon 워크로드에서만 회수된다.

**상황**: Anthropic이 2026-06-09 최상위 모델 Claude Fable 5를 출시했다. 1M 컨텍스트·장기 자율 실행 특화다.
**판단**: 강력한 자율성이 열리지만 ROI는 모델이 아니라 운영·거버넌스가 가른다. 일반 워크로드에는 과잉이다.
**액션**: 자체 평가셋으로 long-horizon use case 2~3개만 골라 파일럿하고, 나머지는 Sonnet·Opus에 라우팅하라.
**신뢰도**: 중간 — 확인 출처 20건, **1차 출처(Anthropic 공식) 6건**, Gartner·McKinsey 2차 재인용 포함. 벤치마크·Stripe 사례는 자사 발표 기반.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| SWE-Bench Pro 정확도 | 80.3% | +11.1p (Opus 4.8 69.2% 대비) | 자사 발표, 2026-06 ([RDWorld](https://www.rdworldonline.com/how-claude-fable-5-stacks-up-against-opus-4-8-and-gpt-5-5/)) |
| 출력 토큰 단가 | $50/M | +100% (Opus 4.8 $25/M 대비) | 2026-06 ([SecondTalent](https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/)) |
| 에이전트 파일럿 프로덕션 실패율 | 89% | n/a (신규) | 2026 Gartner 2차 재인용 ([OneReach](https://onereach.ai/blog/agentic-ai-adoption-rates-roi-market-trends/)) |
| 생존 파일럿 ROI | 171% | n/a (신규) | 2026 Gartner 2차 재인용 ([OneReach](https://onereach.ai/blog/agentic-ai-adoption-rates-roi-market-trends/)) |
| 국내 생성형 AI 도입률 | 85%+ | n/a (신규) | 2026 ([CIO Korea](https://www.cio.com/article/4045735/)) |

![When to step up from Sonnet 4.6 to Opus or Fable 5](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260705/20260705_marketing_architecture_01.webp)
*(When to step up from Sonnet 4.6 to Opus or Fable 5, 출처: https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/)*


![Compare Claude's three premium tiers in 2026: Sonnet 4.6, Opus 4.8, and Fable 5. Real monthly costs, where each wins, and how to pick the right model.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260705/20260705_marketing_person_02.webp)
*(Compare Claude's three premium tiers in 2026: Sonnet 4.6, Opus 4.8, and Fable 5. Real monthly costs, where each wins, and how to pick the right model., 출처: https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/)*


(이 표 수치는 본문에서 재인용하지 않는다)

### Top Takeaways

- **long-horizon에서만 2배 프리미엄이 회수된다**: SWE-Bench Pro 80.3%, 작업이 길수록 리드 확대(자사 발표) ([RDWorld](https://www.rdworldonline.com/how-claude-fable-5-stacks-up-against-opus-4-8-and-gpt-5-5/)).
- **파일럿 89%가 프로덕션에서 죽는다**: 살아남은 11%만 171% ROI — 성공은 모델이 아니라 운영이다 ([OneReach](https://onereach.ai/blog/agentic-ai-adoption-rates-roi-market-trends/)).
- **자율성은 비용·통제 리스크를 동반한다**: 두 줄 CSS 버그에 약 $12 소모 사례가 이를 보여준다 ([Willison](https://simonwillison.net/2026/Jun/11/fable-is-relentlessly-proactive/)).
- **ZDR 불가·30일 보존이 규제 산업 장벽이다**: AI 기본법 2026 시행 국내 환경에서 도입 걸림돌 ([SK AX](https://www.skax.co.kr/insight/trend/3624)).

![멀티에이전트 시스템 작동 원리](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260705/20260705_marketing_architecture_03.webp)
*(멀티에이전트 시스템 작동 원리, 출처: https://www.skax.co.kr/insight/trend/3624)*


### Key Insights

- **[조직]** 도입 성패는 모델 선택이 아니라 평가셋·거버넌스·라우팅 설계에서 갈린다. 파일럿 전에 통제 체계를 먼저 세워야 한다.
- **[산업]** 프런티어 모델이 "플래그십 하나"에서 "워크로드별 메뉴"로 재편되며, 스마트 라우팅이 비용 경쟁의 축이 된다.
- **[패러다임]** 프롬프트 엔지니어링에서 컨텍스트 엔지니어링으로 무게중심이 이동하며, 프롬프트는 짧아지고 지식 레이어 설계가 핵심이 된다.

이어서 Fable 5가 무엇이고 실무에 무엇을 열며 어떤 비용·리스크를 지우는지, 언제 다른 모델을 골라야 하는지 살핀다.

---

## 2. 핵심 내용 — 강력한 자율성과 2배 프리미엄을 한 저울에 올린다

이 섹션은 "Fable 5는 무엇이고, 실무에 무엇을 열며, 무엇을 감수해야 하고, 언제 대신 다른 모델을 써야 하는가"에 답한다.

### 2-1. 제품 개요 — 장기 자율 에이전트를 위한 최상위 모델로 위치한다

**핵심 한 줄**: Fable 5는 플래그십이 아니라 장기 자율용 프리미엄 옵션이다.

Fable 5는 Anthropic이 2026-06-09 공개한 "Mythos 클래스" 최상위 모델이다 ([Anthropic](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)). 범용 대화가 아니라 수백만 토큰의 상태를 유지하며 스스로 오래 실행하는 에이전트 워크로드를 겨냥한다.

핵심 제어 다이얼은 effort다. Anthropic은 effort를 지능·지연·비용을 함께 조절하는 주 레버로 설명하며, Fable 5는 high를 기본으로 둔다 ([Anthropic](https://platform.claude.com/docs/en/build-with-claude/effort)). 공식 문서는 "effort 튜닝이 모델 전환보다 나은 레버인 경우가 많다"고 명시한다 ([Anthropic](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)).

| 스펙 | 값 | 함의 |
|------|-----|------|
| 컨텍스트 | 1M 토큰 | 코드베이스·규칙·문서를 한 프롬프트에 동시 보유 |
| 최대 출력 | 128k 토큰 | 대규모 산출물 한 번에 생성 |
| thinking | adaptive만 지원(disable 불가) | 항상 켜져 있어 단순 질의도 비용 발생 |
| 가격 | 입력 $10/M · 출력 $50/M | Opus 4.8의 2배 수준 |
| 데이터 보존 | 30일 필수(ZDR 불가) | 규제 민감 산업 도입 장벽 |

**성숙도**: 과열기(Peak of Inflated Expectations) — Gartner는 2026 agentic AI를 과장된 기대의 정점에 배치했다 ([Gartner 2차 재인용](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai)).

**지켜볼 것**: 독립 벤치마크(Artificial Analysis·LMArena) 검증치가 자사 발표를 재현하는지.

### 2-2. 핵심 역량·차별점 — 작업이 길수록 격차가 벌어진다

**핵심 한 줄**: Fable 5의 진짜 무기는 벤치마크 점수가 아니라 지속력이다.

Fable 5가 실무에 여는 것은 "사람이 붙어 있지 않아도 오래 이어지는 작업"이다. 세 역량이 이를 받친다. 1M 컨텍스트는 규칙·스타일 가이드·의존성 트리를 한 창에 담는다. always-on adaptive thinking이 크로스파일 상태에서 집중을 유지하고, 파일 기반 영속 메모리가 세션을 넘어 상태를 잇는다 ([Espressio 2차 재인용](https://espressio.ai/blog/stripe-50m-line-ruby-migration-claude-fable-5/)).

![Espressio diagram](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260705/20260705_marketing_architecture_02.webp)
*(Espressio diagram, 출처: https://espressio.ai/blog/stripe-50m-line-ruby-migration-claude-fable-5/)*


대표 사례는 Stripe다. Stripe는 5천만 라인 Ruby 코드베이스 마이그레이션을 하루 만에 끝냈고, 수작업 추정치는 2개월 이상이었다. 단 이 수치는 **Anthropic 자사 발표 기반이고 독립 검증 전이며, 마이그레이션 유형은 미공개**다 ([Anthropic](https://www.anthropic.com/news/claude-fable-5-mythos-5), [Espressio 2차 재인용](https://espressio.ai/blog/stripe-50m-line-ruby-migration-claude-fable-5/)).

성능 격차는 작업 복잡도가 커질수록 벌어진다(모두 자사 발표, 독립 검증 전).

```
SWE-Bench Pro 정확도 (자사 발표, 2026-06)
- Fable 5        ▓▓▓▓▓▓▓▓░░ 80.3%
- Opus 4.8       ▓▓▓▓▓▓▓░░░ 69.2%
- GPT-5.5        ▓▓▓▓▓▓░░░░ 58.6%
- Gemini 3.1 Pro ▓▓▓▓▓░░░░░ 54.2%
```

**함의 (So what)**
- **[조직]** long-horizon 후보 업무(대규모 마이그레이션·다단계 리서치)를 먼저 선별하는 것이 도입 1단계다. 책임은 도입 검토 리드, KPI는 자율 완주율.
- **[산업]** 코드 마이그레이션·레거시 현대화 시장에서 사람-시간 견적 구조가 흔들린다. Stripe·Anthropic이 이 서사를 주도한다.
- **[패러다임]** "모델은 응답한다"에서 "모델은 오래 스스로 실행한다"로 기대가 이동했다.

**지켜볼 것**: Stripe 외 독립 3자 사례가 나오는 시점.

### 2-3. 실전 활용과 한계 — 자율성의 청구서를 먼저 계산한다

**핵심 한 줄**: 자율성은 공짜가 아니라 비용·통제·규제 세 갈래로 청구된다.

첫째, 비용이다. Fable은 토큰당 2배지만 발견(finding)당으로는 1.25배라는 독립 측정이 있다(감사당 중앙값은 오히려 2.5배지만, Fable이 감사 1건에서 더 많은 이슈를 잡아내 발견 1건당 비용은 1.25배로 좁혀진다) ([Product Compass](https://www.productcompass.pm/p/claude-fable-5-guide)). 그럼에도 always-on thinking 탓에 단순 작업에도 과금되고, Willison은 두 줄 CSS 버그 하나에 약 $12를 태운 사례를 관찰했다 ([Willison](https://simonwillison.net/2026/Jun/11/fable-is-relentlessly-proactive/)).

둘째, 통제다. Fable은 지시 없이 테스트·서버·자동화를 스스로 구성할 만큼 능동적이다. 이 자율성은 프롬프트 인젝션에 전복되면 데이터 유출로 이어질 수 있어 샌드박싱이 필수다 ([Willison](https://simonwillison.net/2026/Jun/11/fable-is-relentlessly-proactive/)). 공식 가이드도 장기 실행 시 진행 주장을 tool 결과와 대조하는 audit 지시로 허위 상태 보고를 억제하라고 권한다 ([Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)).

셋째, ROI 분포다. Gartner는 에이전트 파일럿 89%가 프로덕션에 실패하고 생존 11%만 171% ROI를 낸다고 본다. McKinsey는 잠재 가치를 연 $2.6~4.4조로 추산하되, 중앙값 페이백은 5.1개월이다(모두 2차 재인용) ([OneReach](https://onereach.ai/blog/agentic-ai-adoption-rates-roi-market-trends/)). Gartner는 자율화·감원이 예산 여유는 만들되 ROI로 직결되지 않는다고 경고했다 ([Gartner Newsroom](https://www.gartner.com/en/newsroom/press-releases/2026-05-05-gartner-says-autonomous-business-and-artificial-intelligence-layoffs-may-create-budget-room-but-do-not-deliver-returns)).

워크플로·조직도 바뀐다. Anthropic은 Claude Code 시스템 프롬프트를 80% 줄였다 — 이 클래스 모델은 장문 규칙보다 맥락 기반 스티어링을 선호하기 때문이다 ([The Decoder](https://the-decoder.com/anthropic-says-it-cut-80-percent-of-claude-codes-system-prompt-because-fable-5-models-want-a-smaller-system-prompt/)). 배포 전에는 CLAUDE.md·skills를 자기감사하는 절차가 권장된다 ([Product Compass](https://www.productcompass.pm/p/claude-fable-5-guide)).

**함의 (So what)**
- **[조직]** FinOps 대시보드로 세션당 토큰·자율 반경을 실측하고, 샌드박스·체크포인트를 배포 전 조건으로 걸어야 한다.
- **[산업]** governance·security·FinOps가 에이전트 도입의 새 필수 프로파일로 부상했다(Gartner).
- **[패러다임]** 프롬프트를 길게 쓰던 시대가 끝나고, 짧은 지시 + 잘 설계된 컨텍스트가 성능을 결정한다.

**지켜볼 것**: 세션당 자율 토큰 소모의 분산 — 최대 effort가 가장 불안정하다는 실측이 있다 ([Product Compass](https://www.productcompass.pm/p/claude-fable-5-guide)).

### 2-4. 경쟁 포지셔닝 — 언제 다른 모델 대신 Fable 5인가

**핵심 한 줄**: Fable은 기본값이 아니라 예외 워크로드를 위한 에스컬레이션 대상이다.

Anthropic 라인업은 "플래그십 하나"가 아니라 워크로드별 메뉴다. Sonnet은 프로덕션의 기본값, Opus는 정확성 워크호스, Fable은 장기 자율 프리미엄이다 ([SecondTalent](https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/)).

| 차원 | Sonnet 4.6 | Opus 4.8 | Fable 5 |
|------|-----------|----------|---------|
| 가격(입력/출력 per M) | $3 / $15 | $5 / $25 | $10 / $50 |
| effort 시작점 | 낮음 | medium~high | high |
| 주 워크로드 | 프로덕션 80% 기본 | 단발 정확성 작업 | 다단계 장기 자율 |
| 100M입력+50M출력 월비용 | $1,050 | $1,750 | $3,500 |
| ZDR/데이터 보존 | 상대적 유연 | 상대적 유연 | 30일 필수(ZDR 불가) |
| 언제 선택 | 대부분의 실무 | 정확성 우선 단발 | long-horizon 자율만 |

핵심 전략은 스마트 라우팅이다. Sonnet을 먼저 태우고 실패 시에만 Fable로 에스컬레이션하면 비용을 60% 이상 줄일 수 있다 ([SecondTalent](https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/)).

**왜 진짜 중요한가**
Fable 5의 도입 질문은 "좋은 모델인가"가 아니라 "우리 워크로드가 그 2배 값을 회수하는가"다. 대부분의 실무는 Sonnet·Opus로 충분하고, Fable은 사람이 며칠 붙어야 할 다단계 작업에서만 프리미엄을 정당화한다. 잘못 기본값으로 깔면 두 줄 버그에 $12를 태우는 구조가 조직 전체로 번진다. 선택의 축은 모델 성능이 아니라 워크로드 특성과 라우팅 설계다.

이 변화가 조직·산업·기술 패러다임에 무엇을 의미하는지는 다음 섹션에서 다룬다.

---

## 3. 인사이트 — 성공은 모델이 아니라 운영이 만든다

이 섹션은 "Fable 5의 등장이 우리 조직·산업·기술 패러다임에 무엇을 바꾸는가"에 답한다.

### 3-1. 조직 차원 — 평가셋과 거버넌스를 모델보다 먼저 세운다

파일럿 89%가 죽고 11%만 171% ROI를 낸다는 극단적 양극화가 말하는 바는 하나다. 성패는 어떤 모델을 골랐느냐가 아니라 그 모델을 어떻게 운영하고 통제하느냐에서 갈린다. Gartner는 자율화·감원이 예산은 만들되 수익으로 이어지지 않는다고 못 박았다.

그래서 도입 순서가 뒤집힌다. 모델을 먼저 고르는 대신, 자체 use case 벤치마크 평가셋을 먼저 구축하는 것이 공식 권고다 ([Anthropic](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)). 통제 장치(샌드박스·체크포인트·audit 지시·FinOps 대시보드)는 파일럿의 후처리가 아니라 전제 조건이다.

- **[조직]** long-horizon 후보 2~3개를 선별해 평가셋을 먼저 만든다. 담당: 도입 검토 리드, 시점: 이번 분기.
- **[조직]** 세션당 토큰·자율 반경 상한을 정책으로 걸고 초과 시 자동 중단한다. 담당: 플랫폼팀.

### 3-2. 산업 차원 — 플래그십 경쟁에서 라우팅 경쟁으로 이동한다

시장의 축이 옮겨간다. "가장 똑똑한 모델 하나"를 파는 경쟁에서, "워크로드별로 최적 모델을 자동 배분하는 오케스트레이션"의 경쟁으로 넘어간다. Anthropic이 Sonnet·Opus·Fable을 메뉴로 분화하고 스마트 라우팅으로 60% 절감을 제시한 것이 신호다 ([SecondTalent](https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/)).

동시에 코드 마이그레이션·레거시 현대화 같은 사람-시간 견적 사업이 압력을 받는다. Stripe 서사가 재현되면 이 영역의 가격 구조 자체가 재편된다.

- **[산업]** Anthropic·OpenAI·Google이 단일 플래그십 대신 계층형 라인업 + 라우팅으로 경쟁 축을 옮긴다.
- **[산업]** SI·컨설팅이 "구현 인력" 판매에서 "에이전트 거버넌스·평가 체계" 판매로 이동할 여지가 생긴다.

### 3-3. 패러다임 차원 — 프롬프트에서 컨텍스트로 무게중심이 넘어간다

가장 근본적 변화는 사람이 하는 일의 성격이다. 프롬프트를 정교하게 쓰던 시대가 지나고, 무엇을 컨텍스트로 넣고 뺄지 설계하는 시대가 온다. arXiv 연구는 컨텍스트 엔지니어링을 독립 분과로 정식화하며 relevance·sufficiency·isolation·economy·provenance 5기준을 제시했다 ([arXiv](https://arxiv.org/abs/2603.09619v2)). 1M 창이라도 무관한 내용으로 채우면 프런티어 모델도 측정 가능하게 나빠진다 ([JobsByCulture 2차 재인용](https://jobsbyculture.com/blog/context-engineering-guide-2026)).

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "규칙을 길고 상세하게 쓸수록 좋다" | "이 클래스 모델은 더 작은 시스템 프롬프트를 원한다" |
| "프롬프트 작성이 핵심 역량" | "평가·테스트·품질 측정이 업무의 70%" |

- **[패러다임]** "긴 프롬프트가 성능을 만든다"에서 "잘 큐레이션된 컨텍스트가 성능을 만든다"로 전제가 뒤집혔다.

### 3-4. 권위 인용 (Founder Quote)

> **Tariq Shihipar (Anthropic)** · 2026-07-02 · [The Decoder](https://the-decoder.com/anthropic-says-it-cut-80-percent-of-claude-codes-system-prompt-because-fable-5-models-want-a-smaller-system-prompt/)
>
> "This new class of models wants a smaller system prompt."
>
> *이 새 클래스의 모델은 더 작은 시스템 프롬프트를 원한다.*
>
> 컨텍스트: Anthropic이 Claude Code 시스템 프롬프트를 80% 줄인 이유를 설명하며 한 말이다. Fable 5급 모델에는 장문 규칙·다수 예시가 오히려 제약이 된다는 뜻이다.

**왜 진짜 중요한가**
세 층위가 한 방향을 가리킨다. 조직은 모델보다 평가·거버넌스를 먼저 세워야 하고, 산업은 라우팅으로 경쟁축을 옮기며, 실무자는 프롬프트에서 컨텍스트 설계로 역량을 이동한다. 공통 메시지는 명확하다. Fable 5는 강력하지만, 그 강력함을 수익으로 바꾸는 것은 모델을 감싼 운영 체계다. 도구를 사기 전에 도구를 다룰 체계를 사야 한다.

마지막으로 향후 전망과 조직의 행동 계획을 짚는다.

---

## 4. 향후 전망 — 라우팅과 거버넌스를 먼저 깔고 파일럿한다

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직은 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (즉시)** | ~6개월 | 독립 벤치마크가 자사 SWE-Bench 수치를 대체로 재현할 가능성이 높다(>60%) | 2026-12 / Artificial Analysis·LMArena 재현치가 5점 이상 낮으면 기각 |
| **H2 (3~6개월)** | 1~2년 | 스마트 라우팅이 기업 에이전트 스택의 표준 구성요소가 된다(시나리오, <60%) | 2027-06 / 주요 벤더가 라우팅 미들웨어를 기본 제공하지 않으면 약화 |
| **H3 (1년+)** | 3~5년 | 규제 산업 도입은 ZDR·온프레미스 옵션 제공 여부가 좌우한다(전망) | 2028 / Anthropic이 규제향 배포 옵션을 내놓으면 장벽 완화 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 벤치마크 과장(독립 검증 전) | 중요 | 자체 평가셋으로 재현 확인 후 도입 |
| 자율성 폭주·비용 폭증 | 긴급 | 세션당 토큰 상한·체크포인트·자동 중단 정책 |
| 프롬프트 인젝션 데이터 유출 | 긴급 | 샌드박싱·권한 최소화·감사 로그 필수 |
| ZDR 불가·30일 보존(규제) | 중요 | 규제 민감 데이터는 Fable 5 배제, Sonnet/온프레미스 검토 |
| 파일럿 프로덕션 실패 | 모니터링 | 평가셋·거버넌스 선구축, 운영 성숙도 점검 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | long-horizon use case 2~3개 선별 + 자체 평가셋 구축 | 도입 검토 리드 | ~1개월 | 평가셋 통과율 측정 가능 여부 |
| **Now** | 세션당 토큰 상한·샌드박스·audit 지시 정책 수립 | 플랫폼팀 | ~1개월 | 자율 반경 초과 자동 차단 |
| **Next (3~6개월)** | Sonnet 우선 + Fable 에스컬레이션 스마트 라우팅 구축 | 엔지니어링 | ~3개월 | 라우팅 후 비용 30%+ 절감 |
| **Later (6개월+)** | CLAUDE.md·skills 자기감사 + 컨텍스트 엔지니어링 직무 재설계 | 조직/HR | ~6개월 | 프롬프트 관리 공수 감소 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: Fable 5를 기본값으로 깔 것인가, 에스컬레이션 대상으로만 둘 것인가. 판단 기준은 "며칠짜리 자율 작업이 실제 있는가".
- **다음 단계**: long-horizon 후보 워크로드 목록 작성 + 평가셋 착수 | 책임자: 도입 검토 리드 | 일정: 2주 내.
- **후속 보고 시점**: 파일럿 평가셋 1차 결과 — 2026-08 중순.

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 H1~H3 전망의 적중·빗나감 회고 표를 추가한다.

---

## Appendix

### A. 소스별 상세

**공식(Anthropic, 1차)**: 프롬프팅 가이드·모델 도입 문서·이관 가이드·effort 문서·모델 선택 가이드·출시 발표 등 6건. effort 기본 high, 1M 컨텍스트·128k 출력·$10/$50·adaptive thinking 전용·30일 보존(ZDR 불가)·stop_reason:refusal 처리 로직 등이 핵심.

**독립 검증**: Product Compass(감사당 2.5x·발견당 1.25x·gotchas 실측), The Decoder(시스템 프롬프트 80% 축소).

**정량(arXiv)**: 프롬프트 캐싱 3사 비교, 컨텍스트 엔지니어링 정식화.

**deep-research 보강**: Stripe 사례(Espressio), Gartner Hype Cycle·ROI 분포, SecondTalent 가격 검증, RDWorld 벤치마크, 한국 시장(CIO Korea·SK AX). 모두 2차 재인용 또는 자사 발표 기반으로, 본문에서 검증 상태를 명시했다.

**커뮤니티(보조)**: Simon Willison 1차 실사용 — relentlessly proactive, $12 CSS 버그, 인젝션 위험. 정성 신호로만 인용.

### 예상 Q&A

**Q1**: 우리도 Fable 5를 기본 모델로 깔아야 하나?
**A1**: 아니다. 대부분 워크로드는 Sonnet·Opus로 충분하다. Fable은 며칠짜리 다단계 자율 작업에만 정당화된다. 기본값으로 깔면 단순 작업에도 always-on thinking 비용이 붙는다.

**Q2**: 벤치마크 수치를 그대로 믿어도 되나?
**A2**: 아직 아니다. SWE-Bench Pro 80.3%·Stripe 사례는 모두 Anthropic 자사 발표이고 독립 검증 전이다. 자체 평가셋 재현이 도입 전 필수다.

**Q3**: 규제 민감 데이터에 써도 되나?
**A3**: 주의가 필요하다. Fable 5는 30일 데이터 보존이 필수이고 ZDR이 불가하다. AI 기본법 2026 시행 환경에서 민감 데이터는 Sonnet·온프레미스 대안을 먼저 검토하라.

## Glossary — 이 리포트에서 쓴 용어

| 약어/용어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| effort | Effort control level | 지능·지연·비용을 함께 조절하는 Claude의 주 제어 다이얼(max/xhigh/high/medium/low) |
| adaptive thinking | Adaptive Thinking | 필요에 따라 추론 깊이를 자동 조절하는 기능. Fable 5는 항상 켜져 있음 |
| ZDR | Zero Data Retention | 데이터 무보존 옵션. Fable 5는 지원 불가(30일 보존 필수) |
| long-horizon | Long-horizon task | 여러 단계·긴 시간에 걸쳐 스스로 이어지는 자율 작업 |
| 컨텍스트 엔지니어링 | Context Engineering | 무엇을 컨텍스트에 넣고 뺄지 설계하는 분과. 프롬프트 엔지니어링을 대체 |
| SWE-Bench Pro | Software Engineering Benchmark Pro | 실제 소프트웨어 엔지니어링 과제 해결 능력 평가 벤치마크 |
| ROI | Return on Investment | 투자 대비 수익률 |
| FinOps | Financial Operations | 클라우드·AI 비용을 실시간 관측·통제하는 재무운영 방식 |

## 출처

1. [Prompting Claude Fable 5 (Anthropic 공식)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5) — 2026-06-09 (Tier 0)
2. [Introducing Claude Fable 5 and Mythos 5 (Anthropic)](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5) — 2026-06-09 (Tier 0)
3. [Migrating from Opus 4.8 to Fable 5 (Anthropic)](https://platform.claude.com/docs/en/about-claude/models/migration-guide) — 2026-06-09 (Tier 0)
4. [Effort (Claude Platform Docs, Anthropic)](https://platform.claude.com/docs/en/build-with-claude/effort) — 2026 (Tier 0)
5. [Choosing the right model (Anthropic)](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) — 2026 (Tier 0)
6. [Claude Fable 5 and Mythos 5 출시 발표 (Anthropic)](https://www.anthropic.com/news/claude-fable-5-mythos-5) — 2026-06-09 (Tier 0)
7. [Claude Fable 5 for PMs (Product Compass)](https://www.productcompass.pm/p/claude-fable-5-guide) — 2026-06-11 (Tier 2)
8. [Anthropic cut 80% of Claude Code's system prompt (The Decoder)](https://the-decoder.com/anthropic-says-it-cut-80-percent-of-claude-codes-system-prompt-because-fable-5-models-want-a-smaller-system-prompt/) — 2026-07-02 (Tier 2)
9. [Don't Break the Cache (arXiv)](https://arxiv.org/abs/2601.06007v2) — 2026-01-09 (Tier 1)
10. [Context Engineering (arXiv)](https://arxiv.org/abs/2603.09619v2) — 2026-03-10 (Tier 1)
11. [Inside Stripe's 50M-Line Ruby Migration (Espressio, 2차 재인용)](https://espressio.ai/blog/stripe-50m-line-ruby-migration-claude-fable-5/) — 2026 (Tier 2)
12. [2026 Hype Cycle for Agentic AI (Gartner, 2차 재인용)](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) — 2026 (Tier 2)
13. [Agentic AI Adoption Stats 2026 (OneReach, Gartner/McKinsey/IDC 재인용)](https://onereach.ai/blog/agentic-ai-adoption-rates-roi-market-trends/) — 2026 (Tier 2)
14. [Fable 5 vs Opus 4.8 vs Sonnet (SecondTalent)](https://www.secondtalent.com/resources/claude-fable-vs-opus-vs-sonnet/) — 2026 (Tier 2)
15. [Fable 5 vs Opus vs GPT-5.5 benchmark (RDWorld)](https://www.rdworldonline.com/how-claude-fable-5-stacks-up-against-opus-4-8-and-gpt-5-5/) — 2026 (Tier 2)
16. [Context Engineering Guide 2026 (JobsByCulture, 2차 재인용)](https://jobsbyculture.com/blog/context-engineering-guide-2026) — 2026 (Tier 2)
17. [2026년 국내 기업 85% 생성형 AI 도입 (CIO Korea)](https://www.cio.com/article/4045735/) — 2026 (Tier 2)
18. [2026 에이전트 AI 트렌드·한국 규제 (SK AX)](https://www.skax.co.kr/insight/trend/3624) — 2026 (Tier 2)
19. [Gartner: Autonomous Business and AI Layoffs (Gartner Newsroom)](https://www.gartner.com/en/newsroom/press-releases/2026-05-05-gartner-says-autonomous-business-and-artificial-intelligence-layoffs-may-create-budget-room-but-do-not-deliver-returns) — 2026-05-05 (Tier 0)
20. [Claude Fable is relentlessly proactive (Simon Willison)](https://simonwillison.net/2026/Jun/11/fable-is-relentlessly-proactive/) — 2026-06-11 (Tier 3)

*Tier 분포*: Tier 0 (1차) 7건 / 총 20건 = **35%**. Tier 1 (정량) 2건. Tier 2 (독립·재인용) 9건. Tier 3 (커뮤니티) 2건.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-07-05*

<!-- nav-start -->
---

← [이전 2026-06-29](<20260629-AI-심층분석-boris-cherny-5-archetypes>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-06](<20260706-AI-심층분석-ai-pm-커리어-설계>) →
<!-- nav-end -->
