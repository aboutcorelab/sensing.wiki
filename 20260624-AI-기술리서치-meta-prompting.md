# 메타 프롬프팅 — 세 갈래의 정의와 프롬프트 자동화 계층

*📅 2026-06-24 · 🏷️ tech-research*

---

## 1. Executive Summary

**메타 프롬프팅은 한 용어가 세 가지 다른 기술을 가리키며, 공통점은 "프롬프트를 사람이 손으로 쓰지 않는다"는 것이다.** Suzgun & Kalai의 task-agnostic scaffolding(지휘자-전문가 구조), Zhang의 구조 중심 프롬프팅, 그리고 LLM이 프롬프트를 직접 쓰고 최적화하는 자동화 계열로 갈린다 [S-01][S-07][S-09].

**상황**: 동명의 세 갈래가 혼용되며, 각각 추론시 오케스트레이션·구조 템플릿·프롬프트 최적화라는 다른 축에 있다 [S-01][S-07][S-03].
**판단**: 효과는 입증됐으나(Game of 24 67% vs 3%, GSM8K 80.2% vs 71.8%), 단순 작업엔 비용·지연 과부하다 [S-01][S-03][S-12].
**액션**: 다단계 추론·반복 작업엔 메타프롬프팅을, 단순 분류·추출엔 일반 프롬프트를 쓰고 벤더 최적화 툴로 자동화한다 [S-09][S-12][S-15].
**신뢰도**: 높음 — 1차 출처 17개, peer-reviewed/arXiv 논문 8개 + 공식 벤더 문서 6개, 재현 코드 공개 4개(OPRO·PromptBreeder·DSPy·메타프롬프팅). [S-01][S-03][S-05]

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 기준/출처 |
|------|------|--------------|-----|----------|
| Game of 24 (메타프롬프팅+Python, GPT-4) | 67.0% | +64.0pp (vs 표준 3.0%) | 7 | 2024-01, [S-01] |
| GSM8K (OPRO 최적 프롬프트, PaLM 2-L) | 80.2% | +8.4pp (vs "step by step" 71.8%) | 8 | 2023-09, [S-03] |
| GSM8K (PromptBreeder zero-shot, PaLM 2-L) | 83.9% | +23.4pp (vs Plan-and-Solve+ 60.5%) | 7 | 2023-09, [S-04] |
| DSPy vs 표준 few-shot (GPT-3.5) | +25% 이상 | 전문가 시연 대비 +5~46% | 8 | 2023-10, [S-05] |
| 메타프롬프팅 매크로 평균 (vs 표준) | +17.1% | Python 없을 때 +6.6pp | 7 | 2024-01, [S-01] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| Anthropic 프롬프트 생성기 분류 정확도 향상 | +30% (멀티라벨 테스트) | [S-13] |
| Vertex 프롬프트 옵티마이저 사례(Augmedix) | 품질 66%→86%, 실행 20s→6s | [S-15] |

**Top Findings**

- Suzgun 메타프롬프팅은 한 LLM이 지휘자가 되어 여러 전문가 페르소나를 호출·통합하며, Python 인터프리터를 전문가로 쓸 수 있다 [S-01].
- OPRO는 "Take a deep breath and work on this problem step by step"을 자동 발견했고, 이는 사람이 쓴 프롬프트를 앞섰다 [S-03].
- OpenAI·Anthropic·Google이 모두 프롬프트 생성·개선 툴을 공식 제공한다 — 메타프롬프팅이 제품화 단계에 들어섰다 [S-09][S-13][S-15].
- 모든 1차 자료가 "단순 작업엔 비용 대비 효과가 낮다"고 경고한다 [S-12][S-15].

### Key Insights

- **[연구]** 세 갈래가 같은 이름을 써서 비교가 어렵다 — 통일된 taxonomy(예: The Prompt Report)가 다음 과제다 [S-06].
- **[엔지니어링]** 프롬프트는 점점 손으로 쓰는 게 아니라 최적화·컴파일되는 산출물이 된다(DSPy) [S-05].
- **[조직]** 멀티콜 루프는 컨텍스트·비용을 키우므로 작업 난도별 적용 게이트가 필요하다 [S-01][S-12].

## 2. Background & Context

### 2-1. 메타 프롬프팅이란 프롬프트 자체를 다루는 프롬프팅이다

**메타 프롬프팅이란 콘텐츠가 아니라 프롬프트의 구조·생성·최적화를 다루는 기법군이다.** 세 갈래로 정리된다 [S-01][S-07][S-09].

- 갈래 A — 오케스트레이션 scaffolding(Suzgun & Kalai): 하나의 고정된 상위 메타프롬프트로 한 LLM이 지휘자가 되어 작업을 쪼개고 전문가 페르소나에게 위임·통합한다. task-agnostic이며 프롬프트를 학습하지 않는다 [S-01].
- 갈래 B — 구조 중심 프롬프팅(Zhang, Yuan, Yao): 예시 나열(few-shot) 대신 구문·형식 템플릿에 집중해 토큰을 아끼고 도메인 범용성을 얻는다 [S-07][S-14].
- 갈래 C — 프롬프트 자동 생성·최적화: LLM이 프롬프트를 쓰거나(OpenAI·Anthropic 툴) 점수 신호로 반복 최적화한다(APE·OPRO·PromptBreeder·DSPy) [S-09][S-02][S-03].

### 2-2. 2022년 APE에서 2024년 제품화까지

**2년 만에 학술 기법에서 클라우드 제품 기능으로 내려왔다.** 시간선은 다음과 같다.

- 2022-11: APE — LLM이 인간 수준 프롬프트 엔지니어임을 보임 [S-02]
- 2023-09: OPRO(LLM을 옵티마이저로) + PromptBreeder(진화적 자기개선) [S-03][S-04]
- 2023-10: DSPy — "프롬프팅이 아니라 프로그래밍" [S-05]
- 2023-11: Zhang의 구조 중심 메타 프롬프팅 [S-07]
- 2024-01: Suzgun task-agnostic scaffolding [S-01]
- 2024-05: Anthropic 프롬프트 생성기 공개; 같은 해 OpenAI Generate·Optimizer, Google Vertex 옵티마이저 [S-13][S-10][S-15]
- 2024-06: The Prompt Report — 33개 용어·58개 기법 taxonomy [S-06]

**왜 진짜 중요한가**: 세 갈래가 같은 단어를 쓰면서 "메타 프롬프팅 효과"를 한 덩어리로 말하면 오해가 생긴다 [S-06]. 비교·도입 결정을 하려면 먼저 어느 갈래인지부터 구분해야 한다. 다음 절은 각 메커니즘을 분해한다.

## 3. Technical Deep Dive — 지휘자-전문가, 구조 템플릿, 최적화 루프

**세 갈래는 "언제 개입하느냐"가 다르다 — 추론 시점, 작성 시점, 학습 시점.**

### 3-1. 구성요소 — 갈래별 핵심 메커니즘

```
[A] 오케스트레이션 (Suzgun)          [C] 최적화 (OPRO/PromptBreeder/DSPy)
   사용자 작업                          초기 프롬프트 + 점수 데이터셋
       │                                    │
   ┌───▼────┐ 지휘자 LLM               ┌────▼─────┐ 옵티마이저 LLM
   │decompose│                          │ 후보 생성 │◄──┐
   └───┬────┘                           └────┬─────┘   │ 궤적(과거
   ┌───┼────┬────┐ 전문가 인스턴스           ▼          │ 프롬프트+점수)
   ▼   ▼    ▼    ▼ (페르소나/Python)     [스코어러로 평가]┘
  E1  E2   E3  Py                            │
   └───┴──통합──┘                       최고 점수 프롬프트 채택

[B] 구조 중심 (Zhang): 예시 대신 구문·형식 템플릿을 채워 추론
```

갈래 A는 추론 시점에 한 LLM을 지휘자·전문가·검증자로 분기시킨다 — 각 전문가는 새 인스턴스로 깨끗한 컨텍스트를 받고, Python 인터프리터도 한 전문가로 호출된다 [S-01]. 갈래 C는 학습 시점에 점수 신호로 프롬프트를 반복 개선한다. OPRO는 메타프롬프트에 과거 프롬프트와 점수의 궤적을 누적해 옵티마이저가 점점 더 나은 후보를 제안하게 한다 [S-03]. PromptBreeder는 진화적 변이를 쓰되, 변이를 일으키는 mutation-prompt 자체도 진화하는 자기참조 구조다 [S-04].

### 3-2. 분류 체계 — 학습 신호 유무가 갈래를 가른다

**프롬프트를 점수로 학습하느냐가 1차 분기다.** APE는 LLM이 후보 지시문을 생성하고 실행 정확도로 선택하는 black-box 탐색이다 [S-02]. DSPy는 한 걸음 더 나가 프롬프트를 손으로 쓰지 않는다 — signature(타입드 입출력 명세)와 module로 파이프라인을 선언하면, 컴파일러(BootstrapFewShot·MIPROv2)가 few-shot 시연과 지시문을 자동 생성·선택한다 [S-05][S-16]. 반면 갈래 A·B는 점수 학습 없이 추론·작성 시점에만 작동한다 [S-01][S-07]. 학계는 이를 black-box 자동 프롬프트 최적화(APO)로 묶어 정리한다 [S-08].

### 3-3. 구현 고려사항 — 옵티마이저·스코어러 두 모델과 평가셋

**최적화 계열은 옵티마이저 모델·스코어러 모델·라벨 데이터셋 세 요소를 요구한다.** OPRO는 PaLM 2-L·gpt-4 등을 옵티마이저로, PaLM 2-L·text-bison을 스코어러로 분리했다 [S-03]. DSPy MIPROv2는 부트스트랩 few-shot 후보 생성 → 근거 있는 지시문 제안 → 검증셋 위에서 베이지안 최적화의 3단계로 조합을 탐색한다 [S-16]. 벤더 툴은 이 과정을 추상화한다 — OpenAI Optimizer는 모순·형식 결함·few-shot 불일치·모호성 4종을 잡는 5개 에이전트 워크플로(병렬 체커 + 조건부 리라이터)로 구현됐다 [S-11].

**왜 진짜 중요한가**: 갈래 C는 평가셋이 없으면 작동하지 않는다 [S-15]. "프롬프트 자동 개선"을 도입하려면 먼저 메트릭·골든셋을 갖춰야 하며, 이게 없으면 벤더 툴조차 일반 베스트프랙티스 리라이트에 그친다. 다음 절은 각 접근의 실측 성과를 본다.

## 4. Benchmarks & Evaluation — 효과는 분명하나 작업 의존적이다

**가장 큰 이득은 추론·탐색형 작업에서 나오고, 단순 작업에서는 작다.**

### 4-1. 대표 벤치마크 성과

| 방법 | 벤치마크·모델 | 성과 | 기준선 | 출처 |
|------|--------------|------|--------|------|
| 메타프롬프팅+Python | Game of 24, GPT-4 | 67.0% | 표준 3.0% | [S-01] |
| 메타프롬프팅+Python | Checkmate-in-One, GPT-4 | 57.2% | 표준 36.4% | [S-01] |
| APE | Instruction Induction 24종 | 19/24 인간 동급·초과 | IQM 0.810 vs 0.749 | [S-02] |
| OPRO | GSM8K, PaLM 2-L | 80.2% | step-by-step 71.8% | [S-03] |
| OPRO | Big-Bench Hard | 최대 +50% | 인간 설계 프롬프트 | [S-03] |
| PromptBreeder | ETHOS 혐오발언 분류 | 89% | 수작업 약 80% | [S-04] |
| DSPy | GSM8K·HotPotQA, Llama2-13b | few-shot 대비 +65% | 전문가 시연 +16~40% | [S-05] |

### 4-2. 비교 매트릭스 — 다섯 접근의 트레이드오프

| 접근 | 학습 신호 | 자동화 정도 | 대표 성과 | 적용 시점 | 출처 |
|------|----------|------------|----------|----------|------|
| 메타프롬프팅(scaffolding) | 없음(추론시 오케스트레이션) | 낮음(고정 메타프롬프트) | Game of 24 67% | 추론 | [S-01] |
| 구조 중심(Zhang) | 없음(템플릿) | 낮음(수작업 템플릿) | 토큰 효율·범용 | 작성 | [S-07] |
| APE | 실행 정확도로 선택 | 중(생성-선택) | 19/24 인간 초과 | 학습 | [S-02] |
| OPRO·PromptBreeder | 점수 궤적 반복·진화 | 높음(자동 루프) | GSM8K 80~84% | 학습 | [S-03][S-04] |
| DSPy | 메트릭+컴파일러 | 매우 높음(프롬프트 미작성) | few-shot +25% 이상 | 학습 | [S-05] |

**왜 다른가**: 근본 차이는 점수 신호와 적용 시점이다 [S-01][S-03]. 갈래 A·B는 데이터셋 없이 즉시 쓰지만 작업별로 직접 튜닝해야 하고, 갈래 C는 평가셋만 있으면 자동으로 더 나은 프롬프트를 찾지만 옵티마이저·스코어러·골든셋 인프라를 요구한다 [S-15][S-16]. DSPy는 프롬프트를 컴파일 산출물로 바꿔 모델 교체 시 재컴파일만 하면 되지만 학습 곡선이 가파르다 [S-05].

**선택 기준**: 데이터셋이 없고 일회성이면 갈래 A(scaffolding) 또는 벤더 생성기. 반복·운영형이고 평가셋이 있으면 갈래 C(OPRO/DSPy). 모델을 자주 갈아끼우면 DSPy 컴파일이 유리하다 [S-05][S-15].

### 4-3. 재현성 — 코드 공개, 단 수치는 모델 의존

OPRO·PromptBreeder·DSPy·Zhang 메타프롬프팅 모두 코드가 공개돼 재현 가능하다 [S-03][S-05]. 다만 성과 수치는 사용한 모델(PaLM 2-L·GPT-4 등)에 강하게 의존하므로, 다른 모델로 옮기면 재튜닝이 필요하다 [S-15].

**왜 진짜 중요한가**: 공개 코드는 도입 검증을 쉽게 하지만, 논문 수치를 자기 모델에 그대로 기대하면 안 된다 [S-03]. 도입 측은 공개 구현으로 자기 평가셋 위에서 직접 재현해 봐야 한다. 다음 절은 이 기법들이 산업에서 어디까지 채택됐는지 본다.

## 5. Adoption — 학계와 산업

**세 클라우드 벤더가 모두 프롬프트 생성·최적화를 제품 기능으로 출시했다.**

### 5-1. 학계 채택 — 최적화 계열이 주류 연구 축으로

APE·OPRO·PromptBreeder·DSPy는 ICLR 등 주요 학회에 실렸고, 자동 프롬프트 최적화(APO)는 별도 서베이가 나올 만큼 분야가 됐다 [S-02][S-03][S-08]. The Prompt Report는 33개 용어·58개 기법으로 이 난립을 정리했다 [S-06].

### 5-2. 산업 채택 — 벤더 툴과 프레임워크

- OpenAI: Cookbook 메타프롬프팅(상위 모델이 하위 모델용 프롬프트 최적화) + Playground Generate + Prompt Optimizer(5개 에이전트) [S-09][S-10][S-11].
- Anthropic: Console 프롬프트 생성기(2024-05-20, 빈 페이지 문제 해결)와 4단계 프롬프트 개선기(예시 추출→초안→CoT 정제→예시 강화) [S-13][S-12].
- Google: Vertex AI 프롬프트 옵티마이저 — 옵티마이저가 지시문을 패러프레이즈하고 평가 모델이 점수화, 모델 이전(migration)에 특화 [S-15].
- 프레임워크: DSPy(MIPROv2)와 LangChain Promptim이 프롬프트 최적화를 오픈소스로 제공 [S-16][S-17].

### 5-3. 성숙도 진단 — 최적화 계열은 안정기, scaffolding은 회복기

프롬프트 생성·최적화 툴은 안정기(IRL 8)로 3대 벤더가 프로덕션 제공한다 [S-11][S-13][S-15]. 반면 scaffolding형 메타프롬프팅(갈래 A)은 연구→실무 이행 중인 회복기(IRL 7)로, 주로 라이브러리·논문 구현 단계다 [S-01].

**왜 진짜 중요한가**: 벤더 툴(갈래 C)은 지금 바로 쓸 수 있고 scaffolding(갈래 A)은 직접 구현이 필요하다 [S-11][S-01]. 도입 1순위는 평가셋을 갖춰 벤더 옵티마이저부터 붙이는 것이다. 다음 절은 한계를 본다.

## 6. Limitations & Open Problems

**자동화의 이득은 비용·지연·일반화 한계와 짝을 이룬다.**

### 6-1. 명시된 한계 — 단순 작업엔 과부하

Anthropic은 프롬프트 개선기가 "더 길고 철저하지만 더 느린" 출력을 만든다고 명시하고, 지연·비용 민감 앱엔 단순 프롬프트를 권한다 [S-12]. Suzgun도 멀티콜 메타프롬프팅 루프가 긴 메시지 이력으로 "엄청나게 비쌀 수 있고" 큰 컨텍스트 윈도를 요구한다고 적었다 [S-01].

### 6-2. 미해결 문제 — 용어 난립과 일반화

같은 "메타 프롬프팅"이 세 갈래를 가리켜 비교·소통이 어렵다 — 통일 taxonomy가 미해결 과제다 [S-06]. 한 용도로 튜닝한 메타프롬프트가 다른 작업으로 전이되지 않는 일반화 문제도 남는다 [S-15]. 구조 중심 갈래는 "LLM이 해당 작업의 지식을 이미 안다"고 가정해 새 작업에서 성능이 떨어진다 [S-14].

### 6-3. NIST 4축 위험 — 정확성·견고성·설명가능성·운영

- 정확성: 자동 개선 프롬프트가 원본보다 못할 때도 있어 발행 전 수동 검토가 강제된다 [S-11][S-15].
- 견고성: 수치가 모델 의존적이라 모델 교체 시 재튜닝 필요 [S-03].
- 설명가능성: 진화·최적화로 나온 프롬프트가 왜 잘 되는지 해석이 어렵다 [S-04].
- 운영: 멀티콜·평가셋 인프라가 비용·복잡도를 키운다 [S-01].

## 7. Outlook — 12~24개월 전망

**프롬프트는 손으로 쓰는 것에서 평가셋으로 컴파일하는 것으로 이동한다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 벤더 프롬프트 옵티마이저가 표준 개발 워크플로에 편입 [S-11][S-15] |
| H2 (중기) | 1~2년 | DSPy식 "프롬프트 컴파일"이 LLMOps 파이프라인에 통합 [S-05] |
| H3 (장기) | 3~5년 | scaffolding+최적화 결합한 자기개선 에이전트로 수렴 [S-01][S-04] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 2027-Q2까지 주요 LLM 플랫폼이 "평가셋 연결형 프롬프트 최적화"를 기본 제공한다. 가능성 높음(>60%). 기각 조건: OpenAI/Anthropic/Google 중 2곳이 옵티마이저를 폐기하면 틀린 것 [S-11][S-15].
- 2028까지 DSPy식 컴파일이 신규 LLM 앱의 표준 빌드 방식 중 하나로 자리잡는다. 시나리오(<60%). 기각 조건: 학습 곡선 탓에 채택이 정체되면 틀린 것 [S-05].

### 7-3. Watchlist

- 통일 taxonomy(The Prompt Report 후속)의 채택 [S-06]
- 벤더 옵티마이저의 평가셋 연동 기능 강화 [S-11]
- scaffolding과 최적화를 결합한 자기참조 기법(PromptBreeder 계열) [S-04]

### 7-4. 도입 경로 3단계

1. PoC: 벤더 프롬프트 생성기·개선기로 빈 페이지 문제부터 해결한다 [S-13][S-09].
2. 준비: 평가셋(골든 입출력)과 메트릭을 만들어 옵티마이저를 붙인다 [S-11][S-15].
3. 확장: 반복·운영형 파이프라인은 DSPy로 컴파일해 모델 교체에 대비한다 [S-05].

## 8. References

### 8-1. Peer-reviewed / arXiv (Tier 0)
- [S-01] Suzgun & Kalai, "Meta-Prompting: Enhancing Language Models with Task-Agnostic Scaffolding" (2024). https://arxiv.org/abs/2401.12954
- [S-02] Zhou et al., "Large Language Models Are Human-Level Prompt Engineers" (APE, ICLR 2023). https://arxiv.org/abs/2211.01910
- [S-03] Yang et al. (Google DeepMind), "Large Language Models as Optimizers" (OPRO, ICLR 2024). https://arxiv.org/abs/2309.03409
- [S-04] Fernando et al. (DeepMind), "Promptbreeder: Self-Referential Self-Improvement Via Prompt Evolution" (2023). https://arxiv.org/abs/2309.16797
- [S-05] Khattab et al. (Stanford), "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (ICLR 2024). https://arxiv.org/abs/2310.03714
- [S-06] Schulhoff et al., "The Prompt Report: A Systematic Survey of Prompt Engineering Techniques" (2024). https://arxiv.org/abs/2406.06608
- [S-07] Zhang, Yuan, Yao, "Meta Prompting for AI Systems" (2023). https://arxiv.org/abs/2311.11482
- [S-08] "A Systematic Survey of Automatic Prompt Optimization Techniques" (2025). https://arxiv.org/abs/2502.16923

### 8-2. 공식 벤더 문서 (Tier 0)
- [S-09] OpenAI Cookbook, "Enhance your prompts with meta prompting." https://developers.openai.com/cookbook/examples/enhance_your_prompts_with_meta_prompting
- [S-10] OpenAI, "Prompt generation guide." https://developers.openai.com/api/docs/guides/prompt-generation
- [S-11] OpenAI, "Prompt Optimizer" (guide + cookbook). https://developers.openai.com/api/docs/guides/prompt-optimizer
- [S-12] Anthropic, "Prompt improver" (docs). https://platform.claude.com/docs/en/docs/build-with-claude/prompt-engineering/prompt-improver
- [S-13] Anthropic, "Prompt generator" (2024-05-20). https://claude.com/blog/prompt-generator
- [S-15] Google Cloud, "Vertex AI Prompt Optimizer." https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/prompt-optimizer

### 8-3. 프레임워크·실무 (Tier 1~2)
- [S-14] Prompt Engineering Guide, "Meta Prompting." https://www.promptingguide.ai/techniques/meta-prompting (Tier 2)
- [S-16] DSPy, "MIPROv2 optimizer" (docs). https://dspy.ai/api/optimizers/MIPROv2/ (Tier 1)
- [S-17] LangChain, "Promptim" (prompt optimization). https://www.langchain.com/blog/promptim (Tier 1)

### 8-4. 코드·데이터셋
- OPRO https://github.com/google-deepmind/opro [S-03] · DSPy https://github.com/stanfordnlp/dspy [S-05] · 메타프롬프팅 https://github.com/meta-prompting/meta-prompting [S-07]

## 9. Appendix

### 9-1. Methodology
deep-research 방식(여러 갈래 웹 검색 → 1차 자료 교차검증 → 인용 종합)으로 진행했다. 학술(arXiv) 갈래와 벤더 문서 갈래를 병렬 수집해, "메타 프롬프팅"의 세 가지 용법을 분리하는 것을 1차 목표로 삼았다. 모든 사실에 [S-NN]을 매핑했다.

### 9-2. Source Audit
- 총 출처 17개 · Tier 0: 14개(82%) · Tier 1: 2개 · Tier 2: 1개.
- 재현 자산: OPRO·PromptBreeder·DSPy·메타프롬프팅 코드 공개.
- 캐비엇: Suzgun 논문은 "MATH" 벤치마크를 보고하지 않는다(Game of 24·Multi-Step Arithmetic Two가 수학류). The Prompt Report의 APE/OPRO 내부 분류 위치는 본 리포트에서 단정하지 않았다. 일부 성과 수치는 서로 다른 모델 베이스 비교라 논문 표기 그대로 인용했다.

### 9-3. Glossary
- 메타 프롬프팅(meta-prompting): 콘텐츠가 아니라 프롬프트의 구조·생성·최적화를 다루는 기법군 [S-01]
- task-agnostic scaffolding: 작업별 맞춤 없이 한 고정 메타프롬프트로 지휘자-전문가를 운용 [S-01]
- 지휘자-전문가(conductor-expert): 한 LLM이 작업을 쪼개 전문가 페르소나에 위임·통합 [S-01]
- APE(Automatic Prompt Engineer): LLM이 지시문을 생성하고 실행 정확도로 선택 [S-02]
- OPRO(Optimization by PROmpting): LLM을 옵티마이저로 써 프롬프트를 반복 개선 [S-03]
- mutation-prompt: 다른 프롬프트를 변형시키는 프롬프트(PromptBreeder에서 자체도 진화) [S-04]
- DSPy signature: 모듈의 타입드 입출력 명세(예: question→answer) [S-05]
- teleprompter/optimizer: few-shot 시연·지시문을 자동 생성·선택하는 DSPy 컴파일러 [S-05][S-16]
- APO(Automatic Prompt Optimization): 모델 파라미터 접근 없이 프롬프트 공간을 탐색하는 최적화 [S-08]
- LLM-as-judge: 다른 LLM 출력을 루브릭으로 채점하는 평가 방식 [S-09]
- IRL(Implementation Readiness Level): 도입 성숙도 1~9 라벨

<!-- nav-start -->
---

← [이전 2026-06-23](<20260623-AI-기술리서치-claude-code-advanced-features>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-28](<20260628-AI-기술리서치-ai-agent-3events-4axes>) →
<!-- nav-end -->
