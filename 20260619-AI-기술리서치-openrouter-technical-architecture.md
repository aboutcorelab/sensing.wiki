# OpenRouter 기술 특성 — LLM 추론을 위한 통합 라우팅 게이트웨이의 동작 원리

*📅 2026-06-19 · 🔖 OpenRouter, LLM게이트웨이, 추론라우팅, API, BYOK, 프롬프트캐싱, 멀티벤더*

---

## 1. Executive Summary

OpenRouter는 단일 OpenAI 호환 엔드포인트 뒤에서 모델과 제공자를 두 계층으로 분리해 라우팅하는 추론 게이트웨이다.

- 상황: OpenRouter는 400개 이상 모델과 60개 이상 추론 제공자를 하나의 API로 묶고, 요청마다 어떤 모델·어떤 제공자가 응답할지 자동 결정한다 [S-01][S-06][S-09].
- 판단: 핵심 기술은 (1) OpenAI 스키마로의 요청·응답 정규화 (2) 모델 라우팅과 제공자 라우팅의 분리 (3) 30초 장애 창 + 가격 역제곱 가중 로드밸런싱 (4) 캐싱·BYOK 패스스루다 [S-02][S-03][S-05][S-06].
- 액션: 멀티벤더 가용성과 비용 최적화가 필요하면 도입 가치가 크나, 게이트웨이 자체가 단일 장애점이 될 수 있어 중요 경로에는 폴백 설계를 병행한다 [S-04].
- 신뢰도: 높음 — 1차 출처가 OpenRouter 공식 문서·블로그 8건(Tier 0)이며, 규모·밸류에이션은 TechCrunch·Sacra로 교차 확인했다. 단, 약 25ms 오버헤드 등 일부 수치는 제3자 분석 인용이다 [S-08][S-09][S-11].

### Key Metrics

| 지표 | 값 | Δ / 비고 | 출처 | IRL |
|------|-----|----------|------|-----|
| API 호환 | OpenAI Chat Completions, `POST /api/v1/chat/completions` | 드롭인 교체 | [S-01] | 9 |
| 모델·제공자 | 400+ 모델 / 60+ 제공자 | — | [S-06][S-09] | 9 |
| 처리 규모 | 주당 25조 토큰 | 6개월 전 대비 5배 | [S-09] | 9 |
| 사용자 | 250만+ | — | [S-09] | 9 |
| 장애 감지 창 | 최근 30초 무장애 제공자 우선 | — | [S-02][S-04] | 9 |
| 로드밸런싱 가중 | 가격 역제곱 (1/p²) | $1 vs $3 → 9배 선호 | [S-02] | 9 |
| 성능 통계 창 | 5분 롤링, p50/p75/p90/p99 | — | [S-02] | 9 |
| 캐시 읽기 단가 | 원가의 0.25~0.50배 | — | [S-05] | 9 |
| BYOK 수수료 | 5% (월 100만 요청까지 무료) | — | [S-06][S-07] | 9 |
| 게이트웨이 오버헤드 | 약 25ms (제3자 분석) | — | [S-11] | 7 |
| 밸류에이션 | 13억 달러 (2026-05) | 1년 새 2배 | [S-08][S-09] | — |

> IRL = Implementation Readiness Level(구현 성숙도, 1~9). OpenRouter의 핵심 라우팅·캐싱·BYOK 기능은 대규모 상용 운영 환경에서 검증되어 IRL 9에 해당한다. 약 25ms 오버헤드는 공식 수치가 아닌 제3자 측정이라 IRL 7로 낮춰 표기했다 [S-11].

### Top Findings

1. OpenRouter는 모델을 바꾸는 결정(모델 라우팅)과 제공자를 바꾸는 결정(제공자 라우팅)을 독립된 두 계층으로 분리한다. 제공자 페일오버는 기본 활성, 모델 폴백은 옵트인이다 [S-03][S-04].
2. 기본 로드밸런싱은 최근 30초 무장애 제공자를 우선한 뒤, 가격의 역제곱으로 가중해 저가 제공자를 확률적으로 더 자주 시도한다 [S-02].
3. 프롬프트 캐싱은 제공자별 방식(암묵/명시)을 그대로 패스스루하며, 캐시 적중을 위해 동일 제공자로 묶는 sticky routing을 적용한다 [S-05].

## 2. Background & Context

OpenRouter는 "수백 개 AI 모델을 단일 엔드포인트로 접근하면서 폴백과 비용 최적화를 자동 처리"하는 통합 API로 정의된다 [S-01]. 등장 배경은 모델 공급의 파편화다. OpenAI·Anthropic·Google·DeepSeek 등 제공자마다 인증·스키마·파라미터·가용성이 달라, 멀티모델 애플리케이션은 N개 통합을 각각 유지해야 했다. OpenRouter는 이 N:N 문제를 클라이언트가 게이트웨이 하나만 호출하는 1:N 구조로 바꾼다 [S-01][S-06].

규모 면에서 OpenRouter는 실험 단계를 넘어선다. 주당 25조 토큰을 처리하며 이는 6개월 전의 약 5배다 [S-09]. 사용자는 250만 명을 넘고, 400개 이상 모델과 60개 이상 제공자를 중개한다 [S-06][S-09]. 2026년 5월 CapitalG(구글 성장 펀드)가 주도한 1억 1,300만 달러 시리즈 B로 밸류에이션이 13억 달러에 도달해 1년 새 약 2배가 됐다 [S-08][S-09]. 수익 모델은 추론 지출 위에 약 5%를 더하는 구조다 [S-09].

왜 진짜 중요한가: 게이트웨이가 추론 시장의 결제·라우팅 길목을 차지하면, 개별 모델의 가격·가용성 변동을 흡수하는 완충 계층이 된다. 이 계층의 동작 원리를 이해해야 의존 리스크와 최적화 여지를 동시에 판단할 수 있다.

## 3. Technical Deep Dive

### 3.1 아키텍처 — OpenAI 호환 정규화 계층

OpenRouter의 일차 엔드포인트는 `https://openrouter.ai/api/v1/chat/completions`이며 OpenAI 표준 포맷을 따른다 [S-01]. 인증은 `Authorization: Bearer <OPENROUTER_API_KEY>` 헤더로 하고, 앱 식별용으로 `HTTP-Referer`·`X-OpenRouter-Title`을 선택 전달한다 [S-01]. OpenAI SDK의 드롭인 교체로 동작하므로, 기존 코드에서 base URL과 키만 바꾸면 400개 이상 모델에 접근한다 [S-01].

핵심은 정규화다. 제공자마다 다른 요청·응답 스키마를 OpenAI Chat Completions 형태로 통일해, 클라이언트는 `model` 슬러그만 바꿔 이종 모델을 호출한다 [S-01][S-06]. 모델 목록은 `GET /api/v1/models`로 조회한다 [S-01].

```
[클라이언트] --OpenAI 스키마--> [OpenRouter 엣지 게이트웨이]
                                  │  1) 정규화(스키마 통일)
                                  │  2) 모델 라우팅(어떤 모델?)
                                  │  3) 제공자 라우팅(어떤 제공자?)
                                  │  4) 캐싱·BYOK 패스스루
                                  ▼
        ┌───────────────┬───────────────┬───────────────┐
     [제공자 A]       [제공자 B]       [제공자 C]   … 60+ 제공자
   (동일 모델의 여러 제공자 = 제공자 라우팅 대상)
```

제3자 분석은 이 게이트웨이가 엣지 배포로 약 25ms 오버헤드만 추가한다고 보고하나, 이는 공식 수치가 아니다 [S-11].

### 3.2 두 계층 라우팅 — 모델 결정과 제공자 결정의 분리

OpenRouter 설계의 중심은 "모델 라우팅"과 "제공자 라우팅"을 독립된 두 결정으로 분리한 것이다 [S-03]. 모델 라우팅은 어떤 모델이 답할지를, 제공자 라우팅은 그 모델을 누가 서빙할지를 정한다. 모든 설정 옵션이 둘 중 한 계층에 매핑되므로, 문제가 생겼을 때 어느 계층을 손볼지 명확하다 [S-03].

모델 라우팅에는 두 방식이 있다. 첫째, Auto Router(`openrouter/auto`)는 NotDiamond 기반으로 프롬프트 특성에 따라 "강한 모델 회전 집합"에서 하나를 고른다 [S-03]. `cost_quality_tradeoff` 파라미터는 0~10(기본 7)으로, 0이면 가장 유능한 모델, 10이면 가장 저렴한 모델로 기운다 [S-03]. `allowed_models`로 `anthropic/*` 같은 와일드카드 제약을 건다 [S-03]. 둘째, `models` 배열로 우선순위 폴백을 지정하면, 앞 모델이 컨텍스트 길이 초과·모더레이션 거부·레이트리밋·다운타임으로 실패할 때 다음 모델로 넘어간다 [S-03][S-04]. 과금은 실제로 실행된 모델에만 적용된다 [S-03].

### 3.3 제공자 라우팅 파라미터

한 모델에 여러 제공자가 있을 때, `provider` 객체로 라우팅을 제어한다 [S-02].

| 파라미터 | 기능 |
|----------|------|
| `order` | 시도할 제공자 슬러그 순서(지정 시 로드밸런싱 비활성) [S-02] |
| `sort` | `price`/`throughput`/`latency` 중 우선 기준 [S-02] |
| `allow_fallbacks` | 기본 제공자 불가 시 백업 허용(기본 true) [S-02] |
| `require_parameters` | 요청의 모든 파라미터를 지원하는 제공자만 사용 [S-02] |
| `only` / `ignore` | 허용/제외 제공자 목록 [S-02] |
| `quantizations` | int4·int8·fp8·bf16·fp32 등 양자화 필터 [S-02] |
| `data_collection` | `allow`/`deny`로 데이터 보존 정책 제어 [S-02] |
| `zdr` | Zero Data Retention 엔드포인트로만 라우팅 [S-02] |
| `max_price` / `preferred_max_latency` / `preferred_min_throughput` | 가격·지연·처리량 임계값 [S-02] |

모델 슬러그 접미사로 한 줄 제어도 된다. `:nitro`는 `provider.sort: throughput`, `:floor`는 `provider.sort: price`와 정확히 동등하다 [S-02][S-03].

## 4. Benchmarks & Evaluation

### 4.1 기본 로드밸런싱 알고리즘

`sort`나 `order`를 지정하지 않으면 기본 로드밸런싱이 작동한다 [S-02][S-04].

1. 최근 30초간 유의미한 장애가 없는 제공자를 우선한다(불안정 제공자는 제거가 아니라 후순위로 밀린다) [S-02][S-04].
2. 안정 제공자 중 저가 후보를 가격의 역제곱으로 가중해 하나를 고른다 [S-02].
3. 나머지는 폴백으로 둔다 [S-02].

가격 역제곱의 효과는 구체적이다. 제공자 A가 100만 토큰당 1달러, 제공자 C가 3달러면, 1/1² 대 1/3² = 1 대 1/9이 되어 A가 약 9배 더 자주 먼저 선택된다 [S-02].

```
제공자 선택 확률 (가격 역제곱 가중, A=$1 / B=$2 / C=$3)
A ($1)  ████████████████████  36/49 ≈ 73%
B ($2)  █████                  9/49 ≈ 18%
C ($3)  ██                     4/49 ≈ 8%
```

라우팅 결정에는 응답시간·오류율·가용성 세 신호가 실시간으로 반영되며, 성능 통계는 5분 롤링 창에서 p50·p75·p90·p99로 집계된다 [S-02][S-04].

### 4.2 신뢰성 — 페일오버와 폴백의 분리

제공자 페일오버는 기본 활성이며 설정이 필요 없다. 단일 모델 안에서 제공자를 바꿔 장애·레이트리밋(429)을 복구한다 [S-04]. 모델 폴백은 옵트인으로, `models` 배열을 넘겨야 작동하고 컨텍스트 길이 초과·모더레이션 거부까지 추가로 복구한다 [S-04]. 공식 표현은 "제공자 계층 페일오버는 제공자를 바꿔 한 모델을 살리고 자동이며, 모델 계층 폴백은 아예 다른 모델로 바꾸고 옵트인"이다 [S-04].

### 4.3 캐싱 경제학

OpenRouter는 제공자별 캐싱을 패스스루한다 [S-05].

| 제공자 | 캐싱 방식 | 비고 |
|--------|-----------|------|
| OpenAI·DeepSeek | 암묵(자동, 설정 불필요) | [S-05] |
| Gemini 2.5 Pro/Flash | 암묵(자동) | [S-05] |
| Anthropic | 명시(`cache_control` 브레이크포인트 최대 4개) | [S-05] |

캐시 읽기는 원본 입력 단가의 0.25~0.50배로 과금된다 [S-05]. OpenRouter는 캐시 적중을 유지하려 동일 모델 후속 요청을 같은 제공자로 보내는 sticky routing을 쓰며, 이는 제공자의 캐시 읽기 단가가 일반 단가보다 쌀 때만 활성화된다 [S-05].

### 4.4 비교 매트릭스 — 직접 통합 vs OpenRouter vs 자체 게이트웨이

| 축 | 제공자 직접 통합 | OpenRouter | 자체 게이트웨이 구축 |
|----|----------------|-----------|--------------------|
| 통합 비용 | N개 각각 유지 | 1개 [S-01] | 1개(직접 개발·운영) |
| 모델 수 | 제공자별 | 400+ [S-06] | 직접 연동분 |
| 페일오버 | 직접 구현 | 기본 제공 [S-04] | 직접 구현 |
| 비용 최적화 | 수동 | 가격 가중 자동 [S-02] | 직접 구현 |
| 단일 장애점 | 분산 | 게이트웨이 집중 [S-04] | 자사 통제 |
| 추가 비용 | 없음 | 약 5% 마진 [S-09] | 운영 인건비 |

## 5. Adoption — 학계와 산업

OpenRouter의 채택은 산업 쪽에서 두드러진다. 주당 25조 토큰 처리와 250만 사용자는 이 게이트웨이가 실험을 넘어 프로덕션 트래픽을 감당하고 있음을 보여준다 [S-09]. BYOK는 60개 이상 제공자를 지원해, 스타트업·기업이 기존 제공자 크레딧·협상 단가·프로비저닝된 처리량을 그대로 쓰면서 OpenRouter의 페일오버·용량·지출 통제를 더한다 [S-06].

자본 시장의 평가도 채택 신호다. a16z 시드(1,250만 달러), Menlo Ventures 시리즈 A(2,800만 달러, 2025-04), CapitalG 시리즈 B(1억 1,300만 달러, 2026-05)로 누적 1억 7,300만 달러를 조달했고 밸류에이션은 13억 달러다 [S-08][S-09]. 연환산 매출은 2026년 3월 5,000만 달러로 2025년 말 약 1,900만 달러에서 빠르게 늘었다 [S-09].

함의 세 갈래 — [연구] 라우터가 프롬프트 특성으로 모델을 고르는 메타 선택(NotDiamond) 문제는 모델 선택 최적화 연구와 맞닿는다 [S-03]. [엔지니어링] OpenAI 스키마 정규화 + 두 계층 라우팅은 멀티벤더 추론 인프라의 사실상 표준 패턴이 되고 있다 [S-01][S-03]. [조직] 게이트웨이 의존은 통합 비용을 줄이는 대신 단일 장애점·마진·데이터 경로라는 새 의사결정 항목을 만든다 [S-04][S-09].

## 6. Limitations & Open Problems

- 단일 장애점: 라우팅 계층 자체가 의존성을 갖는다. 2025년 8월 약 50분간의 게이트웨이 장애가 이를 드러냈다 [S-04]. "최악의 경우 가동률이 어떤 단일 제공자보다 낫다"는 주장은 평시 기준이며, 게이트웨이 장애 시에는 전체가 영향받는다 [S-04].
- 지연 오버헤드: 약 25ms 추가라는 수치는 제3자 분석이며 공식 측정이 아니다. 워크로드·지역별 편차를 자체 측정으로 확인해야 한다 [S-11].
- 추상화 누수: 제공자별 고유 파라미터·캐싱 방식이 OpenAI 스키마로 완전히 일반화되지 않는다. Anthropic의 명시적 `cache_control`처럼 제공자별 분기를 알아야 캐싱 이점을 온전히 얻는다 [S-05].
- 데이터 경로·비용: 모든 요청이 제3자 게이트웨이를 통과하므로 `data_collection`·`zdr` 설정과 컴플라이언스 검토가 필요하고, 약 5% 마진과 크레딧 구매 수수료(5.5%·최소 0.80달러)가 비용에 더해진다 [S-02][S-09].

## 7. Outlook

### Three Horizons

- Now(즉시): OpenAI 호환이라 PoC 도입 장벽이 낮다. `models` 폴백·`provider.sort`·`zdr`를 워크로드에 맞춰 설정하고 자체 지연·비용을 측정한다 [S-01][S-02].
- Next(3~6개월): Auto Router의 `cost_quality_tradeoff`를 작업 유형별로 튜닝하고, 캐싱 sticky routing 효과를 제공자별로 검증해 단가를 최적화한다 [S-03][S-05].
- Later(1년+): 게이트웨이 단일 장애점에 대비해 중요 경로는 OpenRouter + 직접 통합 이중화 또는 멀티 게이트웨이 구성을 검토한다 [S-04].

### Watchlist

- 게이트웨이 가동률·장애 이력(공식 uptime 위젯)과 약 25ms 오버헤드의 자체 재현 [S-04][S-11].
- BYOK 무료 한도(월 100만 요청) 정책 변화 [S-07].
- 캐시 읽기 단가(0.25~0.50배)와 제공자 캐싱 정책 변동 [S-05].

### 도입 경로 3단계

1. OpenAI SDK base URL 교체로 단일 모델 호출 검증(IRL 9) [S-01].
2. `models` 폴백 + `provider` 정책으로 가용성·비용 정책 적용 [S-02][S-04].
3. 캐싱·BYOK·ZDR을 더해 비용·컴플라이언스 최적화, 중요 경로 이중화 [S-05][S-06].

### 예측과 회고(Calibration)

- 예측: 2026년 안에 멀티벤더 추론을 OpenRouter 같은 게이트웨이로 추상화하는 구성이 다수 채택 사례로 보고된다. 기각 조건 — 6개월 내 공개 채널에 그런 사례가 거의 없으면 본 판단은 과장이다.
- 회고 포인트: 분기 말에 게이트웨이 도입 후 실제 지연 오버헤드와 비용(마진 포함)을 직접 통합 대비 측정해 손익을 점검한다.

## 8. 모델 라우터 심화 (Model Router Deep Dive)

이 절은 모델 라우팅 계층만 더 깊게 들여다본다. Auto Router의 엔진(NotDiamond), 변형 슬러그 체계, 그리고 모델 라우팅의 학술적 정식화(RouteLLM)를 다룬다.

### 8.1 NotDiamond — Auto Router의 선택 엔진

Auto Router의 모델 선택 엔진은 NotDiamond다 [S-03]. NotDiamond는 "각 쿼리에 대해 후보 모델 중 최적 응답을 낼 모델을 예측"하는 라우터로, 입력으로 (1) 대화 메시지 (2) 후보 모델·제공자 목록 (3) 트레이드오프 파라미터를 받는다 [S-12]. 선택은 Pareto 최적화로 품질·비용·지연 세 축을 균형 잡으며 기본은 품질 우선이다 [S-12]. `cost_quality_tradeoff`(0~10, 기본 7)는 품질·비용 두 신호를 연속적으로 섞어, 중간값에서는 "값싼 중위 모델이 비싼 상위 모델을 앞지를" 수 있다 [S-12][S-15]. 라우터는 범용 사전학습 라우터와 사용자 평가셋으로 학습한 커스텀 라우터 두 종류이며 [S-12], 각 요청은 응답 `model` 필드와 session_id로 어떤 모델이 뽑혔는지 추적한다 [S-12][S-15].

세션 stickiness가 중요하다. Auto Router는 한 대화 안에서 고른 모델과 제공자를 핀으로 고정해 일관성과 프롬프트 캐시 적중을 극대화한다 [S-15]. 고정은 implicit(메시지 해시) 또는 explicit(`session_id`) 방식이며 5분 비활성 시 만료된다(성공 요청마다 타이머 리셋) [S-15]. Auto Router는 추가 수수료가 없고 선택된 모델 정가만 과금된다 [S-15].

### 8.2 변형 슬러그(model variants) 체계

모델 슬러그 뒤 접미사로 동작을 바꾼다. 형식은 `vendor/model-name:variant`이며 두 갈래다 [S-14].

- 정적(static, 특정 모델만): `:free`(항상 무료·낮은 레이트리밋), `:extended`(평소보다 긴 컨텍스트), `:thinking`(추론 기본 활성) [S-14].
- 동적(dynamic, 모든 모델): `:nitro`(처리량 우선 정렬 = `provider.sort: throughput`), `:floor`(가격 우선 = `price`), `:online`(웹 검색 결과를 프롬프트에 첨부) [S-14].

핵심 구분: `:nitro`·`:floor`는 모델 라우터가 아니라 **제공자 라우터**를 조정한다(어떤 모델인지가 아니라 그 모델을 어떻게 서빙할지). 변형 슬러그는 두 라우팅 계층에 각각 걸리며, 이 점을 알아야 슬러그 하나의 효과가 어느 계층에 작용하는지 정확히 판단한다 [S-14].

### 8.3 학술적 맥락 — RouteLLM

모델 라우팅은 학술적으로도 정식화돼 있다. UC Berkeley의 RouteLLM(arXiv 2406.18665)은 강한 모델과 약한 모델 사이를 쿼리별로 라우팅하는 문제를 다룬다 [S-13]. 네 가지 라우터 방법을 제안한다 — (1) Similarity-weighted(SW) ranking (2) Matrix factorization (3) BERT classifier (4) Causal LLM classifier [S-13]. Chatbot Arena의 인간 선호 데이터 + 데이터 증강으로 학습하며, 강/약 모델 쌍은 gpt-4-1106-preview와 Mixtral 8x7B다 [S-13].

성능 결과가 구체적이다. MT-Bench에서 95% 품질을 유지하며 최대 3.66배 비용을 절감하고, CPT(80%) 기준 2.49배를 절감한다 [S-13]. 핵심은 전이성으로, 학습에 없던 모델 쌍(Claude 3 Opus vs Llama 3 8B)으로 바꿔도 성능이 유지된다 [S-13]. 이는 OpenRouter Auto Router가 모델 풀을 계속 갱신해도 라우팅 품질이 유지되는 근거와 맞닿는다.

왜 진짜 중요한가: 모델 라우팅은 "쉬운 질문은 싼 모델, 어려운 질문은 비싼 모델"이라는 직관을 학습된 예측기로 자동화한다. RouteLLM이 보인 2~3.66배 절감은 앞선 SLM 경제성 리포트와 같은 맥락이며, 라우터는 그 분배를 쿼리 단위로 자동 수행한다 [S-13].

## 9. References

- [S-01] OpenRouter Docs — Quickstart (Tier 0, 공식) — https://openrouter.ai/docs/quickstart
- [S-02] OpenRouter Docs — Provider Routing (Tier 0, 공식) — https://openrouter.ai/docs/guides/routing/provider-selection
- [S-03] OpenRouter Blog — How Model Routing Works (Tier 0, 공식) — https://openrouter.ai/blog/insights/model-routing/
- [S-04] OpenRouter Blog — Provider Failover vs Model Fallbacks (Tier 0, 공식) — https://openrouter.ai/blog/insights/reliability-failover/
- [S-05] OpenRouter Docs — Prompt Caching (Tier 0, 공식) — https://openrouter.ai/docs/guides/best-practices/prompt-caching
- [S-06] OpenRouter Docs — BYOK (Tier 0, 공식) — https://openrouter.ai/docs/guides/overview/auth/byok
- [S-07] OpenRouter Blog — 1M Free BYOK Requests per Month (Tier 0, 공식) — https://openrouter.ai/blog/announcements/1-million-free-byok-requests-per-month/
- [S-08] TechCrunch — OpenRouter more than doubles valuation to $1.3B (Tier 1, 메이저 매체, 2026-05-26) — https://techcrunch.com/2026/05/26/openrouter-more-than-doubles-valuation-to-1-3b-in-a-year/
- [S-09] Sacra — OpenRouter revenue, valuation & funding (Tier 2, 애널리스트) — https://sacra.com/c/openrouter/
- [S-11] 제3자 기술 분석(Codecademy·markaicode 등, ~25ms 오버헤드·엣지 아키텍처 주장) (Tier 3, 보조) — https://www.codecademy.com/article/what-is-openrouter
- [S-12] NotDiamond Docs — Key Concepts (Tier 1, 벤더 문서) — https://docs.notdiamond.ai/docs/key-concepts
- [S-13] Ong et al., "RouteLLM: Learning to Route LLMs with Preference Data" (arXiv 2406.18665, UC Berkeley) (Tier 0, 학술) — https://arxiv.org/abs/2406.18665
- [S-14] OpenRouter Docs — Model Variants (free/extended/thinking/nitro/floor/online) (Tier 0, 공식) — https://openrouter.ai/docs/guides/routing/model-variants/nitro
- [S-15] OpenRouter Docs — Auto Router (Tier 0, 공식) — https://openrouter.ai/docs/guides/routing/routers/auto-router

### 부록 — 용어 풀이(Glossary)

- 모델 라우팅 / 제공자 라우팅: 어떤 모델이 답할지 / 그 모델을 누가 서빙할지를 정하는 두 독립 결정 [S-03].
- 페일오버 vs 폴백: 같은 모델의 제공자 전환(자동) vs 다른 모델로 전환(옵트인) [S-04].
- BYOK(Bring Your Own Key): 자신의 제공자 키로 호출해 제공자에 직접 과금되게 하는 방식 [S-06].
- ZDR(Zero Data Retention): 데이터를 보존하지 않는 엔드포인트로만 라우팅하는 설정 [S-02].
- sticky routing: 캐시 적중을 위해 후속 요청을 같은 제공자로 고정하는 전략 [S-05].
- IRL(Implementation Readiness Level): 구현 성숙도 1~9 척도. 9는 대규모 운영 검증.

<!-- nav-start -->
---

← [이전 2026-06-10](<20260610-AI-기술리서치-claude-fable-5>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-20](<20260620-AI-기술리서치-claude-code-multichannel-automation>) →
<!-- nav-end -->
