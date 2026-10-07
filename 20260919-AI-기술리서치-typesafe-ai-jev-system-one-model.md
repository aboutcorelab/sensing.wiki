# Jev는 AI에게 서술형 답안 대신 객관식 답만 받는다: 개념 해설과 기술 심층 분석

*📅 2026-09-19*

---

> 작성일: 2026-09-19 | 작성: AI 기술 리서치팀 | v3: 2계층 구성

**이 리포트를 읽는 법.** 이 리포트는 두 부분으로 나뉜다. **Part 1(1~5장)**은 기술 배경이 없어도 읽을 수 있는 해설이다. Jev가 무엇이고, 왜 필요하며, 무엇이 다르고, 도입할 때 무엇을 봐야 하는지 설명한다. **Part 2(6~11장)**는 엔지니어와 기술 의사결정자를 위한 심층 분석이다. 동작 원리, 학습 방법, 성능 주장의 근거, 재현 방법, 기술적 한계를 출처와 함께 따진다. Part 1만 읽어도 판단에 필요한 결론은 얻을 수 있다.

---

# Part 1. 쉽게 이해하기

## 1. 30초 요약

**Jev는 글을 쓰지 않고 객관식 답 하나만 고르는 AI 모델이다. 대신 그 답을 얼마나 확신하는지 확률로 함께 알려 준다.**

ChatGPT 같은 LLM은 서술형 시험을 보는 학생과 같다. 답이 "교환"이라는 한 단어여도 글자를 하나씩 써 내려가야 한다. Jev는 OMR 카드에 칸 하나를 칠하는 학생이다. 보기는 개발자가 미리 정해 주고, Jev는 그중 하나를 고른 뒤 "이 답이 맞을 확률 87%"처럼 확신도를 붙인다 [S-46][S-48].

**핵심 발견 세 가지**

1. **무엇이 새로운가**: 글 생성을 포기하고 "정해진 보기 중 고르기"에만 특화했다. 형식 오류가 설계상 생기지 않고, 답마다 확률이 붙는다 [S-48].
2. **얼마나 빠른가**: 회사는 최상위 LLM보다 193.6배 빠르고 444.6배 싸다고 발표했다 [S-48]. 외부 개발자는 5~18배 빨라졌다고 보고했다 [S-46]. 독립 재현은 아직 없다.
3. **무엇을 모르는가**: 모델 구조, 크기, 학습 데이터, 학습 방법 RLCD의 세부가 모두 비공개다 [S-48]. 확률이 실제로 믿을 만한지도 공개 측정이 없다.

---

## 2. Jev는 무엇인가: 서술형 답안과 OMR 카드

### 만든 곳과 공개 시점

Jev는 TypeSafe AI가 2026년 9월 15일에 공개한 첫 모델이다 [S-32][S-48]. CEO Diogo Almeida는 전 OpenAI 연구원이다. ChatGPT의 학습 방법인 RLHF(사람의 선호로 모델을 다듬는 강화학습)를 함께 만든 사람으로 알려져 있다 [S-34][S-46]. 회사는 4천만 달러 시드 투자를 받았다 [S-34].

회사는 Jev를 "System One Model"이라는 새 분류로 소개했다 [S-48]. 심리학자 대니얼 카너먼이 말한 두 가지 생각 방식에서 따온 이름이다. 시스템 1은 빠르고 직관적인 판단이고, 시스템 2는 느리고 따져 보는 사고다. 긴 추론을 하는 LLM이 시스템 2라면, Jev는 즉각적인 판단을 맡는 시스템 1을 자처한다. 다만 이번 조사에서 이 명칭과 카너먼 이론을 기술적으로 연결한 자료는 찾지 못했다. 마케팅 용어로 보는 편이 정확하다.

### 비유로 이해하기

이 리포트는 끝까지 한 가지 비유를 쓴다. **서술형 답안지와 OMR 카드**다.

지금의 LLM은 서술형 답안지를 받는다. 질문이 "이 고객 문의는 환불, 교환, 배송문의, 상담원연결 중 무엇인가?"여도 LLM은 답을 글로 쓴다. 개발자가 프로그램에서 쓰려고 `{"intent": "교환"}` 같은 JSON 형식을 요구하면, LLM은 중괄호, 따옴표, 단어를 한 조각(토큰)씩 차례로 적는다. 조각 하나를 적을 때마다 모델 전체를 한 번씩 돌린다. 간혹 형식을 틀리기도 한다.

Jev는 OMR 카드를 받는다. 개발자가 "보기는 네 개다"라고 카드를 미리 인쇄해 주면, Jev는 칸 하나를 칠하고 끝난다. 글을 쓰지 않으니 빠르다. 보기 밖의 답을 적을 수 없으니 형식이 틀릴 일도 없다. 여기에 "이 칸이 맞을 확률"을 숫자로 함께 적어 낸다 [S-46][S-48].

### 입력과 출력

회사 발표 기준으로 입력은 두 가지다. 판단할 상황(앱의 현재 상태나 텍스트)과 미리 정한 질문·보기다. 출력은 정해진 타입의 값 하나다. 보기 중 하나, 점수, 예/아니요가 여기에 해당하고, 각각에 확률이 붙는다 [S-46][S-48]. 자유로운 문장은 만들지 않고, 이미지는 아직 받지 않으며, 보기는 최대 255개까지다 [S-48].

---

## 3. 왜 필요하고 어디에 쓰는가

### AI 호출의 상당수는 사실 객관식이다

LLM을 쓰는 서비스를 들여다보면 긴 글을 쓰게 하는 호출보다 짧은 판단을 시키는 호출이 많다. 문의를 분류하고, 요청을 어느 담당 모듈로 보낼지 정하고, 게시물이 규정을 어기는지 판정한다. 에이전트가 다음에 어떤 도구를 쓸지 고르는 것도 결국 보기 중 하나를 고르는 일이다. 스키마에 맞는 출력이 목표인 에이전트 작업에는 1~12B 규모의 작은 모델로 충분하다는 서베이도 있다 [S-45].

이런 판단에 서술형 LLM을 쓰면 세 가지 문제가 생긴다. 답 하나에 몇 초씩 걸려 느리다. 하루 수백만 건이면 비용이 쌓인다. JSON 괄호 하나만 빠져도 프로그램이 멈춘다. 형식만 맞춰도 정확도가 크게 오른다는 연구가 있을 만큼 형식 오류는 실제 문제다 [S-22].

### 잘 맞는 일

- **대량 분류**: 고객 문의 분류, 스팸·유해 게시물 판정, 리뷰 감정 분석
- **라우팅**: 요청을 어느 모델·부서·도구로 보낼지 정하기
- **자동화의 관문**: 확신도가 높으면 자동 처리하고 낮으면 사람에게 넘기기
- **실시간 판단**: 게임 캐릭터 조작처럼 몇 초를 기다릴 수 없는 곳
- **LLM 앞단 필터**: 비싼 LLM을 부르기 전에 "이 요청은 LLM이 필요한가"를 먼저 가르기

### 안 맞는 일

글쓰기와 설명, 단계적 추론이 필요한 문제, 판단 근거를 말해야 하는 규제 업무, 이미지 판단이다 [S-32][S-33][S-48].

---

## 4. 기존 방식과 무엇이 다른가: 세 가지 차별점

### 차별점 1. 한 글자씩 쓰지 않고 한 번에 고른다

기존 LLM은 앞 조각을 보고 다음 조각을 쓰는 과정을 반복한다. Jev는 이 반복을 건너뛰고 모델을 한 번만 돌려 답을 고르는 것으로 보인다 [S-33]. 회사가 확인한 구조는 아니고 외부 개발자의 해석이다. 이 해석이 맞다면 응답이 70~500ms로 짧은 이유가 설명된다 [S-32]. 서술형 LLM은 보통 몇 초가 걸린다.

### 차별점 2. 답의 모양을 개발자가 먼저 정한다

OMR 카드는 개발자가 인쇄한다. 보기가 네 개라면 Jev는 이 넷 밖의 답을 낼 수 없다. 그래서 형식 오류는 설계상 0이다 [S-48]. 다만 회사의 "환각 없음" 주장은 조심해서 읽어야 한다. Jev도 틀린 칸을 칠할 수 있다. 외부 필자는 틀린 선택을 환각이라고 부르지 않았을 뿐이라고 지적했다 [S-33].

### 차별점 3. 확신도를 숫자로 함께 준다

서술형 LLM도 "아마 교환일 것 같습니다"라고 말할 수는 있다. 하지만 그 "아마"가 몇 퍼센트인지는 알 수 없다. Jev는 확률을 숫자로 주고, 회사는 이 숫자가 실제 정답률과 맞도록 학습했다고 밝혔다 [S-48]. 그러면 "확률 95% 이상이면 자동 처리, 그 아래면 사람에게"라는 규칙을 짤 수 있다. 한 스타트업 CTO는 이 "진짜 확률"이 자동화에 딱 맞다고 평가했다 [S-46].

### 한눈에 보는 차이

| 구분 | 서술형 LLM | LLM + 문법 제약 디코딩 | Jev |
|---|---|---|---|
| 비유 | 서술형 답안지 | 칸이 그어진 서술형 답안지 | OMR 카드 |
| 답을 만드는 방식 | 한 조각씩 쓴다 | 한 조각씩 쓰되 매번 검사 | 한 번에 고른다(외부 해석) [S-33] |
| 형식 오류 | 생길 수 있다 | 거의 없다 [S-03] | 설계상 없다 [S-48] |
| 확신도 | 알 수 없다 | 알 수 없다 | 확률로 준다 [S-46] |
| 긴 설명 | 가능 | 가능 | 불가 [S-48] |
| 잘 맞는 일 | 글쓰기·추론 | 긴 JSON·복잡한 스키마 | 짧은 보기 중 고르기 |

문법 제약 디코딩은 지금 업계의 표준 해법이다. 서술형 답안지에 칸을 그어 두고 한 글자 쓸 때마다 검사하는 방식이다. 자세한 원리는 6장에서 다룬다.

---

## 5. 도입 현황, 리스크, 권고

### 도입 현황

Jev는 얼리 액세스 단계이며 공식 Python·TypeScript SDK와 Vercel AI Gateway로 쓸 수 있다 [S-38][S-39][S-47]. Vercel에서는 출시 24시간 만에 유료 팀 약 13%가 써 봤다 [S-35]. 수요가 몰려 API가 한때 버벅였다 [S-46]. 이 수치들은 관심도를 보여 줄 뿐 성능 근거는 아니다.

### 주요 리스크

| 리스크 | 수준 | 내용 |
|---|---|---|
| 성능 과대평가 | 높음 | 회사 수치는 자체 평가다. 외부 보고와 열 배 넘게 차이 난다 [S-46][S-48] |
| 정확도 열세 | 중간 | 외부 개발자는 Gemini가 조금 더 정확했다고 말했다 [S-46] |
| 확률 신뢰성 미검증 | 중간 | 보정 품질을 잰 공개 자료가 없다 [S-48] |
| 공급자 종속 | 중간 | 가중치가 비공개라 API로만 쓸 수 있다 [S-48] |
| 설명 불가 | 낮음~중간 | 답의 근거를 말하지 않아 감사 대응이 어렵다 [S-32] |

### 권고

| 시점 | 행동 |
|---|---|
| 즉시 | 사내 AI 호출 중 "보기 중 고르기" 유형이 얼마나 되는지 목록을 만든다 |
| 1개월 | 그중 하나를 골라 라벨 있는 데이터 수백 건으로 Jev와 기존 LLM을 비교한다(10장 절차) |
| 3개월 | 확률 보정이 확인되면 "고확신 자동 처리 + 저확신 사람 검토" 구조를 시범 운영한다 |
| 보류 조건 | 데이터 외부 반출이 막혀 있거나, 판단 근거 설명이 규제상 필수면 도입을 미룬다 |

---

# Part 2. 기술 심층 분석

Part 2는 모든 주장에 출처 등급을 붙인다. **회사 발표**는 TypeSafe가 직접 밝힌 사실이다. **제3자 보고**는 외부가 관측하거나 보도한 사실이다. **외부 해석**은 개인 필자나 커뮤니티의 분석이다. **작성팀 추론**은 이 리포트가 근거를 조합해 내린 판단이다.

## 6. 배경 기술: 구조화 출력은 어떻게 발전해 왔나

### 문법 제약 디코딩(GCD)의 원리

LLM 출력을 정해진 형식에 맞추는 표준 기법은 문법 제약 디코딩(grammar-constrained decoding, GCD)이다. LLM은 매 스텝마다 어휘 전체에 대한 점수(로짓)를 계산한다. GCD는 그중 현재 문법 상태에서 허용되지 않는 토큰의 점수를 지워 버린다(마스킹). 그러면 모델은 문법에 맞는 토큰만 고를 수 있다.

Outlines 논문은 이 과정을 유한 상태 기계(FSM)의 상태 전이로 재정식화했다 [S-26]. 정규식이나 JSON 스키마를 FSM으로 컴파일해 두고, 상태마다 허용 토큰 집합을 미리 계산한다. XGrammar는 표현력이 더 큰 문맥자유문법(CFG)을 다룬다. 문맥과 무관하게 판정되는 토큰은 미리 컴파일하고, 나머지만 런타임에 검사해 속도를 얻는다 [S-03]. XGrammar는 vLLM·SGLang·TensorRT-LLM·MLC-LLM의 기본 구조화 생성 백엔드다 [S-42]. 저자 그룹은 Llama-3-8B 엔드투엔드 기준 JSON 14배, CFG 80배 가속을 보고했다 [S-36].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_05.webp" alt="MLC | Achieving Efficient, Flexible, and Portable Structured Generation with XGrammar" />
<figcaption><em>XGrammar의 구조화 생성 방식, 출처: https://blog.mlc.ai/2024/11/22/achieving-efficient-flexible-portable-structured-generation-with-xgrammar</em></figcaption>
</figure>

### GCD의 세 가지 병목

**계산 비용.** 출력 토큰마다 forward pass 한 번과 마스크 계산이 붙는다. 마스크 비용을 줄이는 연구가 이어진다. 파서 스택 분류기는 마스크 계산을 최대 700배 줄였고 [S-12], CFGzip은 전체 제약 생성 시간을 최대 7.5배 줄였다 [S-30]. .txt의 Coalescence는 선택지가 하나뿐인 구간에서 모델 호출을 건너뛴다 [S-44]. 저자는 이 5배 가속이 toy 예제에서 확인된 값이라고 밝혔다 [S-44].

**품질 저하.** 토큰 단위 마스킹은 모델의 원래 확률 분포를 왜곡한다. 문법에는 맞지만 품질이 낮은 출력이 나올 수 있다 [S-08]. 형식 제약이 엄격할수록 추론 태스크 성능이 떨어진다는 실험도 있다 [S-19].

**보안.** GCD를 악용하면 안전 장치를 우회할 수 있다. 10개 LLM·4개 벤치마크에서 악성 코드 생성 성공률이 30%p 이상 올랐다는 보고가 있다 [S-29].

### Jev가 겨냥한 틈

세 병목은 모두 "한 토큰씩 생성한다"는 전제에서 나온다. 출력이 짧은 결정 하나라면 이 전제 자체를 버릴 수 있다. 공개 토론은 Jev를 범용 생성을 포기하고 빠른 타입 추론을 얻은 설계로 요약했다 [S-37](외부 해석).

---

## 7. Jev의 동작 분석: 공개된 것, 비공개, 가능한 구현

### 공개된 사실 (회사 발표)

- 입력은 앱 상태·텍스트와 질문·타입 정의, 출력은 타입 값과 확률이다 [S-46][S-48]
- 응답 시간 70~500ms, 입력 100만 토큰당 0.042달러, 출력 토큰 무과금 [S-32][S-48]
- 선택지 최대 255개, 이미지 입력 미지원 [S-48]
- 공식 Python SDK README에 `system_one` 메서드 예시가 있다 [S-38]

### 비공개 사항

공식 발표문은 아키텍처, 파라미터 규모, 학습 데이터, 학습 레시피, 가중치를 공개하지 않았다 [S-48]. TechCrunch는 Jev가 트랜스포머 기반이며, 기존 오픈 웨이트 모델 위에 만들었다는 추측이 있다고 전했다 [S-46](제3자 보고).

### 외부 해석: 단일 forward pass

Sean Goedecke는 Jev가 자기회귀 생성을 포기하고 단일 forward pass로 구조화 출력을 낸다고 분석했다 [S-33](외부 해석). 그는 두 가지 이점을 짚었다. 지연 시간의 편차가 작고, 여러 질의를 한 번에 병렬 처리할 수 있다 [S-33].

### 가능한 구현 가설 세 가지 (작성팀 추론)

공개 자료만으로는 구조를 특정할 수 없다. 대신 같은 입출력을 만족하는 알려진 설계 세 가지를 비교해 둔다. 어느 것도 Jev의 실제 구조라는 근거는 없다.

| 가설 | 방식 | 이 가설이 맞다면 나타날 특징 | 관련 근거 |
|---|---|---|---|
| A. 선택지 점수화 | 입력 뒤에 각 선택지를 붙여 우도를 계산하고 정규화 | 선택지 수에 따라 비용이 늘지만 병렬화로 상쇄 가능 | prefill 후 제약 토큰 1개로 흉내 가능하다는 지적 [S-33] |
| B. 분류 헤드 | 입력 표현 하나를 뽑아 선택지 표현과 비교해 점수 산출 | 선택지 수와 무관하게 빠름. 선택지 상한(255)과 잘 맞음 | 판별형 분류기 계열(배경) |
| C. 비자기회귀 생성 | 출력 전체를 동시에 예측하고 확신 낮은 부분만 수정 | 점수·중첩 타입도 한 번에 처리 | Mask-Predict [S-02], Control-DAG [S-06] |

선택지 상한 255는 1바이트로 표현되는 값의 개수(256)와 가깝다. 출력을 고정 크기 분류로 다룬다는 신호일 수 있다. 이 역시 작성팀 추론이다.

### 예시로 따라가기

고객 문의 "지난주 주문한 신발 사이즈가 안 맞아서 바꾸고 싶어요"를 `환불`·`교환`·`배송문의`·`상담원연결` 중 하나로 분류한다(작성팀 구성 예시).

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

[B] 결정 전용 출력   (외부 해석: S-33, 실제 구조는 비공개)

 문의 + 타입 정의 ──> forward pass 1회 ──> "교환" + 확률
```

[A]에서 모델은 `{`, `"intent"`, `:`, 값, `}`를 차례로 만든다. 스텝마다 forward pass와 마스크 계산이 든다 [S-26]. `{"intent": "`처럼 선택지가 하나뿐인 구간은 Coalescence로 건너뛸 수 있다 [S-44]. 그러면 실제 판단은 네 값 중 하나를 고르는 한 지점에 남는다. [B]는 그 한 지점만 계산하는 구조로 해석된다 [S-33].

이 비교에서 중요한 결론이 나온다. baseline LLM이 답 앞에 긴 텍스트나 추론을 생성하면 속도 격차가 커진다. prefill로 답 위치만 읽게 하면 격차가 작아진다(작성팀 추론). 9장의 수치 차이를 읽을 때 이 점이 핵심이다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_06.webp" alt="A dark software dashboard shows a Doom game window, code panels, and connected flowchart diagrams." />
<figcaption><em>TypeSafe의 Doom 데모: Jev가 매 순간 다음 행동을 고른다, 출처: https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711</em></figcaption>
</figure>

---

## 8. RLCD와 확률 보정

### TypeSafe가 밝힌 것

TypeSafe는 Jev의 학습 방식을 "Reinforcement Learning for Calibrated Decisions", 즉 RLCD로 정의한다 [S-48][S-32]. 회사 설명에 따르면 목표는 결정론적 작업에서 확률 추정이 실제 적중률과 맞도록 하는 것이다 [S-48]. 사람 선호(RLHF)나 검증 가능한 정답 보상과는 다른 목표를 최적화한다는 뜻이다. 보상 설계, 데이터, 학습 절차는 공개되지 않았다 [S-48].

### 보정이란 무엇이고 어떻게 재는가

보정(calibration)은 모델이 말한 확률과 실제 정답률이 맞아떨어지는 정도다. 확률 0.8이라고 답한 사례 100개 중 실제로 80개가 맞으면 잘 보정된 것이다. 정확도와는 다른 성질이다. 정확도가 높아도 확률이 늘 0.99로 과신하면 보정은 나쁘다.

보정은 보통 세 가지로 잰다. 확률 구간별 실제 정답률을 그린 신뢰도 도표(reliability diagram), 구간별 차이를 평균한 ECE(expected calibration error), 확률과 정답 사이의 제곱 오차인 Brier 점수다. Jev의 공개 자료에는 이 중 어느 값도 없다 [S-48]. 10장의 파일럿에서 반드시 재야 할 항목이다.

### 같은 약어, 다른 개념

학계에는 같은 약어의 선행 연구가 있다. Yang 등의 ICLR 2024 논문 "Reinforcement Learning from Contrastive Distillation"이다 [S-11].

| 항목 | TypeSafe RLCD | 학계 RLCD (Yang et al.) |
|---|---|---|
| 전체 명칭 | Reinforcement Learning for Calibrated Decisions [S-48] | Reinforcement Learning from Contrastive Distillation [S-11] |
| 다루는 문제 | 결정 확률의 보정 [S-48] | 언어모델 정렬용 선호 데이터 생성 [S-11] |
| 방법 | 공개 자료 없음 [S-48] | 대조 프롬프트로 선호 쌍 생성, 사람 라벨 불필요 [S-11] |
| 관계 | 발표문이 학계 RLCD를 언급하지 않음 [S-48] | 2023년 공개로 Jev보다 앞섬 [S-11] |

표준 RLHF와도 구조가 다르다. RLHF는 선호 데이터로 보상모델을 학습한 뒤 PPO와 KL 페널티로 미세조정하는 3단계다 [S-16]. 학계 RLCD의 실험 결과를 Jev의 근거로 옮기면 안 된다. 같은 약어를 우연히 쓴 것인지도 현재 자료로는 판단할 수 없다.

---

## 9. 성능 주장 검증: 193.6배와 5~18배

### 평가 자료의 구성

검증 출처 48건 중 34건은 개발 주체가 자기 방법을 스스로 평가한 자료다. Outlines·XGrammar 같은 학술 논문도 여기에 들어간다. 12건은 제3자가 측정하거나 보도한 자료, 2건은 커뮤니티 의견이다. 독립 재현은 0건이다. Jev를 직접 다룬 제3자 자료는 5건이고 [S-32][S-34][S-35][S-46][S-47], 그중 TypeSafe 밖에서 나온 성능 관측은 TechCrunch가 전한 코멘트 두 개뿐이다 [S-46].

### 회사 발표 수치

| 수치 | 비교 대상 | 지표 | 조건 | 출처 |
|---|---|---|---|---|
| 속도 193.6배 | GPT-6 Astra·Fable 5.1 평균 | 속도(지연·처리량 구분 미공개) | 자체 workflow evals, 방법론 미공개, 상한선으로 자체 명시 | [S-48] |
| 비용 444.6배 절감 | GPT-6 Astra·Fable 5.1 평균 | 비용 | 위와 같음 | [S-48] |
| 0.114초 대 8.566초 | GPT-5.6 Terra | 응답 시간 | 자체 Doom 데모, 기사 제시 범위 40~200배 | [S-34] |
| 비용 238배 절감 | Fable 5.1 | 비용 | 자체 Doom 데모 | [S-34] |

Vercel 블로그와 체인지로그도 193.6배·444.6배를 인용했지만 "TypeSafe reports"라고 밝힌 재전달이다 [S-35][S-47]. The Register는 Doom 수치가 자체 데모에만 근거하며 독립 검증이 없다고 명시했다 [S-34]. Doom 데모의 두 시간 값으로 계산하면 약 75배다.

### 제3자 보고

| 관측 | 주체 | 비교 대상 | 지표·조건 | 출처 |
|---|---|---|---|---|
| 5~18배 개선 | Vercel의 Pranit Sharma (위험 명령어 분류기) | GPT-5.6 Luna | 속도, 측정 방법 미공개 | [S-46] |
| 정확도는 Gemini 우위, 비용은 Jev가 10~20배 저렴 | Bryo AI CTO | Gemini | 조건 미공개 | [S-46] |
| 출시 24시간 내 유료 팀 약 13% 채택 | Vercel 플랫폼 데이터 | GPT-5.6 대비 2배, Fable 5.1 대비 6배 이상 | 채택률, 성능 지표 아님 | [S-35] |

### 격차의 원인

두 수치는 열 배 넘게 차이 나지만 원인은 확정할 수 없다. 작성팀이 보기에 가장 유력한 설명은 비교 조건이다. 회사 평가의 baseline이 답 앞에 텍스트를 많이 생성했다면 격차는 크게 부푼다(7장). 집계 방식도 불분명하다. 회사는 평균·p95·최대 중 무엇을 썼는지 밝히지 않았다. baseline 모델명마저 자료마다 다르다. 공식 발표는 GPT-6 Astra [S-48], Doom 기사는 GPT-5.6 Terra를 적었다 [S-34].

**말할 수 있는 것**은 회사가 자체 조건에서 두 자릿수 이상의 격차를 주장했고, 외부 개발자 한 명이 5~18배를 보고했다는 것이다. **말할 수 없는 것**은 어느 수치가 일반 워크로드를 대표하는지, 그리고 정확도와 보정이 어떤지다.

---

## 10. 재현과 평가 프로토콜

작성팀은 Jev를 직접 실행하지 않았다. 아래는 공개 문서에 기반한 제안이다.

### 공개 자산

| 저장소 | 내용 | 라이선스 | 출처 |
|---|---|---|---|
| [typesafe-ai/typesafe-sdk-python](https://github.com/typesafe-ai/typesafe-sdk-python) | 공식 Python SDK, `system_one` 예시 | MIT | [S-38] |
| [typesafe-ai/typesafe-sdk-js](https://github.com/typesafe-ai/typesafe-sdk-js) | 공식 TypeScript/JavaScript SDK | MIT | [S-39] |
| [typesafe-ai/system-one-adapter-python](https://github.com/typesafe-ai/system-one-adapter-python) | 같은 API를 OpenAI·Anthropic 백엔드로 돌리는 비교용 adapter | MIT | [S-40] |
| [dottxt-ai/outlines](https://github.com/dottxt-ai/outlines) | FSM 기반 제약 디코딩 | Apache-2.0 | [S-41] |
| [mlc-ai/xgrammar](https://github.com/mlc-ai/xgrammar) | CFG 기반 엔진 | Apache-2.0 | [S-42] |
| [guidance-ai/guidance](https://github.com/guidance-ai/guidance) | CFG 제약 생성, llguidance 포함 | MIT | [S-43] |

TypeSafe 저장소 세 곳에 193.6배·444.6배를 다시 계산할 평가 스크립트나 데이터는 없다. adapter의 이슈 작성이 제한돼 커뮤니티 재현 결과도 확인할 수 없다 [S-40]. 가중치가 없어 자체 호스팅 재현은 불가하다 [S-48]. 같은 조건의 구조화 출력 벤치마크가 필요하면 코드·데이터가 공개된 JSONSchemaBench가 출발점이다 [S-15]. Jev는 이 벤치마크의 평가 대상에 없다.

### 파일럿 절차

1. 선택지가 고정된 실제 결정 작업 하나를 고르고, 정답 라벨이 있는 샘플을 수백 건 준비한다.
2. 공식 SDK의 `system_one` 경로로 Jev를 호출한다 [S-38].
3. 같은 입력을 adapter로 OpenAI·Anthropic 모델에 보낸다 [S-40]. 자체 호스팅 모델이 있으면 XGrammar나 Outlines 기반 GCD 스택도 돌린다.
4. baseline에 prefill이나 짧은 출력 스키마를 줘서 답만 생성하는 설정을 반드시 포함한다. 이 설정이 빠지면 격차가 부풀 수 있다 [S-33].
5. 아래 항목을 같은 샘플에서 기록한다.

| 측정 항목 | 방법 | 대조할 주장 |
|---|---|---|
| 지연 p50·p95 | 같은 리전·동시성에서 호출별 벽시계 시간 | 70~500ms [S-32], 5~18배 [S-46] |
| 결정당 비용 | 입출력 토큰 수와 공개 단가 | 444.6배 [S-48] |
| 정확도 | 라벨 일치율과 오답 유형 | Gemini 정확도 우위 발언 [S-46] |
| 보정 | 신뢰도 도표, ECE, Brier 점수 | RLCD의 목표 [S-48] |
| 타입 밖 입력 | 정답이 선택지에 없는 샘플 투입 | 선택 오류 비판 [S-33] |

---

## 11. 기술적 한계와 미해결 질문

### 출처가 밝힌 한계

| 실패 조건 | 원인 | 영향 | 확인·완화 |
|---|---|---|---|
| 발표 수치가 실제 워크로드에서 안 나옴 | 상한선 명시, 방법론 미공개 [S-48] | 비용·용량 계획 오류 | 10장 파일럿 |
| 데모 결과의 일반화 실패 | Doom은 자체 데모, 독립 검증 없음 [S-34] | 다른 도메인 성능 미지수 | 도메인별 라벨 샘플 |
| 결정 근거 설명 불가 | 언어적 설명을 내지 않음 [S-32] | 감사·디버깅 어려움 | 설명 필요 경로는 LLM 병행 |
| 정확도 열세 | Gemini 우위 발언 [S-46] | 절감액이 오답 비용에 상쇄 | 오답 1건의 업무 비용 산정 |
| 추론 불가 | 생성 전 사고 단계가 없음 [S-33] | 복잡한 판단에서 최상위 LLM에 못 미침 | 난이도별 라우팅 |

### 작성팀이 추론한 한계

- **타입 밖 입력**: 정답이 선택지에 없으면 가장 가까운 값을 확신 있게 고를 수 있다. "기타"나 보류 값을 타입에 넣고, 확률 임계값 아래는 사람에게 넘긴다.
- **기술적 해자**: 기존 LLM에 prefill을 쓰고 제약 토큰 하나만 뽑아도 비슷한 효과를 낼 수 있다는 지적이 있다 [S-33]. 그렇다면 차별점은 구조보다 RLCD 보정 품질과 서빙 최적화에 달려 있다.
- **공급자 종속**: 가중치 공개 언급이 없어 API 의존이 불가피하다 [S-48].

### 미해결 질문

1. Jev는 호출 시점에 처음 보는 타입 정의를 그대로 처리하는가, 아니면 학습된 과제 분포 안에서만 잘 동작하는가?
2. 확률 보정은 도메인이 바뀌어도 유지되는가?
3. 193.6배의 baseline 설정은 무엇이었나? 답만 생성하는 baseline과 비교해도 격차가 남는가?
4. 기반 모델이 있다면 무엇이고, 그 라이선스가 사용 조건에 영향을 주는가?

---

## 12. 출처와 조사 범위

- **기준일**: 2026-09-19. 수집 연도 2024~2026, 계보 확인용 이전 논문(2019·2022·2023) 포함.
- **검색 범위**: arXiv 논문, 기업 기술 블로그, 기술 매체, 공식 GitHub 저장소. 검증 출처 48건.
- **제외 조건**: 투자·밸류에이션·인수 기사, 카너먼 이론의 비 AI 맥락 자료.
- **드롭 자료**: OpenAI 공식 문서 3건은 HTTP 403으로 원문을 확인하지 못해 제외했다.
- **재현 여부**: 직접 재현은 수행하지 않았다.
- **개인 블로그·커뮤니티 자료**: S-33·S-37은 해석 보조로만 인용했고 성능 수치의 단독 근거로 쓰지 않았다.
- **리포트 구성 참고**: Part 1은 Gartner Innovation Insight의 기술 설명·효과와 용도·도입률·리스크·권고 구성을 따랐다. Part 2는 Epoch AI처럼 핵심 발견과 방법·한계를 분리해 명시하는 방식을 따랐다.
- **개정 이력**: v1(수치 검증 중심) → v2(개념 해설 중심) → v3(2계층 통합). 이전 판은 같은 폴더에 보존했다.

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
| 2026-09-15 | TypeSafe AI, Jev 공개 | [S-48] |
| 2026-09-16 | Jev 공개 보도, Vercel AI Gateway 통합 | [S-32][S-34][S-47] |
| 2026-09-18 | Vercel 채택률 발표, 5~18배 보고 기사 | [S-35][S-46] |

## 부록 B. 용어

| 용어 | 설명 |
|---|---|
| LLM | 대규모 언어모델. ChatGPT·Claude·Gemini처럼 글을 생성하는 AI |
| 토큰 | 모델이 글을 쓰는 최소 조각. 단어나 글자 일부 |
| 자기회귀 생성 | 앞 조각을 보고 다음 조각을 하나씩 쓰는 방식 |
| forward pass | 입력을 모델에 한 번 통과시켜 결과를 얻는 계산 |
| 로짓 | 토큰 후보별 정규화 전 점수 |
| 문법 제약 디코딩(GCD) | 모델이 한 조각 쓸 때마다 형식에 어긋나는 조각을 막는 기법 |
| FSM·CFG | 유한 상태 기계·문맥자유문법. 허용 출력 규칙을 표현하는 형식 |
| JSON | 프로그램끼리 데이터를 주고받는 표준 텍스트 형식 |
| prefill | 답의 앞부분을 미리 채워 두고 나머지만 생성하게 하는 기법 |
| 보정(calibration) | 모델이 말한 확률과 실제 정답률이 맞아떨어지는 정도 |
| ECE | 확률 구간별로 예측 확률과 실제 정답률의 차이를 평균한 보정 지표 |
| Brier 점수 | 예측 확률과 실제 결과(0 또는 1)의 제곱 오차 평균. 낮을수록 좋다 |
| RLHF | 사람의 선호로 보상모델을 학습하고 강화학습으로 모델을 다듬는 방법 |
| p95 | 측정값의 95%가 그 아래에 있는 값 |
| 오픈 웨이트 | 학습된 모델 파일(가중치)을 공개해 누구나 내려받아 쓸 수 있는 모델 |

<!-- nav-start -->
---

← [이전 2026-09-19](<20260919-AI-기술리서치-agent-skills-vs-multiagent>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-22](<20260922-AI-기술리서치-meta-muse-agent-architecture>) →
<!-- nav-end -->
