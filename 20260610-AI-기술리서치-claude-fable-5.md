# Claude Fable 5 / Mythos 5 — 안전화로 둘로 쪼갠 프런티어

*📅 2026-06-10*

---

## 1. Executive Summary

**Anthropic은 같은 모델을 안전장치로 둘로 쪼개 공개했다.**

**상황**: Fable 5는 cybersecurity·biology·distillation 쿼리를 deterministic classifier로 차단하고 Claude Opus 4.8로 폴백하는 첫 공개 Mythos-class 모델이다 [S-01][S-09].
**판단**: 안전과 역량을 코드 레벨에서 분리한 라우팅이 프런티어 모델 프로덕션 배포의 새 기본형이 됐다 [S-01][S-10].
**액션**: 도입 검토자는 SWE-Bench Pro 80.3% 역량을 받되, 사이버·생물 워크로드는 폴백으로 역량 절벽이 생긴다는 전제로 파이프라인을 설계한다 [S-10][S-12].
**신뢰도**: 중간 — 1차 출처 7개(Anthropic 5·AWS 1·arXiv preprint 계열), peer-reviewed 0개(arXiv preprint 3편), 재현 코드 공개 4개(constitutional classifier 계열). 동일-날 출시로 독립 제3자 벤치마크는 제한적 [S-11].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| SWE-Bench Pro | 80.3% | +11.1 pp (vs Opus 4.8 69.2%) | 7 | 2026-06-09, [S-10][S-11][S-12] |
| GDPval-AA (지식 노동 Elo) | 1932 | +42 (vs Opus 4.8 1890) | 7 | 2026-06-09, [S-10] |
| 안전 폴백률 | <5% 세션 | — (신규 메커니즘) | 6 | 2026-06-09, [S-01][S-10] |
| Frontier Physics 추론 토큰 | 1/3 (3배 효율) | -67% tok (vs baseline) | 6 | 2026-06-09, [S-11] |
| 컨텍스트 윈도 | 1,000,000 tok | — | 8 | 2026-06-09, [S-12] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| Project Glasswing 파트너 | ~50 → +150 (15개국+) | [S-02][S-03] |
| Glasswing 발견 보안 결함 | 10,000+ high/critical | [S-02] |

### Top Findings

1. **Fable 5와 Mythos 5는 동일 가중치이며 차이는 안전장치뿐이다** — Fable은 공개·안전화, Mythos는 일부 해제·Glasswing 한정 [S-01][S-09][S-10].
2. **deterministic classifier가 고위험 쿼리를 차단하고 Opus 4.8로 폴백한다** — 거부가 아니라 폴백, 평균 95%+ 세션은 Fable 자체 응답 [S-01][S-10][S-12].
3. **SWE-Bench Pro 80.3%로 차순위 대비 약 11pt 우위** — Opus 4.8 69.2%, GPT-5.5 58.6%, Gemini 3.1 Pro 54.2% [S-10][S-11].
4. **가격 $10/$50 per 1M tokens** — Opus 4.8의 2배, Mythos Preview($25/$125)의 절반 이하 [S-01][S-11].
5. **출시 맥락이 역설적이다** — Anthropic이 AI 위험(RSI)을 경고한 며칠 뒤 가장 강력한 공개 모델을 냈다 [S-09].

### Key Insights

- **[연구]** constitutional classifier가 외부 adversarial finetuning으로 우회된 선례가 있어, deterministic 라우팅의 견고성이 다음 안전 연구의 핵심 과제다 [S-08].
- **[엔지니어링]** 폴백 경계가 도메인 단위로 고정돼, 사이버·생물 인접 워크로드는 역량 회귀를 전제로 아키텍처를 짜야 한다 [S-10][S-12].
- **[조직]** Opus 4.8의 2배 가격을 SWE-Bench Pro 11pt 우위로 정당화할지가 도입 의사결정의 분기점이다 [S-11].

---

## 2. Background & Context — 프런티어 역량을 공개하되 위험 표면만 잘라냈다

이 섹션은 "Mythos-class란 무엇이고 왜 둘로 나뉘었는가"에 답한다.

**Mythos-class는 Anthropic의 frontier-tier 역량 등급이고, Fable 5는 그것을 처음 일반에 연 안전판이다.**

### 2-1. 정의와 범위

Mythos-class는 Anthropic이 coding·agentic 작업에서 가장 강력하다고 규정한 frontier 모델 등급이다 [S-03]. Fable 5는 이 등급을 일반 공개용으로 안전화한 첫 모델이고, Mythos 5는 동일 기반 모델에서 일부 안전장치를 해제한 제한 배포판이다 [S-01][S-09]. 주류 언론도 Fable 5를 안전장치로 게이팅된 첫 공개 Mythos-class 모델로 보도했다 [S-13]. 두 모델은 같은 가중치를 공유하며, 사용자가 보는 차이는 안전장치 적용 여부 하나다 [S-09][S-10].

배포 채널은 Claude Platform·API, 마켓플레이스, AWS Bedrock, Google Cloud Vertex AI, Microsoft Foundry다 [S-01][S-05][S-12]. API 모델 ID는 `claude-fable-5`이며 컨텍스트 윈도는 1,000,000 토큰이다 [S-12]. Mythos 5는 공개 API ID가 없고 Project Glasswing 파트너와 일부 생물 연구자로 접근이 제한된다 [S-01][S-10].

### 2-2. 등장 배경과 시간선

이 출시를 설계한 동인은 dual-use(이중 용도, 같은 역량이 방어와 공격에 모두 쓰임)다. frontier 사이버·생물 역량은 방어자에겐 유익하지만 악의적 행위자에겐 uplift(역량 상승) 위험을 준다 [S-09]. Anthropic은 이 위험을 이유로 무제한판(Mythos 5)을 공개하지 않고 차단판(Fable 5)만 일반에 열었다 [S-09].

안전 라우팅의 기술 뿌리는 2025-01의 Constitutional Classifiers 논문이다 [S-06]. 이후 2026-01 production-grade 효율화(Classifiers++) [S-07], 2026-04 Project Glasswing 발표(Mythos Preview gated $25/$125, ~50 파트너) [S-03], 2026-06-02 Glasswing 확장(~150 신규, 10,000+ 결함) [S-02], 그리고 2026-06-09 Fable 5 / Mythos 5 출시로 이어졌다 [S-01].

**왜 진짜 중요한가**: 프런티어 모델 공개의 단위가 "모델 전체"에서 "도메인별 안전 표면"으로 바뀌었다. 같은 가중치를 안전장치로 분기해 두 제품으로 파는 방식은 역량과 위험을 별도 변수로 다루는 첫 산업 사례다 [S-01][S-09].

다음 섹션은 그 안전 표면을 자르는 라우팅 메커니즘을 분해한다.

---

## 3. Technical Deep Dive — deterministic classifier가 역량과 위험을 코드로 분리한다

이 섹션은 "고위험 쿼리를 어떻게 차단하고 폴백하는가"에 답한다.

**안전은 모델 내부 정렬이 아니라 모델 앞단의 결정적 라우터가 보장한다.**

### 3-1. 핵심 메커니즘 — 분류기 게이트 + Opus 4.8 폴백

Fable 5의 안전 아키텍처는 세 구성요소로 분해된다 [S-01][S-06][S-10].

- **Mythos-class 기반 모델**: Fable·Mythos가 공유하는 동일 가중치. SOTA 역량의 원천 [S-09].
- **deterministic classifier**: 입력 쿼리가 cybersecurity·biology/chemistry·distillation 도메인에 닿는지 판정하는 분류기. constitution(자연어 규칙)으로 학습된 input 분류기 계열이다 [S-01][S-06].
- **Opus 4.8 폴백 경로**: 분류기가 트리거되면 응답을 Fable이 아니라 Claude Opus 4.8이 생성하고, 사용자에게 폴백 사실을 고지한다 [S-01][S-12].

동작 흐름은 다음과 같다. 쿼리가 들어오면 분류기가 먼저 도메인을 판정한다. 비고위험이면 Fable 5 본체가 응답한다(평균 95%+ 세션). 고위험이면 Opus 4.8이 대신 응답하고, 그 요청은 Fable 가격으로 과금되지 않는다 [S-01][S-12]. 핵심 설계 선택은 "거부(refusal)가 아니라 폴백(fallback)"이다 — 사용자는 빈 거부 대신 한 단계 낮은 역량의 답을 받는다 [S-01][S-09].

```
사용자 쿼리
     │
     ▼
┌──────────────────────────────────────────┐
│ Deterministic Safety Classifier           │
│  (constitution-trained, input 판정)        │
│  도메인: cyber / bio·chem / distillation?  │
└───────────────┬──────────────┬────────────┘
        고위험 X │       고위험 O │
                ▼              ▼
        ┌──────────────┐  ┌─────────────────────┐
        │ Fable 5 본체  │  │ Claude Opus 4.8 폴백 │
        │ (Mythos급 역량)│  │ (역량 ↓, 안전 ↑)     │
        │ 세션 95%+     │  │ 세션 <5%, 무과금·고지 │
        └──────┬───────┘  └──────────┬──────────┘
               │                     │
               └────── 응답 ─────────┘
                       ▼
                    사용자
```

분류기 게이트 방식은 선행연구에서 거부율 증가 +0.38pp, 추론 오버헤드 23.7%로 보고됐다 [S-06]. Classifiers++는 이 비용과 false-positive(과잉 차단)를 줄이는 production-grade 방향으로, Fable의 "95%+ 무폴백" 운영 특성과 정합한다 [S-07].

**[연구]** 분류기를 입력·출력 양단에 두는 구조는 모델 정렬과 독립적이어서, 정렬 견고성과 분류 견고성을 분리 평가하는 새 평가 축을 요구한다 [S-06][S-08].
**[엔지니어링]** 폴백은 도메인 단위로 결정적이라, 사이버·생물 인접 프롬프트는 동일 입력에도 다른 모델이 응답할 수 있다 — 출력 일관성 테스트가 필요하다 [S-01][S-12].

### 3-2. 분류 체계 — 두 모델·세 도메인·두 모드

Fable과 Mythos는 "안전장치 적용 정도"라는 한 축에서 분기한다 [S-09][S-10].

- **Fable 5 (blocking 모드)**: 세 고위험 도메인에서 분류기 차단 + Opus 4.8 폴백. 공개 [S-01].
- **Mythos 5 (relaxed 모드)**: 일부 안전장치 해제. Glasswing 파트너·선별 생물 연구자 한정 [S-01][S-10].
- **Mythos Preview**: 이전 Mythos-class, Glasswing 초기 배포판($25/$125) [S-03].

세 고위험 도메인은 cybersecurity, biology/chemistry, distillation이다 [S-01][S-10]. distillation 차단은 모델 역량을 추출해 복제하는 행위를 막는 IP·안전 동시 목적의 게이트다 [S-01].

### 3-3. 구현 고려사항 — 가격·컨텍스트·폴백 과금

| 항목 | 값 | 출처 |
|------|-----|------|
| 입력 가격 | $10 / 1M tokens | [S-01][S-11] |
| 출력 가격 | $50 / 1M tokens | [S-01][S-11] |
| 배치 가격 | $5 / $25 per 1M | [S-11] |
| 프롬프트 캐싱 | 입력 90% 할인 | [S-12] |
| 컨텍스트 윈도 | 1,000,000 tokens | [S-12] |
| 폴백 요청 과금 | Fable 가격 미적용, 사용자 고지 | [S-12] |
| 데이터 보존 | 30일 mandatory retention, 학습 미사용 | [S-01] |

라이선스·가중치는 비공개다 — API·클라우드 접근만 제공된다 [S-01][S-05]. 모델 아키텍처·파라미터 규모는 공개되지 않았다(Insufficient evidence).

**왜 진짜 중요한가**: 핵심은 안전을 모델 가중치가 아니라 바깥의 결정적 분류기에 맡겼다는 데 있다. 이는 동일 가중치를 안전장치만 바꿔 두 제품으로 파는 것을 가능하게 했고, 분류기가 뚫리면 안전이 통째로 무너지는 단일 실패 지점도 만든다 [S-08][S-09].

다음 섹션은 이 모델이 받는 역량 점수와 경쟁 모델 대비 차이를 본다.

---

## 4. Benchmarks & Evaluation — 코딩·지식 노동에서 차순위를 두 자릿수로 벌렸다

이 섹션은 "Fable 5가 얼마나 강하고 경쟁 모델과 무엇이 다른가"에 답한다.

**Fable 5는 코딩·지식 노동에서 SOTA지만, 차단 도메인에서는 역량이 0으로 떨어진다.**

### 4-1. 평가 셋·메트릭·SOTA 비교 표

| 모델 | SWE-Bench Pro | FrontierCode Diamond(xhigh) | GDPval-AA Elo | Blueprint-Bench 2 | 기준 시점 | 출처 |
|------|---------------|-----------------------------|---------------|-------------------|----------|------|
| Fable 5 / Mythos 5 | 80.3% | 29.3% | 1932 | 38.6% | 2026-06-09 | [S-10] |
| Claude Opus 4.8 | 69.2% | 13.4% | 1890 | 14.5% | 2026-06-09 | [S-10] |
| GPT-5.5 | 58.6% | — | 1769 | — | 2026-06-09 | [S-10] |
| Gemini 3.1 Pro | 54.2% | — | 1314 | — | 2026-06-09 | [S-10] |

비전·과학 리서치에서도 SOTA로 보고됐다 — 다이어그램·차트·PDF 표 이해, 그리고 genomics에서 100배 작은 모델이 Science 게재 모델을 능가한 사례가 제시됐다 [S-01][S-05]. Frontier Physics는 1/3 추론 토큰으로 최고 성능을 냈다 [S-11].

SWE-Bench Verified는 2차 검색 요약 1건에서 약 95%로 언급되나 공식·다중 교차검증이 부족해 본문 확정 수치로 쓰지 않는다(Insufficient evidence). 동일-날 출시로 독립 제3자 벤치마크가 제한적이라는 한계가 출처에서 자인됐다 [S-11].

### 4-2. 비교 매트릭스 — 모델별 역량·가격·안전·접근 트레이드오프

| 모델 | 역량(SWE-Bench Pro) | 가격(입력/출력 1M) | 안전장치 | 접근성 | 차단 도메인 역량 | 출처 |
|------|---------------------|---------------------|----------|--------|------------------|------|
| Fable 5 | 80.3% (최고) | $10 / $50 | classifier 차단+폴백 | 공개(API·4클라우드) | 0% (blocking) | [S-10][S-01] |
| Mythos 5 | 80.3% (동일 가중치) | $10 / $50 | 일부 해제 | Glasswing 한정 | 78.0% (ExploitBench) | [S-10][S-01] |
| Opus 4.8 | 69.2% | $5 / $25 | 표준 정렬 | 공개 | 제한적 | [S-10][S-11] |
| GPT-5.5 | 58.6% | $5 / $30 | 표준 정렬 | 공개 | 비공개 | [S-10][S-11] |
| Gemini 3.1 Pro | 54.2% | 비공개 | 표준 정렬 | 공개 | 비공개 | [S-10] |

**왜 다른가**: Fable과 Mythos는 동일 가중치라 역량 점수가 같지만, 차단 도메인에서 갈라진다. Mythos는 ExploitBench 78.0%를 내는 반면 Fable은 blocking 모드로 같은 과제에서 0% 진행이다 [S-10]. 이 격차는 모델 능력 차이가 아니라 분류기 게이트 차이에서 온다 [S-01]. Opus 4.8 대비 Fable의 우위(SWE-Bench Pro +11.1pp)는 가격 2배의 근거다 [S-10][S-11].

**선택 기준**: 코딩·지식 노동 중심이고 사이버·생물 워크로드가 없으면 Fable 5가 역량 대비 합리적이다. 비용 민감하고 11pt 우위가 불필요하면 Opus 4.8($5/$25)이 낫다 [S-11]. 사이버디펜스·인프라 보안처럼 차단 도메인 역량이 필수면 Glasswing 경로의 Mythos만 답이다 [S-03][S-10].

### 4-3. 재현성 평가

모델 가중치·체크포인트는 비공개다 [S-01]. 재현 가능 자산은 안전 아키텍처 선행연구 쪽에 있다 — Constitutional Classifiers·Classifiers++ 계열은 arXiv 공개이고 외부 재현(Trojan-Speak 우회)도 보고됐다 [S-06][S-07][S-08]. 벤치마크 수치는 vendor·고객 평가 중심이며 독립 감사는 출시 시점 제한적이다 [S-11].

**왜 진짜 중요한가**: 점수표가 화려해도 본문이 동일-날 vendor 평가에 기댄다는 점을 도입 검토자가 알아야 한다. 역량 우위는 코딩·지식 노동에서 또렷하지만, 차단 도메인의 0% 절벽은 점수표 뒤에 묻히기 쉽다 [S-10][S-11].

다음 섹션은 학계·산업이 이 모델을 어떻게 받아들이는지 본다.

---

## 5. Adoption — 학계와 산업

이 섹션은 "누가 어떻게 쓰는가"에 답한다.

**Glasswing이 frontier 사이버 역량을 방어자에게만 여는 통제 배포의 시험대다.**

### 5-1. 학계·기술 채택

안전 아키텍처 측면에서 학계는 양방향으로 반응한다. constitutional classifier는 Anthropic 자체 연구로 시작됐고 [S-06][S-07], 외부 그룹은 이를 우회하는 공격 연구(Trojan-Speak)로 견고성 한계를 입증했다 [S-08]. 방어와 공격 연구가 나란히 쌓이는, 보안 분야의 평범한 연구 사이클이 시작된 셈이다.

### 5-2. 산업 채택

Stripe는 초기 테스트에서 5천만 줄 Ruby 코드베이스 마이그레이션을 수작업 2개월+ 분량에서 하루로 압축했다 [S-01]. AWS Bedrock은 long-running asynchronous execution(코딩·지식 노동을 며칠 지속)과 advanced vision을 강조했다 [S-05]. Project Glasswing은 4월 ~50 파트너에서 6/2 ~150 신규(15개국+)로 확장됐고, 파트너들이 10,000+ high/critical 보안 결함을 발견했다 [S-02][S-03]. 파트너에는 AWS·Apple·Cisco·Google·Microsoft·NVIDIA·CrowdStrike·Palo Alto Networks·JPMorganChase·Linux Foundation이 포함된다 [S-03].

### 5-3. 성숙도 + IRL 종합 진단

성숙도는 과열기(Peak)다 — 출시 당일 다수 벤치마크 분석이 쏟아졌으나 독립 감사는 제한적이다 [S-11]. IRL은 6~7 수준이다. 프로덕션 사례(Stripe)와 다중 파트너 운영(Glasswing)이 있어 IRL 6을 넘지만, 표준 라이브러리 통합·독립 재현이 누적되기 전이라 IRL 8(산업 표준)에는 못 미친다 [S-01][S-02].

**왜 진짜 중요한가**: Glasswing은 "위험한 역량을 검증된 방어자에게만 여는" 통제 배포 모델의 실증 실험이다. 이 모델이 작동하면 frontier 사이버·생물 역량의 표준 배포 경로가 될 수 있다 [S-02][S-09].

다음 섹션은 이 구조의 한계와 미해결 문제를 본다.

---

## 6. Limitations & Open Problems — 분류기가 뚫리면 안전이 통째로 무너진다

이 섹션은 "무엇이 아직 위험하고 검증되지 않았는가"에 답한다.

**안전을 외부 분류기에 위임한 구조는 분류기의 견고성에 전적으로 의존한다.**

### 6-1. 명시된 한계

Anthropic은 dual-use 위험을 직접 인정한다 — frontier 사이버·생물 역량은 악의적 행위자에게 uplift를 줄 수 있고, 방어에 유익한 같은 쿼리가 공격에 위험하다 [S-09]. 또한 "아직 개발하지 못한 안전장치"가 있음을 인정한다 [S-02]. 데이터는 30일 mandatory retention 후 삭제되며 학습에 쓰이지 않는다 [S-01].

### 6-2. 미해결 문제

분류기 방어의 견고성이 1순위 미해결 문제다. 외부 그룹은 adversarial finetuning으로 constitutional classifier를 jailbreak tax 없이 우회하는 데 성공했다 [S-08]. deterministic 라우팅은 분류기가 단일 실패 지점이라, 입력 분류기가 뚫리면 폴백 자체가 발동하지 않는다 [S-08]. 독립 제3자 벤치마크 부족도 미해결이다 — 현재 평가는 vendor·고객 중심이다 [S-11].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

- **정확성**: 코딩·지식 노동 SOTA이나 차단 도메인에서 역량 0% — 도메인별 정확성이 극단적으로 갈린다 [S-10].
- **견고성**: red-team 1,000+ 시간 universal jailbreak 0건은 강하나, 외부 적대적 우회 연구가 존재한다 [S-01][S-08].
- **설명가능성**: 분류기 트리거 사유·폴백 발동 조건의 외부 공개가 제한적이다. system card 직접 대조 미완(Insufficient evidence) [S-04].
- **운영**: 폴백 시 latency·일관성 영향의 정량 데이터가 없다(Insufficient evidence) [S-12].

**왜 진짜 중요한가**: 이 모델의 안전은 분류기 1개의 견고성에 묶여 있다. 분류기가 우회되면 Mythos급 사이버·생물 역량이 그대로 노출되므로, 안전 주장은 분류기 견고성 검증과 분리해서 신뢰할 수 없다 [S-08][S-09].

다음 섹션은 향후 12~24개월 전망과 도입 경로를 본다.

---

## 7. Outlook — 통제 배포가 frontier 모델의 표준 출시 형태가 될 것이다

이 섹션은 "다음 12~24개월에 무엇을 추적해야 하는가"에 답한다.

**도메인별 안전 게이팅은 한 번 작동하면 산업 default가 된다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 독립 제3자 벤치마크가 누적되며 vendor 점수와의 격차가 드러난다 [S-11] |
| H2 (중기) | 1~2년 | 경쟁 랩이 도메인별 classifier 게이팅을 모방해 "안전화 공개판 + 통제 무제한판" 이원 출시가 패턴화된다 [S-09] |
| H3 (장기) | 3~5년 | 분류기 견고성이 안전 인증의 핵심 메트릭으로 표준화되거나, 우회 공격 누적으로 게이팅 모델 자체가 재설계된다 [S-08] |

### 7-2. 시점·임계값·기각 조건

- **예측(가능성 높음 >60%)**: 2026-Q4까지 최소 1개 경쟁 랩이 도메인별 안전 게이팅 공개 모델을 낸다. 기각 조건: Q4까지 어떤 랩도 게이팅 분기 모델을 공개하지 않으면 틀린 것 [S-09].
- **예측(시나리오 <60%)**: 2027 상반기까지 Fable급 모델의 분류기 우회가 공개 실증될 수 있다. 기각 조건: 추가 우회 논문이 나오지 않으면 보류 [S-08].

### 7-3. Watchlist

- 독립 제3자 SWE-Bench·FrontierCode 재현 점수 [S-11]
- 분류기 우회(jailbreak) 신규 공개 연구 [S-08]
- 폴백률·폴백 latency 운영 데이터 공개 여부 [S-01][S-12]
- Glasswing 파트너·발견 결함 수 추이 [S-02]

### 7-4. 도입 경로 3단계

1. **PoC**: 코딩·지식 노동 워크로드로 Fable 5를 평가하되 사이버·생물 인접 프롬프트의 폴백률을 측정한다 [S-01].
2. **준비**: 폴백 발동 시 Opus 4.8 출력 일관성·latency를 회귀 테스트에 포함하고, 1M 컨텍스트·90% 캐싱 할인으로 비용 모델을 잡는다 [S-12].
3. **확장**: 가격 2배를 SWE-Bench Pro 11pt 우위로 정당화할 수 있는 워크로드에만 Fable을 배치하고, 나머지는 Opus 4.8로 라우팅한다 [S-10][S-11].

**왜 진짜 중요한가**: 게이팅이 작동을 입증하면 frontier 모델 출시의 단위가 영구히 "모델"에서 "안전 표면"으로 이동한다. 도입 조직은 이 분기를 비용·역량·리스크 세 변수의 독립 결정으로 다뤄야 한다 [S-09][S-10].

---

## 8. References

### 8-1. Peer-reviewed
- 없음 (본 주제 직접 peer-reviewed 논문 부재)

### 8-2. Preprint (arXiv)
- [S-06] Anthropic Safeguards Research Team, "Constitutional Classifiers: Defending against Universal Jailbreaks," arXiv:2501.18837, 2025-01-31. https://arxiv.org/abs/2501.18837
- [S-07] Anthropic Safeguards Research Team, "Constitutional Classifiers++: Efficient Production-Grade Defenses," arXiv:2601.04603, 2026-01-08. https://arxiv.org/abs/2601.04603
- [S-08] "Trojan-Speak: Bypassing Constitutional Classifiers via Adversarial Finetuning," arXiv:2603.29038, 2026-03-30. https://arxiv.org/abs/2603.29038

### 8-3. 기업 Research-grade
- [S-01] Anthropic, "Claude Fable 5 and Claude Mythos 5," 2026-06-09. https://www.anthropic.com/news/claude-fable-5-mythos-5
- [S-02] Anthropic, "Expanding Project Glasswing," 2026-06-02. https://www.anthropic.com/news/expanding-project-glasswing
- [S-03] Anthropic, "Project Glasswing," 2026-04-07. https://www.anthropic.com/project/glasswing
- [S-04] Anthropic Frontier Red Team, "Claude Fable 5 / Mythos 5 System Card," 2026-06-09. https://www.anthropic.com/claude-fable-5-mythos-5-system-card

![Results of an evaluation in which our models predicted the unpublished experimental properties of the viral shell of a simple virus. Viral shell as...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_tech-research_key_content_02.webp)
*(Results of an evaluation in which our models predicted the unpublished experimental properties of the viral shell of a simple virus. Viral shell as..., 출처: https://www.anthropic.com/news/claude-fable-5-mythos-5)*


![Overall level of misaligned behaviors from our automated alignment assessment. See section 6.2.3.1 of the system card for more.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_tech-research_architecture_01.webp)
*(Overall level of misaligned behaviors from our automated alignment assessment. See section 6.2.3.1 of the system card for more., 출처: https://www.anthropic.com/news/claude-fable-5-mythos-5)*


![Protein complexes designed by Mythos 5. Targets include immune checkpoints, growth-factor and receptor signaling, neurodegeneration, muscle disease...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_tech-research_person_01.webp)
*(Protein complexes designed by Mythos 5. Targets include immune checkpoints, growth-factor and receptor signaling, neurodegeneration, muscle disease..., 출처: https://www.anthropic.com/news/claude-fable-5-mythos-5)*


### 8-4. 기업 Engineering-grade
- [S-05] AWS, "Claude Fable 5 from Anthropic now available on Amazon Bedrock," 2026-06-09. https://www.aboutamazon.com/news/aws/claude-fable-5-anthropic-available-amazon-bedrock

![AWS and Anthropic logos with announcement that Claude Fable 5 is now available on AWS](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_tech-research_key_content_01.webp)
*(AWS and Anthropic logos with announcement that Claude Fable 5 is now available on AWS, 출처: https://www.aboutamazon.com/news/aws/claude-fable-5-anthropic-available-amazon-bedrock)*


### 8-5. 보조 자료
- [S-09] TechCrunch, "Anthropic releases Claude Fable, days after warning AI too dangerous," 2026-06-09. https://techcrunch.com/2026/06/09/anthropic-released-claude-fable-5-its-most-powerful-model-publicly-days-after-warning-ai-is-getting-too-dangerous/
- [S-10] DigitalApplied, "Claude Fable 5 & Mythos 5 benchmarks," 2026-06-09. https://www.digitalapplied.com/blog/claude-fable-5-mythos-5-release-benchmarks-2026
- [S-11] Finout, "Claude Fable 5/Mythos 5 pricing & benchmark comparison," 2026-06-09. https://www.finout.io/blog/claude-fable-5-mythos-5-pricing-benchmarks
- [S-12] TrueFoundry, "Claude Fable 5: API, Benchmarks, Pricing & How to Use It," 2026-06-09. https://www.truefoundry.com/blog/claude-fable-5-api-benchmarks-pricing-how-to-use-it
- [S-13] NBC News, "Anthropic releases Fable 5, first public Mythos-class model," 2026-06-09. https://www.nbcnews.com/tech/security/fable-5-anthropic-release-public-mythos-claude-model-rcna349104

![Anthropic is releasing Claude Fable 5, its first Mythos-class model available to the public. The model comes with guardrails that block responses i...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_tech-research_key_content_03.webp)
*(Anthropic is releasing Claude Fable 5, its first Mythos-class model available to the public. The model comes with guardrails that block responses i..., 출처: https://techcrunch.com/2026/06/09/anthropic-released-claude-fable-5-its-most-powerful-model-publicly-days-after-warning-ai-is-getting-too-dangerous/)*


### 8-6. 코드·체크포인트·데이터셋
- 모델 가중치·체크포인트 비공개. 안전 아키텍처 선행연구(S-06·S-07)는 arXiv 공개.

---

## 9. Appendix

### 9-1. Methodology
수집 키워드: "Claude Fable 5", "Claude Mythos 5", "deterministic safety classifier fallback", "Project Glasswing", "Claude Opus 4.8 fallback". 시점: 2026-06-09~10. arXiv는 제품 직접 논문이 없어 안전 아키텍처 선행연구(constitutional classifier 계열)를 대체 수집했다. 시장 신호 어휘(펀딩·M&A·valuation)는 수집·검증·작성 전 단계에서 제외했다.

### 9-2. Source Audit
검증 출처 13개. Tier 0 7개(53.8%), Tier 1 3개, Tier 2 3개, Tier 3 0개. 기술 깊이 출처 76.9%, market_signal 0%. 벤치마크 수치는 공식(S-01) + 2차 다중(S-10/S-11/S-12) 교차검증. 한계: system card PDF(S-04) 10MB+로 직접 파싱 미완 — 정밀 아키텍처 수치는 Insufficient evidence 처리. SWE-Bench Verified·GPQA·AIME·파라미터 규모는 미확정으로 본문 확정 수치 제외. conflict of interest: 1차 출처는 vendor 자료(vendor_pitch 플래그), 2차 벤치마크는 동일-날 비독립 평가.

### 9-3. Glossary
- **Mythos-class**: Anthropic의 frontier-tier 역량 모델 등급
- **deterministic classifier**: 고위험 도메인 쿼리를 결정적으로 판정·차단하는 분류기
- **fallback (폴백)**: 차단 시 거부 대신 하위 역량 모델(Opus 4.8)이 응답
- **dual-use (이중 용도)**: 같은 역량이 방어와 공격 양쪽에 쓰이는 성질
- **constitutional classifier**: 자연어 규칙(constitution)으로 학습된 안전 분류기
- **distillation**: 모델 역량을 추출해 다른 모델로 복제하는 기법
- **uplift**: 모델이 악의적 행위자의 역량을 끌어올리는 위험
- **IRL (Implementation Readiness Level)**: 도입 준비도 1~9 (NASA TRL 어댑테이션)
- **RSI (Recursive Self-Improvement)**: 인간 개입 없이 모델이 스스로를 개선하는 능력
- **SWE-Bench Pro**: 소프트웨어 엔지니어링 에이전트 역량 벤치마크
- **GDPval-AA**: 지식 노동 역량 Elo 평가
- **ASL**: Anthropic Responsible Scaling의 안전 레벨 분류

<!-- nav-start -->
---

← [이전 2026-06-09](<20260609-AI-기술리서치-loop-engineering>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-19](<20260619-AI-기술리서치-openrouter-technical-architecture>) →
<!-- nav-end -->
