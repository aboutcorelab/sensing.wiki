# Jev의 193.6배는 회사 측정, 5~18배는 제3자 보고다: System One Model의 동작·RLCD·성능 주장 검증

*📅 2026-09-19*

---

> 작성일: 2026-09-19 | 작성: AI 기술 리서치팀

---

## 1. 30초 요약

**TypeSafe AI의 Jev가 구조화된 결정을 빠르고 싸게 낸다는 주장은 두 층의 수치로 나뉜다. 회사 자체 평가의 193.6배·444.6배와 제3자가 보고한 5~18배다. 두 수치는 측정 주체와 조건이 달라 합칠 수 없고, 독립 재현은 아직 한 건도 없다.**

Jev는 긴 문장 대신 정해진 타입 안에서 결정 하나를 돌려주는 모델로 발표됐다 [S-32][S-48]. 맞는 작업은 분류·라우팅·실시간 선택처럼 답의 모양이 미리 정해진 일이다 [S-37].

회사 수치는 GPT-6 Astra·Fable 5.1 평균과 비교한 자체 workflow evals 결과이고, 회사 스스로 실제 이득의 상한선이라고 밝혔다 [S-48]. 제3자 쪽에서는 Vercel의 Pranit Sharma가 안전 커맨드 분류기를 GPT-5.6 Luna에서 Jev로 바꿔 5~18배 빠른 결과를 얻었다고 보고했다. 측정 방법은 공개되지 않았다 [S-46].

가장 큰 한계는 공개 범위다. 아키텍처·파라미터 규모·학습 데이터·학습 레시피가 공개되지 않았다 [S-48]. 학습 방식 RLCD는 "Reinforcement Learning for Calibrated Decisions"의 약어다 [S-48][S-32]. 2023년 학계 RLCD(Reinforcement Learning from Contrastive Distillation)와 약어만 같고 전체 명칭과 목적이 다르다 [S-11].

다음 행동은 자기 워크로드에서 소규모 비교를 돌리는 것이다. TypeSafe가 백엔드를 OpenAI·Anthropic API로 바꾸는 비교용 adapter를 공개해 뒀다 [S-40]. 속도·비용과 함께 정확도와 확률 보정을 같이 잰다.

---

## 2. Jev는 어떤 문제를 풀려는가

LLM 호출 상당수는 긴 글이 아니라 도구 호출 인자, JSON, 분류 라벨처럼 정해진 형식의 답을 요구한다. 형식 준수는 정확도와 직결된다. TOOLDEC은 FSM으로 구문을 강제해 Mistral-Instruct의 도구 사용 정확도를 0%에서 52%로 올렸다 [S-22]. 스키마 제약 정확도가 목표인 에이전틱 워크로드에서는 1~12B 소형 모델로 충분하다는 서베이도 있다 [S-45].

### 지금의 표준 해법: 문법 제약 디코딩

표준은 문법 제약 디코딩(grammar-constrained decoding, 이하 GCD)이다. GCD는 자기회귀 생성의 매 스텝에서 스키마에 어긋나는 토큰을 가린다.

Outlines 논문은 이 과정을 유한 상태 기계(FSM) 상태 전이로 재정식화했다 [S-26]. XGrammar는 문맥자유문법(CFG)에서 문맥과 무관한 토큰을 미리 컴파일하고 나머지만 런타임에 검사한다 [S-03]. XGrammar는 vLLM·SGLang·TensorRT-LLM·MLC-LLM의 기본 구조화 생성 백엔드다 [S-42].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_key_content_05.webp" alt="Fast, Flexible and Portable Structured Generation. Contribute to mlc-ai/xgrammar development by creating an account on GitHub." />
<figcaption><em>Fast, Flexible and Portable Structured Generation. Contribute to mlc-ai/xgrammar development by creating an account on GitHub., 출처: https://github.com/mlc-ai/xgrammar</em></figcaption>
</figure>


### 기존 해법의 병목

첫째는 계산 비용이다. 출력 토큰마다 forward pass와 마스크 계산이 붙는다. 마스크를 줄이는 연구가 계속 나온다. 파서 스택 분류기는 마스크 계산을 최대 700배 [S-12], CFGzip은 전체 제약 생성 시간을 최대 7.5배 줄였다 [S-30].

둘째는 품질이다. GCD는 LLM의 분포를 왜곡해 문법에는 맞지만 품질이 낮은 출력을 낼 수 있다 [S-08]. 형식 제약이 엄격할수록 추론 태스크 성능이 더 떨어진다 [S-19].

셋째는 보안이다. GCD를 이용한 공격으로 10개 LLM·4개 벤치마크에서 악성 코드 생성 성공률이 30%p 이상 올랐다 [S-29].

### Jev가 겨냥한 지점

Jev는 결정 하나가 필요할 때 문장 생성을 거치지 않는 설계로 받아들여졌다. 공개 토론은 이를 범용 생성을 포기하고 빠른 타입 추론을 얻은 설계로 요약했다 [S-37]. 회사가 밝힌 응답 속도는 70~500ms다 [S-32].

입력은 판단할 상황과 타입 정의, 출력은 그 타입의 값이다. 모델 내부 구조는 공개되지 않았다.

---

## 3. Jev는 어떻게 작동하는가: 공개된 것과 공개되지 않은 것

### 확인된 것

"System One Model"은 TypeSafe가 붙인 제품 카테고리 이름이다 [S-48]. 이번 조사에서 이 용어를 쓴 학술 출처나 Kahneman System 1 이론과의 기술적 연결 자료는 찾지 못했다.

공식 Python SDK README에 `system_one` 메서드 사용 예시가 있고 [S-38], TypeScript/JavaScript SDK도 있다 [S-39]. Vercel AI Gateway로도 호출할 수 있다 [S-47]. 회사가 밝힌 입력 가격은 백만 토큰당 0.042달러다 [S-32]. heise.de는 회사 수치를 검증 없이 재인용하면서 설명 부족을 투명성 문제로 지적했다 [S-32]. 공개 데모는 Jev가 게임 Doom의 행동을 결정하는 장면이다 [S-34].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_06.webp" alt="A dark software dashboard shows a Doom game window, code panels, and connected flowchart diagrams." />
<figcaption><em>A dark software dashboard shows a Doom game window, code panels, and connected flowchart diagrams., 출처: https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711</em></figcaption>
</figure>


### 확인되지 않은 것

공식 발표문은 코드·체크포인트·데이터셋·학습 레시피 공개도, 아키텍처·파라미터 규모도 언급하지 않는다 [S-48]. 학습 방식 이름의 "Calibrated Decisions"와 공개 토론의 보정된 확률 출력 관련 코멘트는 결정과 함께 확률이 나온다는 점을 시사한다 [S-32][S-37]. 확률 필드의 존재와 형식은 공식 스펙으로 확인하지 못했다.

### 외부 관찰자의 해석: 단일 forward pass

한 개인 블로그 필자는 Jev가 자기회귀 생성을 포기하고 단일 forward pass로 구조화 출력을 낸다고 분석했다(회사가 확인한 사실은 아닌 필자 개인의 해석) [S-33].

생성 스텝을 줄이는 연구도 있다. Mask-Predict는 타깃 전체를 동시에 예측하고 확신 낮은 단어만 고친다 [S-02]. Control-DAG는 비자기회귀 모델에 유한 상태 오토마타로 어휘·길이 제약을 건다 [S-06]. 둘 다 Jev의 구조라는 근거는 아니며 배경일 뿐이다.

### 작은 예시 하나 따라가기

작성자가 구성한 예시다. 고객 문의 "지난주 주문한 신발 사이즈가 안 맞아서 바꾸고 싶다"를 `환불`·`교환`·`배송문의`·`상담원연결` 중 하나로 분류한다.

```tex
[A] 자기회귀 LLM + 문법 제약 디코딩   (공개 메커니즘: S-26, S-03)

 문의 + JSON 스키마 ──> 스키마를 FSM/CFG로 컴파일
                           │
                           v
   ┌──> forward pass ──> 로짓 ──> 허용 토큰 마스크 ──> 토큰 선택 ──┐
   └────────────── 상태 전이 (종료 상태가 아니면 반복) <──────────┘
                           │
                           v
                  {"intent": "교환"}

[B] 결정 전용 출력   (외부 관찰자 해석: S-33, 실제 구조는 비공개)

 문의 + 타입 정의 ──> forward pass 1회 ──> 타입 값 "교환" (+ 확률로 추정)
```

[A]에서 모델은 `{`, `"intent"`, `:`, 값, 닫는 괄호를 차례로 만든다. 스텝마다 forward pass와 마스크 계산이 한 번씩 든다 [S-26]. `{"intent": "`처럼 선택지가 하나뿐인 구간은 .txt의 Coalescence처럼 모델 호출을 건너뛸 수 있다 [S-44]. 그러면 판단은 네 값 중 하나를 고르는 지점에 남는다.

[B]는 그 한 지점만 계산하는 구조로 해석된다 [S-33]. 여기서부터는 작성자의 추론이다. baseline이 답 앞에 긴 텍스트를 생성하면 속도 격차가 커지고, prefill로 답 위치만 읽으면 격차가 작아진다. 5장의 수치 차이를 읽을 때 이 점이 중요하다.

### RLCD: 같은 약어, 다른 개념

TypeSafe는 Jev의 학습 방식을 "Reinforcement Learning for Calibrated Decisions", 즉 RLCD로 정의한다 [S-48][S-32]. 학계에는 같은 약어의 선행 연구가 있다. Yang, Klein, Celikyilmaz, Peng, Tian의 ICLR 2024 논문 "Reinforcement Learning from Contrastive Distillation"이다 [S-11].

| 항목 | TypeSafe RLCD | 학계 RLCD (Yang et al.) |
|---|---|---|
| 전체 명칭 | Reinforcement Learning for Calibrated Decisions [S-48] | Reinforcement Learning from Contrastive Distillation [S-11] |
| 다루는 문제 | 명칭상 결정의 보정 | 언어모델 정렬용 선호 데이터 생성 [S-11] |
| 방법 | 공개 자료 없음 [S-48] | 대조 프롬프트로 선호 쌍 생성, 보상모델 불필요 [S-11] |
| 서로의 관계 | 발표문이 학계 RLCD를 언급하지 않음 [S-48] | 2023년 공개로 Jev보다 앞섬 [S-11] |

TypeSafe의 명칭은 보정(calibration, 부록 B 참고)을 목표로 삼는다고 읽히지만 보상 설계와 데이터는 공개되지 않았다. 표준 RLHF와도 구조가 다르다. RLHF는 보상모델 학습 후 PPO·KL 페널티로 미세조정하는 3단계이며 대조 프롬프트 학습을 다루지 않는다 [S-16].

따라서 학계 RLCD의 실험 결과를 Jev 학습의 근거로 옮기면 안 된다. TypeSafe가 학계 개념을 변형해 차용했는지, 우연히 같은 약어를 쓴 것인지도 현재 자료로는 판단할 수 없다.

---

## 4. 문법 제약 디코딩·Structured Outputs·분류기 헤드와 무엇이 다른가

같은 조건에서 측정한 수치가 없어 순위는 매기지 않고 설계 원리로 비교한다.

| 접근 | 설계상 차이 | 유리한 조건 | 제약 | 근거 |
|---|---|---|---|---|
| 문법 제약 디코딩 (Outlines·XGrammar·guidance) | 자기회귀 생성을 유지하고 토큰마다 FSM·CFG 마스크 적용 | 임의 스키마, 자체 호스팅, 주요 서빙 스택 기본 탑재 | 마스크 오버헤드, 분포 왜곡, 추론 저하, 공격 표면 | [S-26][S-03][S-43][S-42] / [S-08][S-19][S-29] |
| OpenAI Structured Outputs·JSON mode | API 레벨의 관리형 제약 기능 | 별도 서빙 없이 바로 사용 | 내부 메커니즘을 이번 조사에서 확인하지 못함 | [S-15] |
| 판별형 분류기·reranker 헤드 | 생성 없이 forward pass 한 번으로 점수·라벨 산출 | 라벨이 고정된 대량 분류 | Jev와 직접 비교한 1차 자료 없음 | 배경 [S-02][S-06] |
| 표준 RLHF | 보상모델 학습 후 PPO+KL 미세조정 | 범용 생성 모델의 선호 정렬 | 대조 프롬프트 학습을 다루지 않아 RLCD와 구조가 다름 | [S-16] |
| Jev | 결정만 출력하는 전용 모델로 발표, 구조 비공개 | 분류·라우팅·실시간 결정 | 자유 형식 설명 없음, 독립 평가 없음 | [S-48][S-37][S-32] |

### 문법 제약 디코딩과의 차이

GCD의 강점은 범용성과 검증 가능성이다. 로짓에 접근할 수 있으면 모델 크기와 무관하게 붙일 수 있다 [S-01]. JSONSchemaBench는 실세계 JSON 스키마 1만 개로 Guidance·Outlines·Llamacpp·XGrammar·OpenAI·Gemini를 효율·커버리지·품질 3축으로 평가하고 코드·데이터를 공개했다 [S-15]. 가속 수치 대부분은 개발자 자체 측정이다. XGrammar 저자 그룹은 Llama-3-8B 엔드투엔드 기준 JSON 14배, CFG 80배를 보고했다 [S-36].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_key_content_06.webp" alt="Automata-based constraints for language model decoding" />
<figcaption><em>Automata-based constraints for language model decoding, 출처: https://research.google/pubs/automata-based-constraints-for-language-model-decoding/</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_05.webp" alt="MLC | Achieving Efficient, Flexible, and Portable Structured Generation with XGrammar" />
<figcaption><em>MLC | Achieving Efficient, Flexible, and Portable Structured Generation with XGrammar, 출처: https://blog.mlc.ai/2024/11/22/achieving-efficient-flexible-portable-structured-generation-with-xgrammar</em></figcaption>
</figure>


Jev는 범용성을 버리고 출력 공간을 좁혔다. GCD의 분포 왜곡은 토큰 단위 마스킹에서 생기는데 [S-08], Jev는 토큰 단위 생성을 하지 않는 것으로 해석된다 [S-33]. 그 해석이 맞아도 틀린 선택지를 확신 있게 고르는 오류는 남는다. S-33 필자는 "환각 불가능"이라는 주장이 선택 오류를 의미론적으로 피해 간 표현이라고 비판했다 [S-33].

### OpenAI Structured Outputs와의 차이

OpenAI 공식 문서는 접근이 막혀(HTTP 403) 검증 자료에서 빠졌으므로 내부 메커니즘은 다루지 않는다. 확인되는 사실은 JSONSchemaBench가 OpenAI를 평가 대상에 포함했다는 점뿐이다 [S-15]. Jev와 같은 조건에서 비교한 공개 자료는 없다.

### 판별형 분류기 헤드와의 차이

forward pass 한 번으로 결정한다는 점에서 Jev는 전용 분류기와 닮았다. 전용 분류기는 보통 학습 시점에 라벨 집합을 고정한다. Jev가 호출 시점의 타입 정의를 그대로 처리하는지가 둘을 가르는 질문인데, 공개 자료로 확인하지 못했다. 도입 전 첫 확인 항목이다.

### 선택 기준

앞의 사실을 바탕으로 한 작성자의 기준이다. 출력이 긴 JSON이거나 자유 텍스트 필드가 섞이면 GCD가 맞다. Outlines·XGrammar는 Apache-2.0, guidance는 MIT다 [S-41][S-42][S-43]. 라벨이 고정되고 학습 데이터가 충분하면 전용 분류기도 후보다. 선택지가 짧고 지연이 중요한 결정이면 Jev를 파일럿할 이유가 있다.

---

## 5. 193.6배와 5~18배, 어느 수치를 믿을 수 있는가

### 평가 자료의 구성

검증 출처 48건 중 34건은 개발 주체가 자기 방법을 스스로 평가한 자료다. Outlines·XGrammar 같은 학술 논문도 여기에 들어간다. 12건은 제3자가 측정하거나 보도한 자료, 2건은 커뮤니티 의견이다. 독립 재현은 0건이다.

Jev를 직접 다룬 제3자 자료는 5건이다 [S-32][S-34][S-35][S-46][S-47]. 그중 TypeSafe 밖에서 나온 성능 관측은 TechCrunch가 전한 코멘트 두 개뿐이다 [S-46]. 나머지는 회사 수치의 재인용이거나 채택률이다.

### 회사 자체 측정

아래 수치는 모두 TypeSafe가 설계하고 실행한 평가에서 나왔다. 언론과 플랫폼이 인용해도 측정 주체는 바뀌지 않는다.

| 수치 | 비교 대상 | 지표 | 워크로드·조건 | 출처 |
|---|---|---|---|---|
| 속도 193.6배 | GPT-6 Astra·Fable 5.1 평균 | 속도(지연인지 처리량인지 미공개) | 자체 workflow evals, 방법론 미공개, 상한선으로 자체 명시 | [S-48] |
| 비용 444.6배 절감 | GPT-6 Astra·Fable 5.1 평균 | 비용 | 위와 같음 | [S-48] |
| 0.114초 대 8.566초 | GPT-5.6 Terra | 응답 시간 | 자체 Doom 데모, 기사 제시 범위 40~200배 | [S-34] |
| 비용 238배 절감 | Fable 5.1 | 비용 | 자체 Doom 데모 | [S-34] |
| 70~500ms, 입력 백만 토큰당 0.042달러 | 없음(절대값) | 지연·가격 | 미공개 | [S-32] |

Vercel 블로그와 체인지로그도 193.6배·444.6배를 인용했지만 "TypeSafe reports"라고 밝힌 재전달이다 [S-35][S-47]. 체인지로그는 비교 모델명·워크로드·방법론을 적지 않았다 [S-47]. The Register는 Doom 데모 수치가 TypeSafe 자체 데모에만 근거하며 독립 검증이 없다고 기사에 명시했다 [S-34]. Doom 데모의 두 시간 값은 단위가 같아 비율을 계산할 수 있다. 약 75배이며 기사의 범위 안에 있다.

### 제3자 측정

| 관측 | 주체 | 비교 대상 | 지표·워크로드 | 출처 |
|---|---|---|---|---|
| 5~18배 개선 | Vercel의 Pranit Sharma (안전 커맨드 분류기) | GPT-5.6 Luna | 속도, 측정 방법 미공개 | [S-46] |
| 정확도는 Gemini가 앞서나 비용이 10~20배 | Bryo AI CTO | Gemini | 확인 불가 | [S-46] |
| 출시 24시간 내 유료 팀 약 13% 채택 | Vercel 플랫폼 데이터 | GPT-5.6 대비 2배, Fable 5.1 대비 6배 이상 | 채택률, 성능 지표 아님 | [S-35] |

5~18배는 TypeSafe 밖에서 나온 유일한 속도 관측이나, 전언이며 측정 방법은 공개되지 않았다 [S-46]. Bryo AI CTO는 Jev가 싸다면서도 정확도는 Gemini가 낫다고 말한다 [S-46]. 속도·비용 수치로 정확도를 판단할 수 없다.

### 두 수치가 다른 이유

193.6배와 5~18배는 한 자릿수 이상 차이 난다. 원인은 확정할 수 없고 가능한 설명만 있다. 회사 수치는 방법론이 비공개인 자체 workflow evals에서 나왔다 [S-48]. 5~18배가 실제 게이트웨이 트래픽에서 측정됐는지는 확인되지 않는다 [S-46]. baseline이 답 앞에 텍스트를 많이 생성할수록 격차가 커진다는 점은 3장의 작성자 추론이다. 평균, p95, 최대값 중 무엇으로 집계했는지도 두 자료 모두 밝히지 않았다.

baseline 모델명도 확인 불가다. 공식 발표는 GPT-6 Astra를 [S-48], Doom 데모 기사는 GPT-5.6 Terra를 비교 대상으로 적었다 [S-34]. 같은 모델 표기 차이인지 다른 모델인지 확인되지 않는다.

### 말할 수 있는 것과 없는 것

회사가 자체 조건에서 두 자릿수 이상의 속도·비용 격차를 주장했고, 외부 개발자는 5~18배를 보고했다. 어느 수치가 일반 워크로드를 대표하는지, 정확도와 보정이 어떤지는 아무도 독립적으로 재지 않았다. 벤더 자체 평가이며 독립 재현은 확인하지 못했다.

---

## 6. 직접 적용하거나 재현하는 방법

작성팀은 Jev를 직접 실행하지 않았다. 아래 절차는 공개 문서에 기반한 제안이며 측정값·환경 기록은 없다.

### 공개 자산

| 저장소 | 내용 | 라이선스 | 출처 |
|---|---|---|---|
| [typesafe-ai/typesafe-sdk-python](https://github.com/typesafe-ai/typesafe-sdk-python) | 공식 Python SDK, README에 `system_one` 예시, 최근 커밋 2026-09-18 | MIT | [S-38] |
| [typesafe-ai/typesafe-sdk-js](https://github.com/typesafe-ai/typesafe-sdk-js) | 공식 TypeScript/JavaScript SDK | MIT | [S-39] |
| [typesafe-ai/system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python) | `system_one` 평가 API 백엔드를 OpenAI·Anthropic 등으로 바꾸는 비교용 adapter | MIT | [S-40] |
| [dottxt-ai/outlines](https://github.com/dottxt-ai/outlines) | FSM 기반 제약 디코딩, S-26의 참조 구현 | Apache-2.0 | [S-41] |
| [mlc-ai/xgrammar](https://github.com/mlc-ai/xgrammar) | CFG 기반 엔진, 최근 커밋 2026-09-15 | Apache-2.0 | [S-42] |
| [guidance-ai/guidance](https://github.com/guidance-ai/guidance) | CFG 제약 생성과 LLM 제어 언어, llguidance 포함 | MIT | [S-43] |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_key_content_04.webp" alt="The official TypeScript/JavaScript library for the TypeSafe API - typesafe-ai/typesafe-sdk-js" />
<figcaption><em>The official TypeScript/JavaScript library for the TypeSafe API - typesafe-ai/typesafe-sdk-js, 출처: https://github.com/typesafe-ai/typesafe-sdk-js</em></figcaption>
</figure>


TypeSafe 저장소 세 곳은 SDK와 비교 도구다. 193.6배·444.6배를 다시 계산하는 평가 스크립트나 데이터는 없다. adapter의 이슈 트래커는 비어 있고 이슈 작성이 제한돼 있어, 커뮤니티 재현 결과를 확인할 수 없다 [S-40]. 가중치 미공개로 자체 호스팅 재현도 불가하다 [S-48].

대안 진영 세 저장소에서도 수집 시점에 평가 스크립트는 확인하지 못했다. 같은 조건의 벤치마크가 필요하면 코드·데이터가 공개된 JSONSchemaBench가 출발점이다 [S-15]. Jev는 이 벤치마크의 평가 대상에 없다.

### 자체 파일럿 절차 (문서 기반 제안, 미실행)

1. 선택지가 고정된 실제 결정 작업 하나를 고르고, 정답 라벨이 있는 샘플을 수백 건 준비한다.
2. 공식 SDK의 `system_one` 경로로 Jev를 호출한다. 인자와 응답 형식은 README를 기준으로 삼는다 [S-38].
3. 같은 입력을 adapter로 OpenAI·Anthropic 모델에 보낸다 [S-40]. 자체 호스팅 모델이 있으면 XGrammar나 Outlines 기반 GCD 스택도 돌린다.
4. baseline에 prefill이나 짧은 출력 스키마를 줘서 답만 생성하는 설정을 반드시 포함한다. 이 설정이 빠지면 격차가 부풀 수 있다 [S-33].
5. 같은 샘플에서 아래 항목을 기록한다.

| 측정 항목 | 방법 | 대조할 주장 |
|---|---|---|
| 지연 p50·p95 | 같은 리전·동시성에서 호출별 벽시계 시간 | 70~500ms [S-32], 5~18배 [S-46] |
| 결정당 비용 | 입출력 토큰 수와 공개 단가 | 444.6배 [S-48] |
| 정확도 | 라벨 일치율과 오답 유형 | Gemini 정확도 우위 발언 [S-46] |
| 보정 | 확률 구간별 실제 정답률(확률이 반환될 때만) | RLCD의 명칭상 목표 [S-48] |
| 타입 밖 입력 | 정답이 선택지에 없는 샘플 투입 | 선택 오류 비판 [S-33] |

---

## 7. 한계와 도입 전 확인사항

### 출처가 밝힌 한계

| 실패 조건 | 원인 | 영향 | 확인·완화 |
|---|---|---|---|
| 발표 수치가 실제 워크로드에서 나오지 않음 | 회사가 상한선으로 명시, 방법론 미공개 [S-48] | 비용·용량 계획 오류 | 6장 파일럿으로 자기 트래픽 측정 |
| 데모 결과의 일반화 실패 | Doom 데모는 자체 데모이며 독립 검증 없음 [S-34] | 다른 도메인 성능 미지수 | 도메인별 라벨 샘플로 확인 |
| 결정 근거를 설명할 수 없음 | 상세한 언어적 설명을 내지 않음 [S-32] | 감사 대응과 디버깅이 어려움 | 설명이 필요한 경로는 LLM 병행 |
| 정확도 열세 | Gemini의 정확도 우위 발언 [S-46] | 비용 절감이 오답 비용에 상쇄 | 오답 1건의 업무 비용을 먼저 산정 |
| 대안 GCD의 품질·보안 문제 | 분포 왜곡 [S-08], 공격 표면 [S-29] | 대안을 써도 위험 존재 | ASAp류 보정과 CodeShield류 방어 검토 [S-08][S-29] |

GCD 쪽 가속 수치에도 같은 주의가 필요하다. Coalescence의 5배 가속은 9토큰 중 7개 상태가 단일 전이인 toy 예제에서만 확인됐다고 저자가 밝혔다 [S-44].

### 작성자가 추론한 한계

- **타입 밖 입력**: 답이 선택지에 없으면 가장 가까운 값을 확신 있게 고를 수 있다. 타입에 "기타"나 보류 값을 넣고, 확률이 오면 임계값 아래는 사람에게 넘긴다.
- **보정 미검증**: 확률 보정은 이름에 담긴 목표일 뿐 공개 측정이 없다. 확률을 자동 승인 기준으로 쓰기 전에 자체 데이터로 확인한다.
- **공급자 종속**: 가중치 공개 언급이 없어 API 의존이 불가피하다 [S-48]. 데이터 반출이 제한된 환경에서는 도입이 막힐 수 있다.

### 시장 배경은 기술 근거가 아니다

TypeSafe는 4천만 달러 시드 투자를 받았고 [S-34], 창업자 Diogo Almeida는 전 OpenAI 연구자로 RLHF 공동 발명자다 [S-34]. Vercel에서는 출시 24시간 만에 유료 팀 약 13%가 채택했다 [S-35]. 이 사실은 AI Gateway로 쉽게 써 볼 수 있다는 도입 경로 정보다 [S-47]. 정확도나 속도의 근거는 아니다.

---

## 8. 출처와 조사 범위

- **기준일**: 2026-09-19. 수집 연도 2024~2026, 계보 확인용 이전 논문(2019·2022·2023) 포함.
- **검색 범위**: arXiv 논문, 기업 기술 블로그, 기술 매체, 공식 GitHub 저장소.
- **제외 조건**: 투자·밸류에이션·인수 기사, Kahneman 이론의 비 AI 맥락 자료.
- **드롭 자료**: OpenAI 공식 문서 3건은 HTTP 403으로 원문을 확인하지 못해 제외했다.
- **재현 여부**: 직접 재현은 수행하지 않았다.
- **개인 블로그·커뮤니티 자료**: S-33·S-37은 해석 보조로만 인용했고 성능 수치나 RLCD 정의의 단독 근거로 쓰지 않았다.

### References

S-01. Automata-based Constraints for Language Model Decoding — Terry Koo, Frederick Liu, Luheng He, COLM 2024 (First Conference on Language Modeling). [원문](https://research.google/pubs/automata-based-constraints-for-language-model-decoding/)
S-02. Mask-Predict: Parallel Decoding of Conditional Masked Language Models — Marjan Ghazvininejad, Omer Levy, Yinhan Liu 외, EMNLP 2019, 2019-11-02. [원문](https://ai.meta.com/research/publications/mask-predict-parallel-decoding-of-conditional-masked-language-models/)
S-03. XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models — Yixin Dong, Charlie F. Ruan, Yaxing Cai 외, MLSys 2025, 2025-05-12. [원문](http://arxiv.org/abs/2411.15100v3)
S-04. Grammar-Constrained Decoding for Structured NLP Tasks without Finetuning — Saibo Geng, Martin Josifoski, Maxime Peyrard 외, EMNLP 2023 (Main Conference). [원문](http://arxiv.org/abs/2305.13971v6)
S-05. XGrammar-2: Dynamic and Efficient Structured Generation Engine for Agentic LLMs — Linzhang Li, Yixin Dong, Guanjie Wang 외, ACM CAIS 2026. [원문](http://arxiv.org/abs/2601.04426v4)
S-06. Control-DAG: Constrained Decoding for Non-Autoregressive Directed Acyclic T5 using Weighted Finite State Automata — Jinghong Chen, Weizhe Lin, Jingbiao Mei 외, NAACL 2024. [원문](http://arxiv.org/abs/2404.06854v1)
S-07. Earley-Driven Dynamic Pruning for Efficient Structured Decoding — Xintong Sun, Chi Wei, Minghao Tian 외, ICML 2025 (poster). [원문](http://arxiv.org/abs/2506.01151v1)
S-08. Grammar-Aligned Decoding — Kanghee Park, Jiayu Wang, Taylor Berg-Kirkpatrick 외, NeurIPS 2024. [원문](http://arxiv.org/abs/2405.21047v4)
S-09. Correctness-Guaranteed Code Generation via Constrained Decoding — Lingxiao Li, Salar Rahili, Yiwei Zhao, COLM 2025, 2025-08-20. [원문](http://arxiv.org/abs/2508.15866v1)
S-10. Stay Within Your Bounds: Distance-Guided Decoding for Guaranteed Context-Free Grammar Compliance — Vincenzo Collura, Karim Tit, Eleonora Giunchiglia 외, EMNLP 2026 Findings. [원문](http://arxiv.org/abs/2608.28229v1)
S-11. RLCD: Reinforcement Learning from Contrastive Distillation for Language Model Alignment — Kevin Yang, Dan Klein, Asli Celikyilmaz 외, ICLR 2024. [원문](http://arxiv.org/abs/2307.12950v3)
S-12. Efficient Grammar-Constrained Decoding via Parser Stack Classification — Yongmin Li, Yihong Dong, Jia Li 외, ISSTA 2026. [원문](http://arxiv.org/abs/2608.03065v1)
S-13. Automata-Based Steering of Large Language Models for Diverse Structured Generation — Xiaokun Luan, Zeming Wei, Yihao Zhang 외, ICFEM 2025 (Best Paper Award). [원문](http://arxiv.org/abs/2511.11018v1)
S-14. Thinking Before Constraining: A Unified Decoding Framework for Large Language Models — Ngoc Trinh Hung Nguyen, Alonso Silva, Laith Zumot 외, EMNLP (v2 학회본). [원문](http://arxiv.org/abs/2601.07525v2)
S-15. JSONSchemaBench: A Rigorous Benchmark of Structured Outputs for Language Models — Saibo Geng, Hudson Cooper, Michał Moskal 외, preprint. [원문](http://arxiv.org/abs/2501.10868v3)
S-16. Illustrating Reinforcement Learning from Human Feedback (RLHF) — Nathan Lambert, Louis Castricato, Leandro von Werra 외 / Hugging Face, 2022-12-09. [원문](https://huggingface.co/blog/rlhf)
S-17. Attention Meets Reachability: Structural Equivalence and Efficiency in Grammar-Constrained LLM Decoding — Faruk Alpay, Bilge Senturk, preprint, 2026-03-04. [원문](http://arxiv.org/abs/2603.05540v1)
S-18. Parser States Already Know: Structure-Conditioned KV Persistence for Structured Generation — Linze Wu, Xinrui Chen, preprint (work in progress). [원문](http://arxiv.org/abs/2608.28276v1)
S-19. Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models — Zhi Rui Tam, Cheng-Kuang Wu, Yi-Lin Tsai 외, preprint, 2024-10-14. [원문](http://arxiv.org/abs/2408.02442v3)
S-20. Token-Oriented Object Notation vs JSON: A Benchmark of Plain and Constrained Decoding Generation — Ivan Matveev, preprint. [원문](http://arxiv.org/abs/2603.03306v1)
S-21. Learning Context-Free Grammars for Grammar-Constrained Decoding via Declarative Agentic Programming with Guarantees — Kevin Cheang, Geoff Hulette, Rahul Kumar 외, preprint. [원문](http://arxiv.org/abs/2608.05493v1)
S-22. Don't Fine-Tune, Decode: Syntax Error-Free Tool Use via Constrained Decoding — Kexun Zhang, Hongqiao Chen, Lei Li 외, preprint. [원문](http://arxiv.org/abs/2310.07075v3)
S-23. Future Validity is the Missing Statistic: From Impossibility to Φ-Estimation for Grammar-Faithful Speculative Decoding — Wenhua Nie, Zijie Meng, Kun Zou 외, preprint, 2026-05-08. [원문](http://arxiv.org/abs/2605.07698v1)
S-24. Flexible and Efficient Grammar-Constrained Decoding — Kanghee Park, Timothy Zhou, Loris D'Antoni, preprint. [원문](http://arxiv.org/abs/2502.05111v2)
S-25. XML Prompting as Grammar-Constrained Interaction: Fixed-Point Semantics, Convergence Guarantees, and Human-AI Protocols — Faruk Alpay, Taylan Alpay, preprint, 2025-09-09. [원문](http://arxiv.org/abs/2509.08182v1)
S-26. Efficient Guided Generation for Large Language Models — Brandon T. Willard, Rémi Louf, preprint, 2023-08-19. [원문](http://arxiv.org/abs/2307.09702v4)
S-27. Empirical Study for Structured Output Control in LLMs for Software Engineering — Yewei Song, Prateek Rajput, Tiezhu Sun 외, preprint. [원문](http://arxiv.org/abs/2606.09395v1)
S-28. Constrained Decoding of Diffusion LLMs with Context-Free Grammars — Niels Mündler, Jasper Dekoninck, Martin Vechev, preprint, 2025-08-13. [원문](http://arxiv.org/abs/2508.10111v1)
S-29. Grammar-Constrained Decoding Can Jailbreak LLMs into Generating Malicious Code — Yitong Zhang, Shiteng Lu, Jia Li, preprint. [원문](http://arxiv.org/abs/2606.11817v1)
S-30. Accelerating Constrained Decoding with Token Space Compression — Michael Sullivan, Alexander Koller, preprint (EMNLP 2026 심사 중). [원문](http://arxiv.org/abs/2605.29986v1)
S-31. Lookahead-then-Verify: Reliable Constrained Decoding for Diffusion LLMs under Context-Free Grammars — Yitong Zhang, Yongmin Li, Yuetong Liu 외, preprint. [원문](http://arxiv.org/abs/2602.00612v3)
S-32. AI model Jev to make machines decide faster — heise.de 편집부 / Heise Online, 2026-09-16. [원문](https://www.heise.de/en/news/AI-model-Jev-to-make-machines-decide-faster-11457071.html)
S-33. Jev means structured output is interesting again — Sean Goedecke / 개인 블로그 (seangoedecke.com), 2026-09-16. [원문](https://www.seangoedecke.com/jev-means-structured-output-is-interesting-again/)
S-34. TypeSafe AI debuts model for machines that plays Doom — Thomas Claburn / The Register, 2026-09-16. [원문](https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711)
S-35. Jev is the fastest-adopted model in AI Gateway history — Amelia Charles, Harpreet Arora, Eric Dodds / Vercel, 2026-09-18. [원문](https://vercel.com/blog/ai-gateway-jev-model-launch)
S-36. Achieving Efficient, Flexible, and Portable Structured Generation with XGrammar — MLC Community (mlc-ai), 2024-11-22. [원문](https://blog.mlc.ai/2024/11/22/achieving-efficient-flexible-portable-structured-generation-with-xgrammar)
S-37. Introducing System One Models and Jev (Hacker News 토론) — Hacker News 커뮤니티, 날짜 미기재. [원문](https://news.ycombinator.com/item?id=49717558)
S-38. typesafe-ai/typesafe-sdk-python — github.com, 날짜 미기재. [원문](https://github.com/typesafe-ai/typesafe-sdk-python)
S-39. typesafe-ai/typesafe-sdk-js — github.com, 날짜 미기재. [원문](https://github.com/typesafe-ai/typesafe-sdk-js)
S-40. typesafe-ai/system-one-adapter-python — github.com, 날짜 미기재. [원문](https://github.com/typesafe-ai/system-one-adapter-python)
S-41. dottxt-ai/outlines — github.com, 날짜 미기재. [원문](https://github.com/dottxt-ai/outlines)
S-42. mlc-ai/xgrammar — github.com, 날짜 미기재. [원문](https://github.com/mlc-ai/xgrammar)
S-43. guidance-ai/guidance — github.com, 날짜 미기재. [원문](https://github.com/guidance-ai/guidance)
S-44. Coalescence: making LLM inference 5x faster — Will Kurt / .txt (dottxt-ai), 날짜 미기재. [원문](https://blog.dottxt.ai/coalescence.html)
S-45. Small Language Models for Agentic Systems: A Survey of Architectures, Capabilities, and Deployment Trade offs — Raghav Sharma, Manan Mehta, preprint, 2025-10-04. [원문](http://arxiv.org/abs/2510.03847v1)
S-46. A new kind of AI model from a ChatGPT inventor is thrilling developers — Tim Fernholz / TechCrunch, 2026-09-18. [원문](https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/)
S-47. TypeSafe AI's Jev now available on AI Gateway — Rohan Taneja, Zachary Chen, Jerilyn Zheng / Vercel (Changelog), 2026-09-16. [원문](https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway)
S-48. Introducing System One Models & Jev — Diogo Almeida / TypeSafe AI, TypeSafe AI Blog (1차 출처), 2026-09-18. [원문](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

---

## 부록 A. 관련 기술의 시간선

| 시점 | 사건 | 출처 |
|---|---|---|
| 2019-11 | Mask-Predict, 비자기회귀 병렬 디코딩 제안 | [S-02] |
| 2022-12 | Hugging Face, 표준 RLHF 3단계 정리 | [S-16] |
| 2023 | Yang et al., 학계 RLCD(Contrastive Distillation) 제안 | [S-11] |
| 2023-08 | Outlines 논문, FSM 기반 유도 생성 | [S-26] |
| 2024-11 | XGrammar 공개와 저자 그룹 벤치마크 | [S-03][S-36] |
| 2026-09-16 | Jev 공개 보도, Vercel AI Gateway 통합 | [S-32][S-34][S-47] |
| 2026-09-18 | Vercel 채택률 발표, 5~18배 보고 기사, TypeSafe 공식 블로그 게시 | [S-35][S-46][S-48] |

## 부록 B. 용어

| 용어 | 설명 |
|---|---|
| 자기회귀 생성 | 앞 토큰을 조건으로 다음 토큰을 하나씩 생성하는 방식 |
| 문법 제약 디코딩(GCD) | 매 생성 스텝에서 문법에 어긋나는 토큰을 가리는 디코딩 |
| FSM·CFG | 유한 상태 기계·문맥자유문법. 허용 출력 규칙을 표현하는 형식 |
| forward pass | 입력을 모델에 한 번 통과시켜 출력 점수를 얻는 계산 |
| 로짓 | 토큰 후보별 정규화 전 점수 |
| prefill | 출력 앞부분을 미리 채워 나머지만 생성하게 하는 기법 |
| 보정(calibration) | 모델이 말한 확률과 실제 정답률이 일치하는 정도 |
| RLHF | 사람 선호로 보상모델을 학습하고 강화학습으로 미세조정하는 방법 |
| p95 | 측정값의 95%가 그 아래에 있는 값 |
