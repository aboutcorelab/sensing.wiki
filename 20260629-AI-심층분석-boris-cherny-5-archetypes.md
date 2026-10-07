# 직무가 녹아 5개 원형으로 — Claude Code 창시자가 본 AI 시대의 일하는 방식

*📅 2026-06-29 · 🏷️ marketing*

---

## 1. Executive Summary

**엔지니어·PM·디자이너라는 직무가 녹아 다섯 개의 실행 원형으로 재편된다.** Claude Code를 만든 Boris Cherny는 2026년 6월 28일 Threads에, AI가 직무 경계를 허무는 시대의 역할을 Prototyper·Builder·Sweeper·Grower·Maintainer 다섯 원형으로 정리해 올렸다. 핵심은 이 원형이 직무가 아니라 제품 성숙도에 묶인다는 것이다.

**상황**: Cherny는 Claude Code 팀을 관찰해 "엔지니어링·제품·디자인·데이터사이언스가 새로운 역할로 녹아든다"고 진단했다.
**판단**: 직무(누구인가)보다 원형(무슨 일을 하는가)이 팀 설계의 단위가 된다 — AI가 한 사람의 작업 범위를 넓혔기 때문이다.
**액션**: 채용·팀 구성을 직무가 아니라 제품 단계(pre-PMF/성장/성숙)와 원형 조합으로 다시 짜라.
**신뢰도**: 높음 — 1차 출처(Cherny 본인 글) + DORA·Stack Overflow 등 공식 조사, 그리고 Wardley·March·Thiel 선행 프레임으로 교차. 일부 반응·과장 수치는 미검증으로 분리.

### Key Metrics

| 지표 | 수치 | 맥락 | 출처 |
|------|------|------|------|
| Cherny의 역할 원형 수 | 5개 | 직무 비종속, 1인당 보통 2~3개 걸침 | Cherny |
| Cherny 본인 코드 중 Claude Code 작성 비율 | 100% | 2025년 11월 이후 | STATION F |
| 개발자 AI 도구 채택률 | 약 90% | 전년 대비 +14%p | DORA 2025 |
| AI로 생산성 향상 보고 | 80% 이상 | 개발자 대상 | DORA 2025 |
| AI 도구로 생산성 향상(설문) | 52% | 응답자 4.9만+ | Stack Overflow 2025 |

**Top Takeaways**

- 다섯 원형은 Prototyper(새 아이디어 양산)·Builder(프로토타입을 프로덕션으로)·Sweeper(정리·단순화·성능)·Grower(PMF 개선)·Maintainer(성숙 시스템 운영)다 (Cherny).
- 원형은 직무에 묶이지 않는다 — "Anthropic에서 어떤 디자이너는 1번, 어떤 디자이너는 2번, 3번에 맞고, 엔지니어·PM·DS도 마찬가지" (Cherny).
- 팀 구성은 제품 단계로 갈린다 — pre-PMF는 1+2+3, 성장기는 2+3+4와 일부 5, 강한 PMF는 3+4+5와 일부 2 (Cherny).
- 새 발상은 아니다 — Wardley의 Pioneers/Settlers/Town Planners(2012), March의 explore/exploit(1991)와 같은 축이며, Cherny는 Sweeper를 더하고 직무 해체를 명시한 게 새롭다.

## 2. 핵심 내용

### 2-1. 다섯 원형은 '누구'가 아니라 '무슨 일'로 사람을 나눈다

Cherny의 분류는 직무 대신 실행 단계로 사람을 본다. 다섯 원형은 다음과 같다.

- Prototyper: 완전히 새로운 아이디어를 낸다. 많이 쏟아내지만 대부분은 출시되지 않는다.
- Builder: 프로토타입·아이디어를 빠르게 프로덕션급 제품·인프라로 만든다.
- Sweeper: UI를 정리하고, 코드·시스템을 단순화하고, 군더더기를 걷어내고, 성능을 최적화한다.
- Grower: 만들어진 제품을 반복 개선해 제품-시장 적합(PMF)을 끌어올린다.
- Maintainer: 성숙한 시스템을 맡아 규모가 커져도 안전·신뢰·속도·효율을 지킨다.

핵심 주장은 두 가지다. 첫째, 한 사람이 보통 2개, 때로 3개 원형에 걸친다. 둘째, 이 원형은 직무에 묶이지 않는다. Cherny는 "Anthropic에서 어떤 디자이너는 1번, 어떤 디자이너는 2번·3번에 맞고, 엔지니어·PM·데이터사이언티스트도 마찬가지"라고 적었다.

**[조직]** 사람을 직무 칸이 아니라 원형 조합으로 본다. **[산업]** "엔지니어 채용"이 "Prototyper가 필요"로 바뀐다. **[패러다임]** 일의 단위가 직함에서 실행 단계로 옮겨간다.

**왜 진짜 중요한가**: 이 진단이 무게를 갖는 건 Cherny의 위치 때문이다. 그는 Claude Code를 만든 사람이고, 2025년 11월 이후 자기 코드의 100%를 Claude Code로 쓴다고 밝혔다. 추상론이 아니라 AI로 일하는 팀을 직접 운영하며 관찰한 결과다.

### 2-2. 팀 구성은 직무가 아니라 제품 단계가 정한다

Cherny의 두 번째 통찰은 건강한 팀의 원형 조합이 제품 성숙도에 따라 달라진다는 것이다.

| 제품 단계 | 필요한 원형 조합 | 성격 |
|----------|----------------|------|
| 새 제품 (pre-PMF) | 1+2+3 (Prototyper·Builder·Sweeper) | 탐색·창조 중심 |
| 성장기 (PMF 찾음) | 2+3+4 + 일부 5 | 제품화·개선 중심 |
| 강한 PMF (성숙) | 3+4+5 + 일부 2 | 안정·확장 중심 |

오늘의 직무 중심 사고와 비교하면 차이가 분명하다.

| 구분 | 오늘 (직무 중심) | Cherny의 미래 (원형 중심) |
|------|----------------|--------------------------|
| 분류 기준 | 엔지니어·PM·디자이너·DS | Prototyper~Maintainer 5원형 |
| 사람 배치 | 직무로 채용·배치 | 제품 단계에 맞는 원형 조합 |
| 한 사람 | 한 직무에 전문화 | 2~3개 원형에 걸침 |
| 전제 | 분야별 깊은 전문성 | AI가 직무 경계를 녹임 |

**왜 진짜 중요한가**: 이 모델이 맞다면 채용 공고와 조직도가 바뀐다. "시니어 백엔드 엔지니어"가 아니라 "pre-PMF 단계를 끌고 갈 Prototyper·Builder"를 찾게 된다. 사람을 직무로 고정하지 않고, 제품이 어느 단계인지부터 묻는 사고가 먼저다.

### 2-3. 완전히 새로운 발상은 아니다 — 선례와 무엇이 다른가

이 분류는 오래된 계보 위에 있다. 같은 축(창조 → 안정 → 확장)을 다룬 선행 프레임이 여럿이다.

- Simon Wardley의 Pioneers/Settlers/Town Planners(2012): Pioneer(개척·프로토타입)·Settler(제품화·수익화)·Town Planner(산업화·규모). Cherny의 Prototyper≈Pioneer, Builder·Grower≈Settler, Maintainer≈Town Planner로 거의 겹친다.
- James March의 탐색과 활용(exploration vs exploitation, 1991): 새 지식을 찾는 탐색과 기존 역량을 다듬는 활용의 긴장. Prototyper·Grower(탐색)와 Maintainer(활용)에 대응한다.
- Peter Thiel의 Zero to One(0→1 vs 1→n): 새로 만드는 일과 복제·확장하는 일의 구분.

Cherny의 새로움은 두 가지다. 첫째, 단순화·군더더기 제거를 전담하는 Sweeper를 별도 원형으로 넣었다. AI가 코드를 대량 생산하는 시대에 "걷어내는 역할"이 따로 중요해졌다는 통찰이다. 둘째, 이 틀이 직무에 묶이지 않는다고 못박았다 — AI가 직함 계층 자체를 녹이기 때문이라는 게 선례보다 한 발 나간 지점이다.

**이번에 두드러진 약한 신호**: 발표 직후 반론도 나왔다. "그냥 지어낸 분류 같다"는 회의(전 Meta 엔지니어 Christoph Nakazawa, Digg 보도)와 "사람을 한 원형에 가두지 말고 단계에 따라 바뀌게 두라"는 지적이 그것이다. 이는 틀의 한계를 정확히 짚는다 — 원형은 고정 라벨이 아니라 시점에 따라 움직이는 상태다.

**왜 진짜 중요한가**: 선례와 겹친다는 건 약점이 아니라 신뢰도다. 30년 넘게 반복 검증된 "창조-안정-확장" 축이 AI 시대에도 유효하다는 뜻이고, 달라진 건 그 축이 이제 직무를 가로지른다는 점이다.

## 3. 인사이트

### 3-1. [조직] 채용·평가를 원형 언어로 다시 쓴다

직무 중심 채용은 "분야 전문성"을 묻지만, 원형 중심은 "어느 단계를 끌 수 있는가"를 묻는다. 한 사람이 2~3개 원형에 걸친다는 관찰은, 좁은 전문가보다 단계를 넘나드는 사람의 가치를 키운다. 평가도 "엔지니어로서 잘했나"가 아니라 "이 제품 단계에 맞는 원형을 채웠나"로 바뀔 수 있다. 이는 스타트업의 오랜 상식과도 통한다 — 초기엔 폭넓은 제너럴리스트를 먼저 뽑고, 성숙할수록 전문화한다는 First Round Review류의 단계별 팀 설계가 원형 언어로 다시 표현된 셈이다.

### 3-2. [산업] AI가 직무 경계를 녹인다는 전제가 데이터로 뒷받침된다

Cherny의 전제(직무가 녹는다)는 일화가 아니다. DORA 2025 조사에서 개발자 AI 도구 채택률은 약 90%로 전년 대비 14%p 올랐고, 80% 이상이 생산성 향상을 보고했다. Stack Overflow 2025 조사에서도 응답자의 84%가 AI 도구를 쓰거나 쓸 계획이라고 답했다. AI가 한 사람의 작업 범위를 넓히면서, PM이 직접 프로토타입을 만들고 디자이너가 코드를 만지는 일이 현실이 됐다.

이 흐름은 팀 규모 축소와 맞물린다. 샘 올트먼은 이미 2024년 "1인 10억 달러 기업이 언제 나올지 내기를 건다"고 했는데, AI 없이는 상상할 수 없는 이야기였다. 한 사람이 여러 직무를 가로지를 수 있을 때, 직무보다 원형이 실용적 단위가 된다 — 팀이 작아질수록 "누가 무슨 직함인가"보다 "지금 어떤 원형이 비었나"가 더 절실해지기 때문이다.

### 3-3. [패러다임] 일의 단위가 직함에서 실행 단계로 이동한다

> 엔지니어링·제품·디자인·데이터사이언스가 새로운 종류의 역할로 녹아드는 가운데, 미래의 역할이 어떤 모습일지 생각해봤다.
> — Boris Cherny(Anthropic, Claude Code 창시자), 2026년 6월

Cherny의 첫 문장이 전환을 압축한다. 오랫동안 일을 나누던 기준은 직함이었다. 그 기준이 흐려지면, 사람을 묶는 새 단위가 필요하다. 다섯 원형은 그 빈자리를 "무슨 일을 하는가"로 채우려는 시도다.

## 4. 향후 전망

### 4-1. Three Horizons

| 시점 | 전망 |
|------|------|
| 지금 | 직무 타이틀은 유지되지만, 빠른 팀일수록 원형 조합으로 사람을 본다 |
| 내년 | 채용 공고·역할 정의에 "단계×원형" 언어가 스며든다(특히 AI-native 스타트업) |
| 3년 뒤 | 일부 조직에서 직무 칸이 옅어지고, 제품 단계 기반 팀 편성이 표준 옵션이 된다 |

### 4-2. 리스크와 대응

가장 큰 위험은 원형을 고정 라벨로 오용하는 것이다. 반론이 짚었듯, 사람을 한 원형에 가두면 성장이 막힌다. 원형은 직함을 대체하는 새 칸이 아니라, 제품 단계에 맞춰 움직이는 상태로 다뤄야 한다.

대응 등급은 다음과 같다.

- 즉시: 우리 제품이 어느 단계(pre-PMF/성장/성숙)인지부터 합의하고, 지금 부족한 원형을 짚는다.
- 3~6개월: 채용·역할 정의에 직무뿐 아니라 "어느 원형을 채울 사람인가"를 함께 적는다.
- 1년+: 사람을 한 원형에 묶지 말고, 단계 전환 때 원형도 바뀌도록 경력 경로를 설계한다.

### 4-3. 회고 기준

이 리포트는 첫 발행이라 과거 예측과의 대조는 생략한다. 다음 점검 지표는 (a) "Builder·Prototyper" 같은 원형 언어가 실제 채용 공고에 등장하는지 (b) AI-native 팀의 직무 통합 사례 (c) 이 5원형 틀에 대한 본격 반론·검증 글의 등장이다.

### 4-4. 한 줄 정리

직무는 사라지지 않더라도, 사람을 묶는 기준이 직함에서 실행 단계로 옮겨간다. 질문이 "당신은 무슨 직무인가"에서 "이 제품은 지금 어떤 원형이 필요한가"로 바뀐다. 그리고 그 답은 사람의 직함이 아니라 제품의 성숙도가 먼저 정한다는 것이, Cherny가 던진 진짜 메시지다.

---

## 용어 풀이 (Glossary)

- 원형(archetype): 직무가 아니라 일하는 방식·실행 단계로 사람을 나눈 유형. 여기선 Cherny의 5종.
- PMF(제품-시장 적합, Product-Market Fit): 제품이 시장의 실제 수요에 맞아 떨어지는 상태.
- pre-PMF: 아직 시장 적합을 못 찾은 초기 단계.
- Sweeper: 정리·단순화·성능 최적화를 전담하는 Cherny의 신규 원형.
- Pioneers/Settlers/Town Planners: 개척-정착-도시계획으로 조직을 나눈 Simon Wardley의 프레임(2012).
- 탐색과 활용(exploration/exploitation): 새 지식 탐색과 기존 역량 활용의 균형을 다룬 James March의 개념(1991).

## 참고 자료

1. [Boris Cherny, "five archetypes" 글 (Threads/X, 2026-06-28)](https://x.com/bcherny/status/2071379474277613732)
2. [Boris Cherny — Creator & Head of Claude Code (LinkedIn)](https://www.linkedin.com/in/bcherny/)
3. [STATION F — Boris Cherny 인터뷰 ("11월 이후 코드 한 줄도 직접 안 썼다")](https://stationf.co/news/boris-cherny)
4. [OfficeChai — "'Software Engineer' 타이틀은 사라질 것" (Cherny)](https://officechai.com/ai/software-engineer-title-will-go-away-it-could-be-replaced-by-builder-or-product-manager-claude-code-creator-boris-cherny/)
5. [Simon Wardley — Pioneers, Settlers and Town Planners (2012)](https://blog.gardeviance.org/2012/06/pioneers-settlers-and-town-planners.html)
6. [James G. March — Exploration and Exploitation in Organizational Learning (1991)](https://pubsonline.informs.org/doi/10.1287/orsc.2.1.71)
7. [DORA — 2025 State of AI-assisted Software Development](https://dora.dev/dora-report-2025/)
8. [Stack Overflow — 2025 Developer Survey (AI)](https://survey.stackoverflow.co/2025/ai)
9. [First Round Review — How to Craft Your Product Team at Every Stage](https://review.firstround.com/how-to-craft-your-product-team-at-every-stage-from-pre-product-market-fit-to-hypergrowth/)

<!-- nav-start -->
---

← [이전 2026-06-26](<20260626-AI-심층분석-model-eats-the-harness>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-05](<20260705-AI-심층분석-claude-fable-5-활용법-도입-전략>) →
<!-- nav-end -->
