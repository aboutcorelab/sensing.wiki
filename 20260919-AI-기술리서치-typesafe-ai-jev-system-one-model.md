# Jev는 AI에게 서술형 답안 대신 객관식 답만 받는다: 무엇이고 기존 LLM과 무엇이 다른가

*📅 2026-09-19*

---

> 작성일: 2026-09-19 | 작성: AI 기술 리서치팀 | v2: 개념·차별점 중심으로 재구성

---

## 1. 30초 요약

**Jev는 글을 쓰지 않고 객관식 답 하나만 고르는 AI 모델이다. 대신 그 답을 얼마나 확신하는지 확률로 함께 알려 준다.**

ChatGPT 같은 LLM은 서술형 시험을 보는 학생과 같다. 답이 "교환"이라는 한 단어여도 글자를 하나씩 써 내려가야 한다. Jev는 OMR 카드에 칸 하나를 칠하는 학생이다. 보기는 개발자가 미리 정해 주고, Jev는 그중 하나를 고른 뒤 "이 답이 맞을 확률 87%"처럼 확신도를 붙인다 [S-46][S-48].

이 방식이 겨냥하는 곳은 소프트웨어 안에서 매일 수백만 번 일어나는 작은 판단이다. 이 문의가 환불인지 교환인지, 이 명령어가 위험한지 안전한지, 게임 캐릭터가 지금 왼쪽으로 갈지 오른쪽으로 갈지 같은 판단이다. 이런 일에 서술형 LLM을 쓰면 느리고 비싸다.

TypeSafe AI는 Jev가 기존 최상위 LLM보다 193.6배 빠르고 444.6배 싸다고 발표했다 [S-48]. 다만 이 수치는 회사가 직접 잰 값이다. 외부 개발자는 5~18배 빨라졌다고 보고했다 [S-46]. 아직 독립 재현은 없다. 모델 구조와 학습 데이터도 공개되지 않았다 [S-48].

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

회사 발표 기준으로 입력은 두 가지다. 판단할 상황(앱의 현재 상태나 텍스트)과 미리 정한 질문·보기다. 출력은 정해진 타입의 값 하나다. 보기 중 하나, 점수, 예/아니요가 여기에 해당하고, 각각에 확률이 붙는다 [S-46][S-48].

회사가 밝힌 제약도 있다. 자유로운 문장은 만들지 않는다. 이미지는 아직 입력으로 받지 않는다. 보기는 최대 255개까지다 [S-48].

---

## 3. 왜 필요한가: 소프트웨어 안의 작은 판단들

### AI 호출의 상당수는 사실 객관식이다

LLM을 쓰는 서비스를 들여다보면 긴 글을 쓰게 하는 호출보다 짧은 판단을 시키는 호출이 많다. 문의를 분류하고, 요청을 어느 담당 모듈로 보낼지 정하고, 게시물이 규정을 어기는지 판정한다. 에이전트가 다음에 어떤 도구를 쓸지 고르는 것도 결국 보기 중 하나를 고르는 일이다. 스키마에 맞는 정확한 출력이 목표인 에이전트 작업에는 1~12B 규모의 작은 모델로 충분하다는 서베이도 있다 [S-45].

이런 판단에 서술형 LLM을 쓰면 세 가지 문제가 생긴다.

첫째는 속도다. 답 하나를 받는 데 보통 몇 초가 걸린다. 게임 캐릭터 조작처럼 실시간 판단이 필요한 곳에는 너무 느리다.

둘째는 비용이다. 하루 수백만 건의 분류를 최상위 LLM으로 돌리면 비용이 쌓인다.

셋째는 형식 오류다. JSON 괄호 하나만 빠져도 프로그램이 멈춘다. 형식만 맞춰도 정확도가 크게 오른다. 도구 호출 형식을 강제하자 Mistral-Instruct의 도구 사용 정확도가 0%에서 52%로 오른 연구가 있다 [S-22].

### 지금까지의 해법: 서술형 답안지에 칸을 그어 주기

업계는 셋째 문제를 "문법 제약 디코딩"으로 풀어 왔다. 영어로는 grammar-constrained decoding, 줄여서 GCD라고 부른다. 비유로 말하면 서술형 답안지에 칸을 미리 그어 두고, 학생이 한 글자 쓸 때마다 감독관이 "그 글자는 여기 못 들어간다"고 막는 방식이다 [S-26].

Outlines와 XGrammar가 대표 도구다. XGrammar는 vLLM·SGLang 같은 주요 서빙 엔진에 기본으로 들어가 있다 [S-03][S-42]. 이 방식 덕분에 형식 오류는 거의 사라졌다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_key_content_05.webp" alt="Fast, Flexible and Portable Structured Generation. Contribute to mlc-ai/xgrammar development by creating an account on GitHub." />
<figcaption><em>문법 제약 디코딩의 대표 엔진 XGrammar, 출처: https://github.com/mlc-ai/xgrammar</em></figcaption>
</figure>

하지만 이 해법은 여전히 서술형이다. 한 글자씩 쓰는 구조는 그대로라 속도와 비용 문제는 남는다. 감독관이 매 글자를 검사하는 비용까지 더해진다. 이 검사 비용을 줄이려는 연구가 지금도 계속 나온다 [S-12][S-30]. 칸을 억지로 맞추다 보면 답의 질이 떨어진다는 연구도 있다 [S-08][S-19].

Jev는 이 지점을 파고들었다. 서술형 답안지에 칸을 긋는 대신 처음부터 OMR 카드를 쓰자는 것이다.

---

## 4. 기존 LLM과 무엇이 다른가: 세 가지 차별점

### 차별점 1. 한 글자씩 쓰지 않고 한 번에 고른다

가장 큰 차이는 답을 만드는 방식이다. 기존 LLM은 앞 조각을 보고 다음 조각을 쓰는 과정을 반복한다. 이를 자기회귀(autoregressive) 생성이라고 한다. `{"intent": "교환"}`을 받으려면 이 반복을 여러 번 거친다.

Jev는 이 반복을 건너뛰는 것으로 보인다. 개발자 Sean Goedecke는 Jev가 모델을 한 번만 통과시켜(single forward pass) 답을 낸다고 분석했다 [S-33]. 회사가 확인한 구조는 아니고 외부 필자의 해석이다. TechCrunch는 Jev가 트랜스포머 기반이며, 기존 오픈 웨이트 모델 위에 만들었다는 추측도 있다고 전했다 [S-46].

이 해석이 맞다면 속도 차이의 이유가 설명된다. Jev의 응답 시간은 70~500ms라고 발표됐다 [S-32]. 서술형 LLM은 보통 몇 초가 걸린다. 여러 질문을 동시에 처리하기도 쉽다. 글을 순서대로 쓸 필요가 없기 때문이다 [S-33].

### 차별점 2. 답의 모양을 개발자가 먼저 정한다

OMR 카드는 개발자가 인쇄한다. 보기가 "환불·교환·배송문의·상담원연결" 네 개라면 Jev는 이 넷 밖의 답을 낼 수 없다. 그래서 회사는 형식 오류가 수학적으로 0이고, Jev는 환각을 일으킬 수 없다고 주장한다 [S-48].

"형식 오류 0"은 설계상 맞는 말이다. "환각 없음"은 조심해서 읽어야 한다. Jev도 틀린 칸을 칠할 수 있다. 문의가 실제로는 환불인데 교환을 고를 수 있다. Goedecke는 이를 두고 틀린 선택을 환각이라고 부르지 않았을 뿐이라고 지적했다 [S-33]. 보기에 정답이 아예 없을 때도 Jev는 가장 가까운 칸을 칠한다.

### 차별점 3. 확신도를 숫자로 함께 준다

Jev는 칸을 칠하면서 "이 답이 맞을 확률"을 숫자로 적는다 [S-46][S-48]. 서술형 LLM도 "아마 교환일 것 같습니다"라고 말할 수는 있다. 하지만 그 "아마"가 몇 퍼센트인지는 알 수 없다.

회사는 이 확률을 믿을 수 있게 만드는 데 학습의 초점을 맞췄다고 밝혔다. 학습 방법의 이름은 RLCD, 풀어 쓰면 Reinforcement Learning for Calibrated Decisions다 [S-48]. 여기서 보정(calibration)은 모델이 말한 확률과 실제 정답률이 맞아떨어지는 정도다. 잘 보정된 모델이 "80%"라고 한 답 100개를 모으면 실제로 80개쯤 맞아야 한다.

이 숫자가 중요한 이유는 자동화 때문이다. 예를 들어 "확률 95% 이상이면 자동 처리, 그 아래면 사람에게 넘긴다"는 규칙을 짤 수 있다. Bryo AI의 CTO도 이 "진짜 확률"이 자동화에 딱 맞다고 평가했다 [S-46]. 다만 보정이 실제로 잘 되는지는 아직 아무도 공개적으로 재지 않았다.

주의할 점이 하나 있다. 학계에도 RLCD라는 약어를 쓰는 2023년 논문이 있다. 풀네임은 Reinforcement Learning from Contrastive Distillation이고, 언어모델 정렬용 데이터를 만드는 기법이다 [S-11]. 약어만 같고 전혀 다른 기술이다. TypeSafe의 RLCD는 학습 방법이 공개되지 않았다 [S-48].

### 예시 하나로 비교하기

고객 문의 "지난주 주문한 신발 사이즈가 안 맞아서 바꾸고 싶어요"를 분류한다고 해 보자. 작성팀이 구성한 예시다.

서술형 LLM에 문법 제약 디코딩을 붙이면 모델이 `{`, `"intent"`, `:`, `"교환"`, `}`을 차례로 쓴다. 조각마다 모델을 한 번씩 돌리고 감독관 검사를 거친다 [S-26]. 결과는 `{"intent": "교환"}`이고, 확신도는 따로 나오지 않는다.

Jev는 문의와 보기 네 개를 받아 모델을 한 번 돌리고 "교환, 확률 0.92" 같은 값을 돌려준다고 해석된다 [S-33]. 확률 0.92는 설명을 위한 가상의 숫자다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_06.webp" alt="A dark software dashboard shows a Doom game window, code panels, and connected flowchart diagrams." />
<figcaption><em>TypeSafe의 공개 데모: Jev가 게임 Doom의 다음 행동을 실시간으로 고른다, 출처: https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711</em></figcaption>
</figure>

TypeSafe의 대표 데모도 같은 구조다. Jev가 게임 Doom에서 매 순간 정해진 행동 가운데 다음 행동을 고른다 [S-34]. 서술형 LLM으로는 판단 한 번에 몇 초씩 걸려 게임이 되지 않는다.

### 한눈에 보는 차이

| 구분 | 서술형 LLM | LLM + 문법 제약 디코딩 | Jev |
|---|---|---|---|
| 비유 | 서술형 답안지 | 칸이 그어진 서술형 답안지 | OMR 카드 |
| 답을 만드는 방식 | 한 조각씩 쓴다 | 한 조각씩 쓰되 매번 검사 | 한 번에 고른다(외부 해석) [S-33] |
| 형식 오류 | 생길 수 있다 | 거의 없다 [S-03] | 설계상 없다 [S-48] |
| 확신도 | 알 수 없다 | 알 수 없다 | 확률로 준다 [S-46] |
| 긴 설명 | 가능 | 가능 | 불가 [S-48] |
| 잘 맞는 일 | 글쓰기·추론 | 긴 JSON·복잡한 스키마 | 짧은 보기 중 고르기 |

---

## 5. 얼마나 빠르고 싼가: 회사 수치와 외부 수치

### 회사가 밝힌 수치

TypeSafe는 자체 평가에서 Jev가 GPT-6 Astra·Fable 5.1 평균보다 193.6배 빠르고 444.6배 싸다고 발표했다 [S-48]. 회사도 이 수치가 실제 이득의 상한선이라고 밝혔다. 평가 방법과 데이터는 공개하지 않았다 [S-48].

가격은 입력 100만 토큰당 0.042달러이고, 출력 토큰은 받지 않는다 [S-32][S-48]. Doom 데모에서는 Jev가 0.114초, GPT-5.6 Terra가 8.566초 걸렸다 [S-34]. 약 75배 차이다. The Register는 이 수치가 TypeSafe 자체 데모에서만 나왔다고 명시했다 [S-34].

### 외부에서 나온 수치

TypeSafe 밖에서 나온 속도 수치는 하나뿐이다. Vercel의 Pranit Sharma가 위험 명령어를 걸러내는 분류기를 GPT-5.6 Luna에서 Jev로 바꿨더니 5~18배 빨라졌다고 TechCrunch에 전했다 [S-46]. 측정 방법은 공개되지 않았다.

정확도에 대한 외부 발언도 하나 있다. Bryo AI의 CTO는 Jev가 훨씬 싸지만 정확도는 Gemini가 조금 더 높았다고 말했다 [S-46]. 빠르고 싸다는 것과 정확하다는 것은 별개라는 뜻이다.

### 왜 193.6배와 5~18배가 이렇게 다른가

두 수치는 열 배 넘게 차이 나지만 원인은 확정할 수 없다. 가능한 설명은 비교 조건이다. 비교 대상 LLM이 답 앞에 긴 설명이나 추론을 쓰게 하면 서술형 쪽이 훨씬 느려지고 격차가 커진다. 반대로 LLM에게도 답만 짧게 쓰게 하면 격차는 줄어든다 [S-33]. 이는 작성팀의 추론이다. 실제 도입 효과는 5~18배 쪽에 가까울 가능성이 높지만, 이 역시 독립 측정으로 확인해야 한다.

---

## 6. 어디에 쓰면 좋고, 어디에 안 맞는가

### 잘 맞는 일

- **대량 분류**: 고객 문의 분류, 스팸·유해 게시물 판정, 리뷰 감정 분석
- **라우팅**: 요청을 어느 모델·부서·도구로 보낼지 정하기
- **자동화의 관문**: 확신도가 높으면 자동 처리하고 낮으면 사람에게 넘기기
- **실시간 판단**: 게임 캐릭터 조작, 로봇의 즉각 반응처럼 몇 초를 기다릴 수 없는 곳
- **LLM 앞단 필터**: 비싼 LLM을 부르기 전에 "이 요청은 LLM이 필요한가"를 먼저 가르기

### 안 맞는 일

- **글쓰기와 설명**: Jev는 문장을 만들지 않는다 [S-48]
- **긴 추론**: 단계적으로 따져 봐야 하는 문제는 최상위 LLM만큼 풀기 어렵다. 답 전에 생각할 시간(추론)을 쓰지 않기 때문이다 [S-33]
- **근거 설명이 필요한 판단**: 왜 그 답을 골랐는지 말하지 않는다 [S-32]. 감사나 규제 대응이 필요한 곳에서는 LLM을 함께 써야 한다
- **이미지 판단**: 아직 이미지를 입력으로 받지 않는다 [S-48]

### 써 보는 방법

Jev는 얼리 액세스 중이며 공식 Python·TypeScript SDK로 호출한다 [S-38][S-39]. Vercel AI Gateway에서도 쓸 수 있다 [S-47]. Vercel에서는 출시 24시간 만에 유료 팀 약 13%가 써 봤다 [S-35]. 이 수치는 관심도를 보여 줄 뿐 성능 근거는 아니다.

TypeSafe는 같은 질문을 OpenAI·Anthropic 모델에도 보내 결과를 비교하는 도구(adapter)를 공개했다 [S-40]. 도입을 검토한다면 자기 데이터 수백 건으로 속도·비용·정확도를 함께 재 보는 것이 가장 확실하다. 작성팀은 Jev를 직접 실행하지 않았다.

---

## 7. 한계와 아직 모르는 것

**구조가 공개되지 않았다.** 모델 크기, 아키텍처, 학습 데이터, RLCD의 구체 방법이 모두 비공개다 [S-48]. 가중치도 공개되지 않아 API로만 쓸 수 있다. 데이터를 외부로 보낼 수 없는 환경에서는 도입이 어렵다.

**성능 수치를 아무도 독립 재현하지 않았다.** 회사 수치는 방법이 비공개인 자체 평가이고, 외부 수치는 측정 방법이 없는 전언이다 [S-46][S-48]. heise도 회사 수치를 전하면서 설명이 부족하다고 지적했다 [S-32].

**확률이 정말 믿을 만한지 모른다.** 보정은 Jev의 핵심 약속이지만 공개 측정이 없다 [S-48]. 확률을 자동 승인 기준으로 쓰기 전에 자기 데이터로 먼저 확인해야 한다.

**기술적 해자가 약할 수 있다.** Goedecke는 기존 LLM에서도 답 앞부분을 미리 채워 두고(prefill) 한 조각만 뽑으면 비슷한 효과를 낼 수 있다고 봤다 [S-33]. 그렇다면 다른 회사가 비슷한 서비스를 빠르게 따라올 수 있다.

**보기 밖의 답은 여전히 문제다.** 정답이 보기에 없으면 Jev는 가장 가까운 칸을 확신 있게 고를 수 있다. 보기에 "기타"나 "판단 보류"를 넣어 두는 것이 안전하다.

---

## 8. 출처와 조사 범위

- **기준일**: 2026-09-19. 수집 연도 2024~2026, 계보 확인용 이전 논문(2019·2022·2023) 포함.
- **검색 범위**: arXiv 논문, 기업 기술 블로그, 기술 매체, 공식 GitHub 저장소. 검증 출처 48건.
- **제외 조건**: 투자·밸류에이션·인수 기사, 카너먼 이론의 비 AI 맥락 자료.
- **드롭 자료**: OpenAI 공식 문서 3건은 HTTP 403으로 원문을 확인하지 못해 제외했다.
- **재현 여부**: 직접 재현은 수행하지 않았다.
- **개인 블로그·커뮤니티 자료**: S-33·S-37은 해석 보조로만 인용했고 성능 수치의 단독 근거로 쓰지 않았다.
- **v2 변경**: v1은 성능 수치 검증 중심이었다. v2는 같은 출처로 개념·필요성·차별점을 먼저 설명하도록 재구성했다. v1은 같은 폴더 `_v1_verification-focused.md`에 보존했다.

### References

S-01. Automata-based Constraints for Language Model Decoding — Terry Koo, Frederick Liu, Luheng He, COLM 2024 (First Conference on Language Modeling). [원문](https://research.google/pubs/automata-based-constraints-for-language-model-decoding/)
S-02. Mask-Predict: Parallel Decoding of Conditional Masked Language Models — Marjan Ghazvininejad, Omer Levy, Yinhan Liu 외, EMNLP 2019, 2019-11-02. [원문](https://ai.meta.com/research/publications/mask-predict-parallel-decoding-of-conditional-masked-language-models/)
S-03. XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models — Yixin Dong, Charlie F. Ruan, Yaxing Cai 외, MLSys 2025, 2025-05-12. [원문](http://arxiv.org/abs/2411.15100v3)
S-08. Grammar-Aligned Decoding — Kanghee Park, Jiayu Wang, Taylor Berg-Kirkpatrick 외, NeurIPS 2024. [원문](http://arxiv.org/abs/2405.21047v4)
S-11. RLCD: Reinforcement Learning from Contrastive Distillation for Language Model Alignment — Kevin Yang, Dan Klein, Asli Celikyilmaz 외, ICLR 2024. [원문](http://arxiv.org/abs/2307.12950v3)
S-12. Efficient Grammar-Constrained Decoding via Parser Stack Classification — Yongmin Li, Yihong Dong, Jia Li 외, ISSTA 2026. [원문](http://arxiv.org/abs/2608.03065v1)
S-19. Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models — Zhi Rui Tam, Cheng-Kuang Wu, Yi-Lin Tsai 외, preprint, 2024-10-14. [원문](http://arxiv.org/abs/2408.02442v3)
S-22. Don't Fine-Tune, Decode: Syntax Error-Free Tool Use via Constrained Decoding — Kexun Zhang, Hongqiao Chen, Lei Li 외, preprint. [원문](http://arxiv.org/abs/2310.07075v3)
S-26. Efficient Guided Generation for Large Language Models — Brandon T. Willard, Rémi Louf, preprint, 2023-08-19. [원문](http://arxiv.org/abs/2307.09702v4)
S-30. Accelerating Constrained Decoding with Token Space Compression — Michael Sullivan, Alexander Koller, preprint (EMNLP 2026 심사 중). [원문](http://arxiv.org/abs/2605.29986v1)
S-32. AI model Jev to make machines decide faster — heise.de 편집부 / Heise Online, 2026-09-16. [원문](https://www.heise.de/en/news/AI-model-Jev-to-make-machines-decide-faster-11457071.html)
S-33. Jev means structured output is interesting again — Sean Goedecke / 개인 블로그 (seangoedecke.com), 2026-09-16. [원문](https://www.seangoedecke.com/jev-means-structured-output-is-interesting-again/)
S-34. TypeSafe AI debuts model for machines that plays Doom — Thomas Claburn / The Register, 2026-09-16. [원문](https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711)
S-35. Jev is the fastest-adopted model in AI Gateway history — Amelia Charles, Harpreet Arora, Eric Dodds / Vercel, 2026-09-18. [원문](https://vercel.com/blog/ai-gateway-jev-model-launch)
S-38. typesafe-ai/typesafe-sdk-python — github.com, 날짜 미기재. [원문](https://github.com/typesafe-ai/typesafe-sdk-python)
S-39. typesafe-ai/typesafe-sdk-js — github.com, 날짜 미기재. [원문](https://github.com/typesafe-ai/typesafe-sdk-js)
S-40. typesafe-ai/system-one-adapter-python — github.com, 날짜 미기재. [원문](https://github.com/typesafe-ai/system-one-adapter-python)
S-42. mlc-ai/xgrammar — github.com, 날짜 미기재. [원문](https://github.com/mlc-ai/xgrammar)
S-45. Small Language Models for Agentic Systems: A Survey of Architectures, Capabilities, and Deployment Trade offs — Raghav Sharma, Manan Mehta, preprint, 2025-10-04. [원문](http://arxiv.org/abs/2510.03847v1)
S-46. A new kind of AI model from a ChatGPT inventor is thrilling developers — Tim Fernholz / TechCrunch, 2026-09-18. [원문](https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/)
S-47. TypeSafe AI's Jev now available on AI Gateway — Rohan Taneja, Zachary Chen, Jerilyn Zheng / Vercel (Changelog), 2026-09-16. [원문](https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway)
S-48. Introducing System One Models & Jev — Diogo Almeida / TypeSafe AI, TypeSafe AI Blog (1차 출처), 2026-09-18. [원문](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

본문에서 인용하지 않은 나머지 검증 출처 26건은 `verified_sources.json`과 v1 리포트에 남아 있다.

---

## 부록. 용어

| 용어 | 설명 |
|---|---|
| LLM | 대규모 언어모델. ChatGPT·Claude·Gemini처럼 글을 생성하는 AI |
| 토큰 | 모델이 글을 쓰는 최소 조각. 단어나 글자 일부 |
| 자기회귀 생성 | 앞 조각을 보고 다음 조각을 하나씩 쓰는 방식 |
| forward pass | 입력을 모델에 한 번 통과시켜 결과를 얻는 계산 |
| 문법 제약 디코딩(GCD) | 모델이 한 조각 쓸 때마다 형식에 어긋나는 조각을 막는 기법 |
| JSON | 프로그램끼리 데이터를 주고받는 표준 텍스트 형식 |
| 보정(calibration) | 모델이 말한 확률과 실제 정답률이 맞아떨어지는 정도 |
| RLHF | 사람의 선호로 보상 기준을 만들고 강화학습으로 모델을 다듬는 방법 |
| prefill | 답의 앞부분을 미리 채워 두고 나머지만 생성하게 하는 기법 |
| 오픈 웨이트 | 학습된 모델 파일(가중치)을 공개해 누구나 내려받아 쓸 수 있는 모델 |
