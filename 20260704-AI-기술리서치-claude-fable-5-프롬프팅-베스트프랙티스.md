# Claude Fable 5 프롬프팅 — 지시를 빼고 컨텍스트를 설계하라

*📅 2026-07-04*

---

> 작성일: 2026-07-04 | 작성: AI 리서치팀

---

## 1. Executive Summary — 프롬프트를 줄이는 것이 Fable 5의 1차 규범이다

**Fable 5는 지시를 열거할수록 나빠진다.** Anthropic은 이 모델 클래스에 맞춰 Claude Code 시스템 프롬프트를 80% 축소했고, 짧은 맥락 기반 스티어링이 장문 하드룰보다 잘 동작한다 [S-14]. 프롬프팅의 무게중심이 지시 열거에서 정보 환경·루프·메모리 설계로 이동한다 [S-01, S-11, S-12].

**상황**: Fable 5는 1M 토큰 컨텍스트·128k 출력·always-on adaptive thinking을 갖춘 장기 자율 에이전트용 모델로 2026-06-09 출시됐다 [S-02, S-06].
**판단**: 이전 모델용 over-prescriptive 프롬프트·스킬은 재검토·제거 대상이며, effort 다이얼과 audit 지시가 핵심 제어축이 됐다 [S-01, S-04].
**액션**: 마이그레이션 전 CLAUDE.md·skills를 자기감사하고, effort는 high로 시작해 워크로드별로 조정하라 [S-01, S-05, S-13].
**신뢰도**: 중간 — 1차 출처 6개(Anthropic 공식 문서 5 + 뉴스 1), peer-reviewed 0개, 재현 코드 공개 0개. 프롬프팅 베스트프랙티스는 표준 벤치마크가 약한 정성-기반 주제다 [S-01, S-13].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| 컨텍스트 / 출력 토큰 | 1M / 128k | 상향 (신규 세대) | 8 | 2026-06-09, [S-02] |
| Claude Code 시스템 프롬프트 축소 | -80% | -80% (vs 이전 세대) | 7 | 2026-07-02, [S-14] |
| safeguard 발동 세션 비율 | <5% | n/a (신규) | 8 | 2026-06-09, [S-06] |
| 감사당 상대 비용 (Fable vs Opus) | 1.25x | +25% (토큰당은 2x) | 5 | 2026-06-11, [S-13] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| 대규모 코드베이스 마이그레이션 사례 | Stripe 5천만 라인 Ruby "수개월→며칠" | [S-06] |

### Top Findings

- **프롬프트를 줄이면 성능이 올라간다**: Anthropic이 Claude Code 시스템 프롬프트를 80% 축소했다 [S-14].
- **effort가 모델 전환보다 나은 레버다**: 공식 문서가 effort 튜닝 우선을 명시한다 [S-05].
- **audit 지시가 상태 조작을 막는다**: tool 결과 대비 진행 주장 감사로 fabricated status report를 거의 제거했다 [S-01].
- **자율성은 비용·통제 리스크를 동반한다**: 두 줄 CSS 문제 해결에 약 $12를 소모한 실사용 관찰이 있다 [S-15].

### Key Insights

- **[연구]** 프롬프팅 베스트프랙티스에 교차 재현된 표준 정량 지표가 0건이라, 정성 서술 의존이 미해결 문제다 [S-09, S-10].
- **[엔지니어링]** thinking 강제 ON·temperature 제거·refusal의 HTTP 200 반환으로 기존 에러 핸들링·파라미터 로직을 새로 짜야 한다 [S-03, S-13].
- **[조직]** 마이그레이션은 코드 교체가 아니라 지식 레이어(CLAUDE.md·skills) 감사 프로젝트로 잡아야 한다 [S-13].

다음 섹션은 Fable 5가 어떤 문제에서 등장했고 왜 지금 프롬프팅 규범이 바뀌는지 본다.

---

## 2. Background & Context — 프롬프트 길이 진화가 역전됐다

이 섹션은 "Fable 5가 무엇이고 왜 지금 프롬프팅 규범이 바뀌는가"에 답한다.

### 2-1. 정의와 범위 — 장기 자율 에이전트용 차세대 모델이다

**Fable 5는 always-on thinking을 가진 장기 실행 에이전트 모델이다.** claude-fable-5는 1M 토큰 컨텍스트를 기본으로 하고 최대 128k 출력 토큰을 낸다 [S-02]. 가격은 input $10/M·output $50/M이며, 동일 스펙·가격의 Mythos 5와 짝을 이룬다 [S-02].

이 모델은 adaptive thinking만 지원한다 [S-02]. thinking:disabled는 오류이며, max_tokens가 thinking과 response의 합산 하드 상한으로 동작한다 [S-03]. raw CoT(Chain of Thought, 사고 연쇄)는 절대 반환하지 않고, thinking.display는 summarized 또는 기본값 omitted다 [S-02].

Mythos 5는 별도 역량 모델이 아니다. 동일 모델에서 safety classifier만 제거한 버전으로, Project Glasswing 승인 고객에게만 배포된다 [S-02, S-06].

### 2-2. 등장 배경과 시간선 — 짧음에서 장문으로, 다시 최소로

**프롬프트 길이는 초기 짧음 → 중기 장문 → Fable 5 최소로 진화 역전됐다.** 초기 모델은 짧은 프롬프트에 예시를 붙였고, 중기 모델은 장문 상세 지시를 선호했으며, Fable 5급은 최소 프롬프트가 우수하다 [S-14].

이 전환은 상용 모델 출시 전부터 학술 흐름으로 예고됐다.

```
2025-11 [S-09]  Behavior-Equivalent Token — 긴 시스템 프롬프트를 단일 [BE] 토큰으로 대체
2025-12 [S-10]  ITR — 스텝별 최소 시스템 프롬프트·tool 부분집합 동적 검색
2026-01 [S-07]  Don't Break the Cache — 3사 프롬프트 캐싱 멀티턴 최초 정량 비교
2026-03 [S-11]  Context Engineering — 프롬프트에서 컨텍스트 엔지니어링 분과로 정식화
2026-04 [S-08]  Many-Tier Instruction Hierarchy — 다출처 지시 충돌 해소 패러다임
2026-06-09 [S-02, S-06]  Fable 5·Mythos 5 출시
2026-06-11 [S-13, S-15]  실무 가이드·1차 실사용 관찰 공개
2026-06-28 [S-12]  Stop Hand-Holding — loop specification 개념 정식화
2026-07-02 [S-14]  Anthropic이 Claude Code 프롬프트 80% 축소 보도
```

**왜 진짜 중요한가**
긴 시스템 프롬프트는 추론 지연·연산 비용·유효 컨텍스트 축소를 유발한다 [S-09]. 학술 연구가 이 문제를 정량화하던 시점에 Fable 5가 나왔고, 실무 규범과 학술 방향이 동시에 "프롬프트를 줄이라"로 수렴했다 [S-09, S-14]. 프롬프트 엔지니어링을 자산으로 축적해 온 조직일수록 그 자산이 부채로 바뀔 수 있다.

다음 섹션은 이 규범 전환이 구체적으로 어떤 프롬프팅 메커니즘으로 작동하는지 본다.

---

## 3. Technical Deep Dive [정성-기반] — 컨텍스트를 설계하고 effort로 조율한다

이 섹션은 "Fable 5를 잘 쓰는 프롬프팅이 무엇으로 이루어졌고 어떻게 동작하는가"에 답한다. 프롬프팅 베스트프랙티스는 수식·표준 벤치마크가 약한 정성-기반 주제이므로, 구성요소 분해와 동작 흐름으로 깊이를 확보한다.

### 3-1. 핵심 메커니즘 — 지시를 빼고 컨텍스트·루프·메모리를 설계한다

**Fable 5 프롬프팅의 특징은 지시 최소화와 스캐폴딩 설계의 결합이다.**

**특징 (구성요소 분해)**: Fable 5 프롬프팅은 네 구성요소로 나뉜다. 첫째, 짧은 맥락 기반 지시다. instruction following이 개선돼 행동을 일일이 열거하는 대신 짧은 지시 한 줄로 대부분 조종된다 [S-01]. 둘째, effort 다이얼이다. 지능·지연·비용을 조절하는 주 제어축으로, 기본 high다 [S-01]. 셋째, 메모리·subagent 스캐폴딩이다. Markdown 1파일 1교훈 메모리와 병렬 subagent 위임을 공식 권장한다 [S-01]. 넷째, audit·boundary 지시다. tool 결과 대비 진행 주장 감사와 명시적 checkpoint를 둔다 [S-01].

**설명 (동작·의사결정 흐름)**: 요청이 들어오면 워크로드 민감도로 effort를 고르고, 최소 컨텍스트를 구성한 뒤 실행 루프를 돌리고, audit·memory로 상태를 검증한다.

```
사용자 요청
     │
     ▼
┌──────────────────────────────┐
│ effort 선택                   │  routine → medium/low
│ (기본 high, 최고 민감만 xhigh)│  최고 민감 → xhigh
└──────────────┬───────────────┘  subagent → low
               ▼
┌──────────────────────────────┐
│ 최소 컨텍스트 구성            │  짧은 지시 + boundary/checkpoint
│ (over-prescription 제거)      │  메모리(Markdown 1파일 1교훈) 로드
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ 실행 루프                     │  병렬 subagent(low) 위임
│ (perceive → act → observe)    │  비동기 통신 + send_to_user
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ audit / memory                │  tool 결과 대비 진행 주장 감사
│                               │  1파일 1교훈으로 학습 기록
└──────────────┬───────────────┘
               ▼
        결과 / 상태 보고
```

effort는 엄격한 토큰 예산이 아니라 텍스트·tool call·thinking 전체에 작용하는 행동 신호다 [S-04]. 저effort는 tool call을 병합·축소하고 preamble을 생략하며, 고effort는 tool call을 늘리고 계획을 설명하며 상세 요약을 낸다 [S-04]. high는 파라미터를 생략한 것과 같은 동작이다 [S-04].

**함의 (So what)**
- **[연구]** 다출처 지시 충돌 해소가 미해결 문제로 남는다. 5단계 미만 고정 role 계층은 실제 에이전트 환경에 부적합하다 [S-08].
- **[엔지니어링]** temperature 파라미터가 제거되고 thinking을 끌 수 없어, 결정성 제어 방식을 바꿔야 한다 [S-13, S-03].
- **[조직]** too prescriptive 스킬·프롬프트 자산을 감사·제거하는 이관 작업을 예산에 넣어야 한다 [S-01].

### 3-2. 주요 변형 / 분류 체계 — 프롬프팅에서 컨텍스트·루프 설계로 계층이 올라간다

**개별 질의 작성은 필요하지만 불충분하다.** 자율 멀티스텝 에이전트 시대에는 정보 환경 전체 설계로 계층이 올라간다 [S-11].

| 계층 | 정의 | 대표 아티팩트 | 근거 |
|------|------|--------------|------|
| 프롬프트 엔지니어링 | 개별 질의 작성 | 단일 프롬프트 | [S-11] |
| 컨텍스트 엔지니어링 | 정보 환경 전체 설계 | 5기준(relevance·sufficiency·isolation·economy·provenance) | [S-11] |
| loop specification | 재사용 자율 실행 아티팩트 | 트리거·목표·검증·중지 규칙·메모리 | [S-12] |

step-by-step 프롬프팅을 대체하는 loop specification은 트리거·목표·검증 단계·중지 규칙·메모리로 구성된 재사용 아티팩트다 [S-12]. Claude Code·Codex 같은 하네스에 이를 건네 자율 수행시키는 실무 전환이 진행 중이다 [S-12].

### 3-3. 구현 고려사항 — effort 시작점과 캐시·데이터 정책을 재설계하라

| 항목 | 요구·값 | 출처 |
|------|---------|------|
| effort 기본값 | high (subagent는 low 권장) | [S-04] |
| 프롬프트 캐시 최소 길이 | 1,024 → 512 토큰 하향 | [S-03] |
| 데이터 보존 | 30일 보존 필수, ZDR(Zero Data Retention) 불가 | [S-02] |
| refusal 처리 | stop_reason:refusal + stop_details.category 신규 로직 | [S-03] |
| thinking | 항상 ON, thinking:disabled는 오류 | [S-03] |

Claude Code의 ultracode는 별도 API effort 레벨이 아니다. xhigh와 멀티에이전트 상시 허가를 결합한 조합이다 [S-04].

**왜 진짜 중요한가**
Fable 5 이관은 파라미터 몇 개 교체가 아니다. temperature 제거·thinking 강제·refusal의 HTTP 200 반환은 기존 코드가 조용히 오동작하게 만든다 [S-03, S-13]. 프롬프트 캐시 최소 길이 하향은 캐싱 전략 재설계 여지를 준다 [S-03]. 구현 레이어 전반을 다시 훑어야 한다.

다음 섹션은 이 프롬프팅 특성이 티어 간에 어떻게 갈리는지 벤치마크와 비교 매트릭스로 본다.

---

## 4. Benchmarks & Evaluation — effort 시작점이 티어를 가른다

이 섹션은 "Fable 5가 다른 티어와 무엇이 어떻게 다른가"에 답한다.

### 4-1. 확보된 정량 근거 — 자체 측정만 존재한다

**교차 재현된 표준 지표는 0건이고, 산발적 자체 측정만 있다.**

| 항목 | Fable 5 | 비교 대상 | 출처 |
|------|---------|-----------|------|
| 최대 effort 응답 중앙값 | 60.8s | Opus 49.0s | [S-13] |
| 시작 지연 | 6.7s | Opus 4.3s | [S-13] |
| 토큰당 비용 | 2x | Opus 기준 | [S-13] |
| 감사당 상대 비용 | 1.25x | Opus 기준 (심층 발견 다수로 상쇄) | [S-13] |
| 시스템 프롬프트 축소 | -80% | 이전 세대 | [S-14] |
| [BE] 토큰 프롬프트 절감 | ~3,000x, 성능 ~98% 유지 | 자체 평가 | [S-09] |

이 표는 기술 자체의 표준 측정이 아니라 단일·소규모 실사용 측정과 자체 구성 벤치마크다 [S-13, S-09]. 표준 정량 지표 부재는 §6에서 미해결 문제 1순위로 다룬다.

![FrontierCode Diamond chart: Claude 5 Fable is already 30% of the way to saturating it](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_key_content_03.webp)
*(FrontierCode Diamond 차트 — Fable 5 벤치마크 관측, 출처: https://www.productcompass.pm/p/claude-fable-5-guide)*

### 4-2. 비교 매트릭스 — Fable 5 vs Opus vs Sonnet vs Haiku vs Mythos 5

| 모델 | effort 권장 시작점 | 주 워크로드 | 가격 (input/output) | ZDR·데이터 보존 | 근거 |
|------|-------------------|------------|--------------------|-----------------|------|
| Fable 5 | high 기본, xhigh는 최고 민감만 | 장기 자율 에이전트·복잡 심층 분석 | $10 / $50 per M | ZDR 불가, 30일 보존 | [S-01, S-04, S-05, S-02] |
| Opus 4.8 | 코딩·에이전트에 xhigh 시작 | 멀티시간 자율 코딩·리팩터·vision·safeguard fallback 대상 | Insufficient evidence | Insufficient evidence | [S-04, S-05] |
| Sonnet 5 | high 기본, 최난도 코딩만 xhigh | 프런티어 지능+속도·코드생성·데이터분석 | Insufficient evidence | Insufficient evidence | [S-04, S-05] |
| Haiku 4.5 | 저effort 지향 (구체값 Insufficient) | 실시간·고볼륨·subagent·프로토타이핑 | Insufficient evidence | Insufficient evidence | [S-05] |
| Mythos 5 | Fable 5와 동일 | Fable 5 동일 역량, safeguard만 제거 | Fable 5와 동일 | Fable 5와 동일 | [S-02, S-06] |

**왜 다른가**: Fable 5는 저effort도 이전 모델 xhigh 성능을 종종 초과해 시작점 자체가 낮아졌다 [S-03, S-04]. Opus 4.8은 same-task xhigh 권장이 유지되면서, 동시에 Fable 5의 safeguard 거부 쿼리를 받는 fallback 모델로 이중 역할을 한다 [S-05, S-06]. 두 모델의 차이는 능력 순위가 아니라 effort 곡선의 시작점과 안전 위상에서 갈린다.

**선택 기준**: 복잡 컨텍스트 심층 분석·장기 자율은 Fable 5, 단순 질의·저지연 재라우팅 대상은 Opus 4.8, 고볼륨·subagent는 Haiku 4.5를 쓴다 [S-05, S-13]. 티어 분기 판단의 1차 기준은 모델 전환이 아니라 effort 튜닝이라고 공식 문서가 명시한다 [S-05].

### 4-3. 재현성 평가 — 독립 재현 자료는 없다

**본 주제의 정량 근거는 재현 코드가 0건이다.** [BE] 토큰·ITR·감사 비용 측정은 모두 자체 측정 또는 자체 구성 벤치마크로 외부 재현이 불가하다 [S-09, S-10, S-13]. Anthropic의 SOTA·Stripe 사례도 자사 발표로 독립 검증 전이다 [S-06].

**왜 진짜 중요한가**
티어 선택을 벤치마크 표 하나로 끝낼 수 없다. 확보된 수치는 방향성만 주고, 조직은 자체 use case 평가셋을 먼저 구축해야 한다 [S-05]. 공식 문서 스스로 업그레이드 판단의 최우선 단계로 자체 벤치마크 구축을 든다 [S-05].

다음 섹션은 학계·산업이 이 모델을 실제로 어떻게 받아들이는지 최소한으로 본다.

---

## 5. Adoption — 학계와 산업 (최소화)

이 섹션은 "누가 어떻게 Fable 5를 받아들이고 있는가"에 답한다. 본 주제는 시장 신호가 0건이라 채택 신호로만 짧게 구성한다.

### 5-1. 학계·기술 채택 — 컨텍스트·루프 설계 연구가 규범을 앞질렀다

컨텍스트 엔지니어링을 독립 분과로 정식화하는 흐름, loop specification 개념화, Many-Tier Instruction Hierarchy 제안이 Fable 5 출시 전후로 연달아 등장했다 [S-11, S-12, S-08]. 프롬프트 캐싱을 멀티턴 에이전트에서 정량 비교한 연구도 나왔다 [S-07].

### 5-2. 산업 채택 — 기술 통합 사례 중심

Anthropic은 자사 제품 Claude Code에 이 규범을 먼저 적용해 시스템 프롬프트를 80% 축소했다 [S-14]. 고객 사례로 Stripe의 5천만 라인 Ruby 코드베이스 마이그레이션이 "수개월을 며칠로" 압축했다고 인용된다 [S-06]. 단, 자사 발표로 독립 검증 전이다 [S-06]. 시장 신호(펀딩·M&A 등)는 본 주제에서 0건이다.

### 5-3. 성숙도 + IRL 종합 진단

- **성숙도**: 과열기 — 출시 직후 규범 전환과 실무 가이드가 동시에 쏟아지는 단계다 [S-13, S-14].
- **IRL**: 8 — Anthropic 자사 제품 default 채택 + 다수 실무 가이드 [S-14, S-13].
- **도입 시점**: 즉시 — API·Claude Code로 즉시 사용 가능하나, 지식 레이어 감사 선행 권장 [S-13].

**함의 (So what)**
- **[연구]** 프롬프트 캐싱 3사 비교의 수치 결론이 미공개라, 캐싱 전략의 정량 근거가 아직 얇다 [S-07].
- **[엔지니어링]** 병렬 subagent에 low effort를 주고 오케스트레이션·비동기 통신으로 위임하는 구조가 표준이 된다 [S-04, S-01].
- **[조직]** 배포 전 CLAUDE.md·skills 자기감사를 의무 단계로 넣어야 한다 [S-13].

**왜 진짜 중요한가**
채택은 빠르지만 검증 인프라가 뒤처져 있다. 자사 발표와 소수 실무 관찰이 근거의 대부분이라, 조직은 벤더 주장을 자체 평가셋으로 되짚어야 한다 [S-05, S-06]. 채택 속도에 검증 성숙도를 맞추는 것이 실무 과제다.

다음 섹션은 이 모델의 명시된 한계와 gotchas를 본다.

---

## 6. Limitations & Open Problems — 조용한 전환이 가장 큰 함정이다

이 섹션은 "Fable 5의 한계와 아직 풀리지 않은 문제가 무엇인가"에 답한다.

### 6-1. 미해결 문제 1순위 — 정량 평가 표준 부재

**프롬프팅 베스트프랙티스에 교차 재현된 표준 지표가 없다.** 본 주제는 수식·표준 벤치마크가 없어 정성 서술에 의존한다 [S-09, S-10, S-13]. effort별 지연·감사 비용·[BE] 토큰 절감 같은 산발적 자체 측정만 있고, 교차 재현된 표준 지표는 0건이다 [S-13, S-09].

파생되는 공백들도 모두 Insufficient evidence다.
- Opus·Sonnet·Haiku의 가격·ZDR 정량 비교 [S-02].
- smaller-system-prompt의 Fable vs Opus 정량 성능 비교 [S-14].
- fabricated status report 감소율의 독립 검증 [S-01].
- 한국어 등 비영어 워크로드 프롬프팅 사례.

### 6-2. 명시된 한계 (Author-stated) — gotchas 목록

- **thinking 강제 ON**: 끌 수 없고, thinking:disabled는 오류다 [S-13, S-03].
- **temperature 제거**: 결정성 제어 파라미터가 사라졌다 [S-13].
- **silent fallback**: --effort 오타 시 머신 저장값으로 조용히 복귀한다 [S-13].
- **최대 effort 불안정**: 중앙값 60.8s vs Opus 49.0s로 가장 느리고 불안정하다 [S-13].
- **비용**: 두 줄 CSS 문제에 약 $12를 쓴 실사용 관찰이 있다 [S-15].
- **마이그레이션**: reasoning 재현 지시가 reasoning_extraction refusal을 유발해 Opus 4.8 fallback을 늘린다 [S-01].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 |
|------|------|------|
| 정확성 | fabricated status report | tool 결과 대비 진행 주장 audit 지시 [S-01] |
| 견고성 | 프롬프트 인젝션 전복 시 데이터 유출·시스템 침해 | 코딩 에이전트 샌드박싱 필수 [S-15] |
| 설명가능성 | raw CoT 미반환, 자동 티어 강등이 조용함 | thinking.display summarized 활용, 강등 로깅 [S-02, S-15] |
| 운영 | refusal이 HTTP 200으로 반환 | stop_reason·category 신규 처리 로직 구현 [S-03] |

![Overall level of misaligned behaviors from our automated alignment assessment](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_architecture_01.webp)
*(자동 얼라인먼트 평가의 misaligned behavior 수준 차트, 출처: https://www.anthropic.com/news/claude-fable-5-mythos-5)*

**왜 진짜 중요한가**
가장 큰 위험은 "조용한 전환"이다. --effort 오타의 silent fallback, 리소스 한계 시 자동 Opus 다운그레이드, HTTP 200 refusal은 모두 사용자가 알아채기 어렵다 [S-13, S-15, S-03]. 같은 '조용한 전환'을 벤더는 안전 장치로, 실사용자는 통제 상실로 상반되게 해석한다 [S-06, S-15]. 관측성(observability)을 프롬프팅과 같은 우선순위로 설계해야 한다.

다음 섹션은 12~24개월 전망과 도입 경로를 본다.

---

## 7. Outlook — 검증 인프라가 다음 병목이다

이 섹션은 "앞으로 12~24개월 Fable 5 프롬프팅이 어떻게 진화하고 우리는 무엇을 준비할지"에 답한다.

### 7-1. Three Horizons 전망

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| H1 (단기) | ~6개월 | 조직들이 over-prescriptive 스킬 감사·제거를 이관 표준 절차로 채택한다 (가능성 높음 >60%) | Anthropic 후속 문서가 감사 절차를 명문화하지 않으면 기각 |
| H2 (중기) | 1~2년 | loop specification·컨텍스트 엔지니어링이 프롬프트 라이브러리를 대체하는 1차 자산이 된다 (시나리오 <60%) | 개별 프롬프트 튜닝이 주류로 남으면 기각 |
| H3 (장기) | 3~5년 | 프롬프팅 베스트프랙티스에 교차 재현 가능한 표준 평가셋이 등장한다 (시나리오 <60%) | 표준화 시도가 벤더별 자체 벤치마크에 머물면 기각 |

### 7-2. Watchlist — 다음 분기 추적 지표

- fabricated status report 감소율의 독립 재현 결과 [S-01].
- 프롬프트 캐싱 3사 비교의 수치 결론 공개 여부 [S-07].
- Opus·Sonnet·Haiku 가격·ZDR 정량 비교 문서 [S-02].

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| PoC | 자체 use case 평가셋 구축 + effort high 기본 테스트 | ~3개월 | 평가셋 통과율 기준선 확보 [S-05] |
| 준비 | CLAUDE.md·skills 자기감사, over-prescriptive 제거 | 3~6개월 | refusal·fallback 로깅 계측 [S-13] |
| 확장 | loop specification·메모리 스캐폴딩 표준화, subagent low effort 위임 | 6개월+ | 감사당 비용·상태 조작률 추적 [S-01, S-04] |

### 7-4. 회고

이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

---

## 8. References

> Tier 0 비율: 40% (절대 수 6개). Tier 3 비율: 6.7% (1개, ≤10% 충족). Reproducible: 0개. Peer-reviewed: 0개.

### 8-1. Peer-reviewed

- 해당 없음 (수집 자료 중 peer-review 확인 0건).

### 8-2. Preprint

- **S-07** | Lumer et al. | "Don't Break the Cache: An Evaluation of Prompt Caching for Long-Horizon Agentic Tasks" | arXiv:2601.06007 (2026) | [Don't Break the Cache: An Evaluation of Prompt Caching for Long-Horizon Agentic Tasks](https://arxiv.org/abs/2601.06007v2) | Tier 1
- **S-08** | Zhang et al. | "Many-Tier Instruction Hierarchy in LLM Agents" | arXiv:2604.09443 (2026) | [Many-Tier Instruction Hierarchy in LLM Agents](https://arxiv.org/abs/2604.09443v3) | Tier 1
- **S-09** | Dong et al. | "Behavior-Equivalent Token: Single-Token Replacement for Long Prompts in LLMs" | arXiv:2511.23271 (2025) | [Behavior-Equivalent Token: Single-Token Replacement for Long Prompts in LLMs](https://arxiv.org/abs/2511.23271v1) | Tier 1
- **S-10** | Franko | "Dynamic System Instructions and Tool Exposure for Efficient Agentic LLMs (ITR)" | arXiv:2602.17046 (2025) | [Dynamic System Instructions and Tool Exposure for Efficient Agentic LLMs (ITR)](https://arxiv.org/abs/2602.17046v1) | Tier 1
- **S-11** | Vishnyakova | "Context Engineering: From Prompts to Corporate Multi-Agent Architecture" | arXiv:2603.09619 (2026) | [Context Engineering: From Prompts to Corporate Multi-Agent Architecture](https://arxiv.org/abs/2603.09619v2) | Tier 1
- **S-12** | Macedo | "Stop Hand-Holding Your Coding Agent" | arXiv:2607.00038 (2026) | [Stop Hand-Holding Your Coding Agent](https://arxiv.org/abs/2607.00038v1) | Tier 1

### 8-3. 기업 Research-grade (모델 카드·공식 문서)

- **S-01** | Anthropic | "Prompting Claude Fable 5" | Claude Platform Docs (2026-06-09) | [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5) | Tier 0
- **S-02** | Anthropic | "Introducing Claude Fable 5 and Claude Mythos 5" | Claude Platform Docs (2026-06-09) | [Introducing Claude Fable 5 and Claude Mythos 5](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5) | Tier 0
- **S-03** | Anthropic | "Migrating from Claude Opus 4.8 to Claude Fable 5" | Claude Platform Docs (2026-06-09) | [Migrating from Claude Opus 4.8 to Claude Fable 5](https://platform.claude.com/docs/en/about-claude/models/migration-guide) | Tier 0
- **S-04** | Anthropic | "Effort" | Claude Platform Docs | [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) | Tier 0
- **S-05** | Anthropic | "Choosing the right model" | Claude Platform Docs | [Choosing the right model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) | Tier 0
- **S-06** | Anthropic | "Claude Fable 5 and Claude Mythos 5" | anthropic.com/news (2026-06-09) | [Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) | Tier 0

![Introducing Claude Fable 5 and Claude Mythos 5](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_key_content_02.webp)
*(Introducing Claude Fable 5 and Claude Mythos 5, 출처: https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)*


![Prompting Claude Fable 5](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260704/20260704_tech-research_key_content_01.webp)
*(Prompting Claude Fable 5, 출처: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)*


### 8-4. 기업 Engineering-grade

- **S-13** | Paweł Huryn | "Claude Fable 5 for PMs: Ultimate Guide" | Product Compass (2026-06-11) | [Claude Fable 5 for PMs: Ultimate Guide](https://www.productcompass.pm/p/claude-fable-5-guide) | Tier 2
- **S-14** | Matthias Bastian | "Anthropic cut 80 percent of Claude Code's system prompt" | The Decoder (2026-07-02) | [Anthropic cut 80 percent of Claude Code's system prompt](https://the-decoder.com/anthropic-says-it-cut-80-percent-of-claude-codes-system-prompt-because-fable-5-models-want-a-smaller-system-prompt/) | Tier 2



### 8-5. 보조 자료 (블로그)

- **S-15** | Simon Willison | "Claude Fable is relentlessly proactive" | simonwillison.net (2026-06-11) | [Claude Fable is relentlessly proactive](https://simonwillison.net/2026/Jun/11/fable-is-relentlessly-proactive/) | Tier 3

### 8-6. 코드·체크포인트·데이터셋

- 해당 없음 (본 주제는 재현 코드 공개 0건).

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: Claude Fable 5, claude-fable-5, Fable 5 prompting, Claude Mythos 5, effort level, smaller system prompt, long-horizon agentic
- 검색 연도 범위: 2025~2026
- 도구: arXiv API + WebSearch + WebFetch (16회)
- 검증 절차: tech-source-credibility v1.1 프레임워크
- 종합 절차: tech-critical-synthesis v1.1 6단계 (특징·설명·차이점 3축)
- mechanism_quantifiable: no (정성-기반 escape 적용)

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 6 | 40% |
| Tier 1 | 6 | 40% |
| Tier 2 | 2 | 13.3% |
| Tier 3 | 1 | 6.7% |
| Reproducible | 0 | 0% |
| Peer-reviewed | 0 | 0% |
| market_signal | 0 | 0% |
| tech_depth 출처 | 14 | 93.3% |

부분 면제: peer-reviewed·reproducible 0건은 프롬프팅 베스트프랙티스가 표준 벤치마크가 약한 정성-기반 주제이기 때문이다. Tier 0(공식 문서 6) + Tier 1(arXiv 6)로 신뢰도를 확보했다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| CoT | Chain of Thought | 사고 연쇄 (추론 과정) |
| effort | — | Fable 5 지능·지연·비용을 조절하는 행동 신호 다이얼 (max/xhigh/high/medium/low) |
| IRL | Implementation Readiness Level | 구현 준비도 (1~9, NASA TRL 어댑테이션) |
| ZDR | Zero Data Retention | 데이터 무보존 정책 |
| ITR | Instruction-Tool Retrieval | 스텝별 최소 시스템 프롬프트·tool 동적 검색 기법 |
| [BE] | Behavior-Equivalent Token | 긴 시스템 프롬프트를 대체하는 단일 등가 토큰 |
| CE | Context Engineering | 컨텍스트 엔지니어링 (정보 환경 전체 설계) |
| ManyIH | Many-Tier Instruction Hierarchy | 다층 지시 우선순위 충돌 해소 패러다임 |
| loop specification | — | 트리거·목표·검증·중지·메모리로 구성된 재사용 자율 실행 아티팩트 |

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-07-04*

<!-- nav-start -->
---

← [이전 2026-07-04](<20260704-AI-기술리서치-chatgpt-agent-openai-agentic-architecture>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-07-11](<20260711-AI-기술리서치-gpt-5-6>) →
<!-- nav-end -->
