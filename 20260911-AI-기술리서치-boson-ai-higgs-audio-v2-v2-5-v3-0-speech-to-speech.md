# Boson AI Higgs 모델군 기술 리서치 — LLM 안의 오디오 전용 FFN이 차별점이고, RealTime은 지연·언어를 공개했지만 구조는 여전히 블랙박스다

> 작성일: 2026-09-11 | 작성: AI 리서치팀

---

## 1. Executive Summary — 차별점은 DualFFN이고, 검증은 벤더 자료에 머문다

**Higgs의 핵심은 LLM 속에 심은 2.2B 오디오 전용 FFN이다.** Higgs Audio v2는 LLM(대규모 언어 모델) 백본 Llama-3.2-3B(3.6B)에 오디오용 FFN(피드포워드 층) 2.2B를 더하고도 **원래 LLM과 같은 FLOPs(부동소수점 연산량)를 유지한다** [S-11].

**상황**: Boson AI는 TTS(음성 합성) 2·2.5, STT(음성 인식) 3, TTS 3를 차례로 공개했고 speech-to-speech는 Higgs Realtime API로 제공한다 [S-11][S-44][S-45][S-53][S-46].
**판단**: 생성 모델의 설계는 모델카드로 확인되고, Realtime의 지연(약 0.70초)·언어(100+)는 벤더 블로그로 확인된다. 다만 Realtime의 파라미터·상세 아키텍처·벤치마크 방법론은 여전히 공개 자료에 없다 [S-46][S-56][S-57].
**액션**: 오픈 가중치 모델로 한국어 품질을 자체 측정하고, Realtime은 TTFA(Time-to-First-Audio, 첫 오디오까지 체감 시간) 기준을 통일한 A/B로 검증한다.
**신뢰도**: 중간 — 1차 출처 40개, peer-reviewed 16개, 재현 코드 공개 23개. 단 Higgs 아키텍처를 다룬 논문은 0편이다.

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL (도입 준비도) | 기준/출처 |
|------|------|--------------------|-----|----------|
| DualFFN 학습 속도 보존율 (v2) | 원 LLM의 91% | 파라미터 +2.2B, FLOPs 증가 0 | 7 | 모델카드, 2026-09-11 조회 [S-11] |
| 통합 토크나이저 프레임레이트 | 25fps · 2kbps | Mimi 12.5Hz 대비 프레임 2배 | 4 | 모델카드 [S-12], 비교 [S-49] |
| 첫 토큰 레이턴시 (v2.5) | 150ms | v2 약 200ms 대비 -25%, 측정 HW 미공개 | 2 | 벤더 블로그 2026-01-09 [S-44] |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_person_02.webp" alt="Sesame web app interface" />
<figcaption><em>Sesame web app interface, 출처: https://www.sesame.com/blog/crossing-the-uncanny-valley-of-voice</em></figcaption>
</figure>


IRL(Implementation Readiness Level)은 1~9 척도다. v2.5의 IRL 2는 공개 가중치가 확인되지 않아 보수 판정한 값이다 [S-44].

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| Higgs TTS 2 (v2) HF(Hugging Face) 월간 다운로드(최근 30일) | 414,882회 (2026-09-11 HF API 조회, `downloads` 필드는 최근 30일 기준) | [S-11] |
| 회사 규모 | 30명 이상, 3개 거점 | [S-54] |

### Top Findings

- **DualFFN은 연산량을 늘리지 않고 오디오를 분리했다**: DualFFN(텍스트·오디오 이중 FFN)은 오디오 토큰 전용 FFN을 "audio-specific expert"로 둔다 [S-11].
- **v2.5는 크기를 줄이고 GRPO로 정렬했다**: GRPO(Group Relative Policy Optimization, 그룹 상대 정책 최적화)를 Voice Bank 데이터에 적용해 영·중·한·일 4개 언어를 최적화했다 [S-44].
- **"94개 언어"는 STT 3 한정 수치다**: TTS 3와 Realtime은 각각 별도로 100개 이상을 발표했다 — TTS 3는 평가셋 커버리지 기준, Realtime은 "언어별 설정 불필요"라는 제품 설명 기준이다 [S-45][S-53][S-46][S-56].
- **우위 근거 벤치마크 3편은 창업자 공저다**: EmergentTTS-Eval·IHBench·WildASR은 제3자 평가가 아니다 [S-01][S-36][S-43].
- **Higgs 모델을 평가한 제3자 결과는 0건이다**: 수집 자료 57건 중 독립 재현 사례가 없다 [S-45].

### Key Insights

- **[연구]** 모달리티별 FFN 분리가 텍스트 능력 보존과 오디오 품질을 함께 잡는지는 통제 실험으로 아직 증명되지 않았다.
- **[엔지니어링]** 오픈 가중치 생성 모델과 폐쇄형 Realtime API는 검증 난이도가 달라 PoC(개념 검증) 설계를 따로 해야 한다.
- **[조직]** 벤더 수치를 자체 측정으로 재현하기 전까지 Higgs는 "후보"이지 "기본값"이 아니다.

---

## 2. Background & Context — 오디오 네이티브는 한 가지 구조가 아니다

이 섹션은 "Boson의 Higgs 모델군은 어떤 문제 정의에서 나왔고, 제품 라인은 무엇으로 구성되는가"에 답한다.

### 2-1. 오디오 네이티브는 중간 텍스트를 거치지 않는 설계로 정의된다

**핵심 한 줄**: **캐스케이드와 네이티브의 경계는 중간 텍스트에 있다.**

ASR(Automatic Speech Recognition, 음성 인식)→LLM→TTS 캐스케이드는 모듈을 이어 붙인다 [S-51]. 종단형 구조는 LLM이 오디오 토큰을 직접 읽고 쓴다 [S-51][S-20].

풀-듀플렉스(full-duplex, 전이중) 모델은 듣기와 말하기를 동시에 처리한다. 최근 서베이는 이를 L0~L3 아키텍처 계층으로 나눈다 [S-38]. 캐스케이드는 여전히 실무 기준선이다. AI 면접 데이터 30만 건으로 STT×LLM×TTS 조합 5종을 비교한 연구가 있다 [S-39].

### 2-2. Boson AI는 생성·인식·세션 API 3계열로 제품을 나눴다

**핵심 한 줄**: **Higgs는 단일 모델이 아니라 5개 모델·API의 묶음이다.**

Boson AI는 2023년 Alex Smola와 Mu Li가 창업했다 [S-54]. 팀은 Santa Clara·Toronto·Barrie에 30명 이상이다 [S-54].

> **Boson AI About 페이지** · 조회 2026-09-11 · [S-54]
>
> "Boson AI was founded in 2023 by Dr. Alex Smola and Dr. Mu Li, researchers with decades of experience building machine learning systems at scale."
>
> *Boson AI는 2023년 Alex Smola와 Mu Li가 창업했다. 두 사람은 대규모 머신러닝 시스템을 수십 년간 만든 연구자다.*
>
> 컨텍스트: 창업 연도와 창업자를 확인한 유일한 1차 문구다.

두 창업자의 AWS 경력과 『Dive into Deep Learning』 저자 여부는 About 페이지에 적혀 있지 않다. 수집 자료 기준 **미확인(Insufficient evidence)**이다 [S-54]. 확인되는 학술 이력은 벤치마크 논문 3편의 공저다 [S-01][S-36][S-43].

```
Boson AI Higgs 제품 라인 (2026-09 기준, 출처별 확인 범위)
┌──────────────── 생성(TTS) ────────────────┐   ┌── 인식(STT) ──┐
│ Higgs Audio v2 = TTS 2  (DualFFN, 오픈)   │   │ Higgs STT 3    │
│ Higgs TTS 2.5          (1B, GRPO)         │   │ (Audio v3 STT) │
│ Higgs TTS 3            (4B, 100+ 언어)    │   │ 94개 언어      │
└───────────────────────────────────────────┘   └────────────────┘
┌──────────── 세션 API ─────────────┐   ┌──── 기타 ──────────────┐
│ Higgs Realtime (음성-음성)        │   │ Higgs Avatar (영상)    │
│ 지연 0.70초·언어 100+ 공개         │   │ Feynman Flow: 근거 없음 │
│ 파라미터·구조 상세: 미공개         │   │                         │
└───────────────────────────────────┘   └─────────────────────────┘
출처: [S-11][S-44][S-53][S-45][S-46][S-56][S-57]
```

HF 저장소 ID가 `bosonai/higgs-tts-2-3b-base`로 바뀌어 v2는 "TTS 2"로 불린다 [S-11]. "v3.0"은 단일 모델이 아니라 STT 3과 TTS 3의 별도 발표다 [S-45][S-53]. 사용자가 제시한 **Feynman Flow는 수집 자료 57건과 공식 API 개요 어디에도 없다 — Insufficient evidence** [S-46].

### 2-3. 코덱과 LLM이 맞물린 2024~2026년에 제품군이 나왔다

**핵심 한 줄**: **Higgs는 코덱 3년·오디오 LLM 2년 위에 섰다.**

```
2022-10 EnCodec, 스트리밍 신경 코덱 ............................ [S-03]
2022-12 Whisper, 68만 시간 약지도 다국어 ASR .................... [S-09]
2023    Boson AI 창업 ............................................ [S-54]
2023-06 DAC, 44.1kHz를 8kbps로 약 90배 압축 ...................... [S-04]
2024-06 Seed-TTS, 대규모 자기회귀 TTS ............................ [S-30]
2024-08 Mini-Omni, 오픈소스 종단형 실시간 모델 ................... [S-23]
2024-10 Moshi 풀-듀플렉스 / GPT-4o System Card ............. [S-25][S-10]
2025-02 Sesame CSM 기술 블로그 ................................... [S-49]
2025-04 Higgs Audio v2 첫 공개 ................................... [S-52]
2026-01 Higgs TTS 2.5 (1B, GRPO) ................................. [S-44]
2026-03 Higgs STT 3 (94개 언어) .................................. [S-45]
2026-06 Higgs TTS 3 (100+ 언어) / STT 3 모델카드 갱신 ...... [S-53][S-13]
2026-08 Higgs Realtime 공개, 지연 0.70초·언어 100+ ........... [S-56][S-57]
```

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_person_03.webp" alt="We’re on a journey to advance and democratize artificial intelligence through open source and open science." />
<figcaption><em>We’re on a journey to advance and democratize artificial intelligence through open source and open science., 출처: https://huggingface.co/bosonai/higgs-audio-v3-stt</em></figcaption>
</figure>


같은 기간 Alibaba·Moonshot·NVIDIA도 종단형 오디오 모델을 냈다 [S-34][S-21][S-28]. Higgs는 이 흐름의 한 갈래다.

**왜 진짜 중요한가**
"Higgs"라는 이름 아래 성숙도가 다른 모델이 섞여 있다. 오픈 가중치 TTS 2와 문서만 있는 Realtime을 같은 신뢰도로 다루면 판단이 틀어진다. 제품별 확인 범위를 먼저 나눠야 기술 비교가 성립한다.

---

## 3. Technical Deep Dive — 모달리티별 FFN과 통합 토크나이저가 설계의 두 축이다

이 섹션은 "Higgs 생성 모델은 무엇으로 구성되고, 오디오 토큰은 어떤 경로로 흐르는가"에 답한다.

### 3-1. DualFFN은 어텐션을 공유하고 FFN만 모달리티별로 나눈다

**핵심 한 줄**: **어텐션은 하나, FFN은 둘이다.**

**특징 (구성요소)**: 백본은 Llama-3.2-3B(3.6B)이고, 오디오 전용 FFN 2.2B가 붙는다 [S-11]. 모델카드는 이 층을 "audio-specific expert"라 부른다 [S-11]. 사전학습 데이터는 AudioVerse 1,000만 시간이다 [S-11]. 여러 ASR 모델과 사운드 이벤트 분류기로 자동 주석을 달았다 [S-11].

**설명 (동작)**: 텍스트 토큰과 오디오 토큰은 같은 셀프 어텐션에서 서로를 본다. FFN 단계에서만 토큰 유형에 따라 경로가 갈린다 [추론]. 토큰마다 FFN을 하나만 거치므로 연산량은 원 LLM과 같다는 모델카드 설명과 맞는다 [S-11].

```
 텍스트 토큰 ─┐                    ┌─ 오디오 토큰 (토크나이저 코드)
              ▼                    ▼
        ┌──────────────────────────────────┐
        │  Shared Self-Attention (Llama)   │  ← 교차 모달 문맥 공유
        └───────────────┬──────────────────┘
               토큰 유형 마스크 m
          m=0 ┌─────────┴─────────┐ m=1
              ▼                   ▼
     ┌────────────────┐  ┌──────────────────┐
     │ Text FFN       │  │ Audio FFN        │  ← +2.2B, 오디오 전용
     │ (원 LLM 가중치) │  │ (audio expert)   │
     └───────┬────────┘  └────────┬─────────┘
             └──────── 잔차 합 ───┘   × N 레이어
                        ▼
          텍스트 헤드 / 오디오 코드 헤드 → 토크나이저 디코더 → 24kHz 파형
출처: 구성 [S-11][S-12], 라우팅 방식은 [추론]
```

```math
h' = h + \mathrm{Attn}(h), \quad y = h' + (1-m)\,\mathrm{FFN}_{text}(h') + m\,\mathrm{FFN}_{audio}(h')
```

| 변수 | 정의 | 도메인 |
|------|------|--------|
| $h$ | 레이어 입력 은닉 상태 | $\mathbb{R}^{d}$ |
| $\mathrm{Attn}$ | 텍스트·오디오 공유 셀프 어텐션 | $\mathbb{R}^{d} \to \mathbb{R}^{d}$ |
| $m$ | 토큰 모달리티 마스크 (오디오=1) | $\{0,1\}$ |
| $\mathrm{FFN}_{audio}$ | 오디오 전용 FFN (2.2B 합계) | $\mathbb{R}^{d} \to \mathbb{R}^{d}$ |

수식은 모델카드 서술을 옮긴 개념도다. 실제 게이팅 방식은 코드로 확인해야 한다 [추론].

### 3-2. 통합 토크나이저는 음성·음악·효과음을 하나의 코드 공간에 넣는다

**핵심 한 줄**: **토크나이저 하나가 세 종류 오디오를 맡는다.**

**특징**: 토크나이저는 음성·음악·사운드 이벤트를 함께 학습한 단일 모델이다 [S-12]. 비(非)디퓨전 인코더·디코더를 써서 배치 추론이 빠르다 [S-12]. 평가표상 의미 증류(semantic distillation)를 적용했다 [S-12].

**설명**: 파형을 프레임 단위 잠재 벡터로 바꾸고, 잔차 양자화로 이산 코드를 만든다. RVQ(Residual Vector Quantization, 잔차 벡터 양자화)는 EnCodec·DAC 이후 표준 표현이다 [S-03][S-04][S-18].

```
24kHz 파형 → [Encoder] → 프레임 잠재 → [RVQ 코드북 1..Nq] → 이산 코드 → LLM
                   ▲ 의미 증류(SD)                                    │
LLM 출력 코드 → [Non-diffusion Decoder] → 24kHz 파형 ◄──────────────────┘
출처: [S-12]
```

```math
\text{bitrate} = f_r \times N_q \log_2 N_{cb}
```

| 변수 | 정의 | 도메인 |
|------|------|--------|
| $f_r$ | 초당 프레임 수 | Hz |
| $N_q$ | 양자화 레이어(코드북) 수 | 정수 |
| $N_{cb}$ | 코드북 크기 | 정수 |

모델카드는 이 식을 제시하지만 $N_q$·$N_{cb}$ 값은 밝히지 않는다 [S-12]. 공개 비트레이트로 역산하면 프레임당 80비트다 [추론].

의미 손실 보완은 분야 공통 과제다. SpeechTokenizer는 의미·음향을 레이어별로 나누고, X-Codec은 RVQ 앞에 의미 특징을 넣는다 [S-05][S-06]. 코덱 평가 기준을 다시 짜자는 벤치마크도 나왔다 [S-37][S-26].

| 토크나이저 | 프레임/비트레이트 | 설계 선택 | 출처 |
|-----------|------------------|----------|------|
| Higgs v2 | §1 지표 참조 | 3도메인 공동 학습 + SD | [S-12] |
| Mimi (Moshi·CSM) | 12.5Hz, split-RVQ | 0번 코드북에 의미 집중 | [S-49][S-25] |
| GLM-4-Voice | 175bps 단일 코드북 | 초저비트레이트 | [S-22] |
| Qwen3-TTS | 12.5Hz/12Hz 듀얼트랙 | 이중 토크나이저 | [S-24] |
| CosyVoice 2 | 유한스칼라 양자화 | 코드북 활용도 향상, LLM 백본 직결 | [S-31] |
| VoxCPM · VibeVoice | 이산 토큰 없음 / 80배 압축 | 토크나이저 제거·next-token diffusion | [S-32][S-42] |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_key_content_04.webp" alt="Objective metric results for Homograph Disambiguation and Pronunciation Consistency tests" />
<figcaption><em>Objective metric results for Homograph Disambiguation and Pronunciation Consistency tests, 출처: https://www.sesame.com/blog/crossing-the-uncanny-valley-of-voice</em></figcaption>
</figure>


### 3-3. 세대 교체는 축소·정렬·과제 분리 순서로 진행됐다

**핵심 한 줄**: **v2.5는 줄였고, v3는 나눴다.**

TTS 2.5는 1B 자기회귀 오디오 트랜스포머다 [S-44]. DualFFN 유지 여부는 블로그에 없다 — Insufficient evidence [S-44]. 정렬에는 GRPO를 Voice Bank 데이터에 적용했다 [S-44]. 보상 함수는 공개하지 않았다 [S-44].

GRPO는 가치 함수 없이 같은 입력의 샘플 그룹 안에서 보상을 정규화한다 [S-27].

```math
A_i = \frac{r_i - \mathrm{mean}(r_1,\dots,r_G)}{\mathrm{std}(r_1,\dots,r_G)}
```

| 변수 | 정의 | 도메인 |
|------|------|--------|
| $r_i$ | i번째 샘플 음성의 보상 | $\mathbb{R}$ |
| $G$ | 한 입력당 샘플 수 | 정수 |
| $A_i$ | 그룹 상대 이점(advantage) | $\mathbb{R}$ |

오디오에서는 ASR 기반 CER(문자 오류율)·NLL(음의 로그우도) 복합 보상, 미분가능 코덱 보상, Flow-Matching 온라인 RL이 쓰인다 [S-40][S-16][S-17][S-41].

STT 3는 LLM 백본에 전용 인코더를 붙이고 chunk-prefill로 지연을 줄였다 [S-45]. 파라미터는 블로그 2.07B, 모델카드 2.68B로 다르다 [S-45][S-13]. 모델카드는 Whisper-Large-v3 인코더와 Qwen3 디코더 조합을 명시한다 [S-13].

```
음성 → [Whisper-Large-v3 Encoder] → 음향 임베딩 → [Qwen3 Decoder] → 텍스트
        (chunk-prefill 스트리밍)                   (언어 감지·의미 이해)
출처: [S-13][S-45]
```

TTS 3는 HF에 4B 가중치를 공개했고, 인라인 태그로 감정·속도·효과음을 문장 중간에 바꾼다 [S-53]. 아키텍처 세부는 블로그에 없다 [S-53].

### 3-4. 캐스케이드·반네이티브·네이티브·풀-듀플렉스 4가지로 나뉜다

**핵심 한 줄**: **지연이 쌓이는 위치가 구조를 가른다.**

```
[캐스케이드]  음성 → ASR → 텍스트 → LLM → 텍스트 → TTS → 음성     단계 지연 누적
[반네이티브]  음성 → 오디오 인코더 → LLM → 텍스트 (Higgs STT 3)
[네이티브]    텍스트/음성 → LLM(DualFFN) → 오디오 코드 → 디코더 (Higgs TTS 2)
[풀-듀플렉스] 사용자 스트림 ┐
             시스템 스트림 ┼→ 단일 LM (텍스트 prefix) → 동시 청취·발화 (Moshi)
출처: [S-51][S-38][S-13][S-11][S-25]
```

Moshi는 텍스트 토큰을 오디오 토큰의 접두로 예측하는 Inner Monologue를 쓴다 [S-25]. Kyutai는 같은 멀티스트림 설계를 동시통역과 지연 스트림 seq2seq로 넓혔다 [S-02][S-29]. Qwen2.5-Omni는 Thinker-Talker로, LLaMA-Omni는 음성 어댑터로 종단형을 구현했다 [S-34][S-19]. Llama-Mimi는 RVQ 토큰을 평탄화해 단일 트랜스포머로 모델링한다 [S-33].

Higgs Realtime은 API 개요에서 "듣고, 인터럽션과 도구를 처리하고, 응답을 스트리밍하는 지속 세션"으로 설명되고, 제품 블로그는 "종단형(end-to-end)·오디오 네이티브 모델이 듣는 동시에 말한다"고 덧붙인다 [S-46][S-56]. 다만 파라미터·레이어 구성을 다룬 기술 문서가 없어 4유형 중 정확히 어디에 속하는지는 **Insufficient evidence**다 [S-46][S-56].

### 3-5. 구현 조건은 모델마다 라이선스와 로딩 방식이 다르다

| 항목 | TTS 2 (v2) | TTS 2.5 | STT 3 | TTS 3 | 출처 |
|------|-----------|---------|-------|-------|------|
| 정밀도 | 미공개 | FP16 | BF16 | 미공개 | [S-44][S-45] |
| 로딩 | transformers 클래스 `HiggsAudioV2ForConditionalGeneration` | 미공개 | `trust_remote_code` 필요 | SGLang-Omni 쿡북 | [S-11][S-13][S-53] |
| 라이선스 | HF 메타데이터 `other` | 미공개 | Apache 2.0 | 미공개 | [S-11][S-13] |
| GPU 요구 | 모델카드 미기재 | 미기재 | 미기재 | 미기재 | [S-11] |
| 가중치 | 공개 | 미확인 | 공개 | 공개 (4B) | [S-11][S-44][S-13][S-53] |

**함의 (So what)**
- **[연구]** 모달리티별 FFN이 텍스트 능력 퇴행을 막는지 검증할 ablation이 없다. 텍스트 퇴행 없는 통합을 다룬 Audex가 비교 기준이 된다 [S-28].
- **[엔지니어링]** TTS 2 라이선스는 `other`라 상용 조건을 LICENSE 원문으로 확인해야 한다 [S-11]. STT 3는 원격 코드 실행이 필요해 보안 검토가 선행된다 [S-13].
- **[조직]** 오픈 가중치로 PoC를 할 모델(TTS 2·STT 3)과 API로만 검증할 모델(Realtime)을 나눠 담당을 배정한다.

**왜 진짜 중요한가**
DualFFN은 오디오 능력을 더하면서 기존 LLM 연산 예산을 지키는 설계다. 이 선택이 맞다면 3B급 LLM을 오디오 네이티브로 바꾸는 비용 기준이 달라진다. 다만 근거가 모델카드뿐이라 ablation과 코드 확인이 먼저다.

---

## 4. Benchmarks & Evaluation — Higgs의 모든 우위 수치는 벤더 또는 관계자 평가다

이 섹션은 "Higgs는 얼마나 잘 동작한다고 보고됐고, 그 수치는 누가 쟀으며, 경쟁 접근과 무엇이 다른가"에 답한다.

### 4-1. 벤치마크 표에 제3자 평가 행은 하나도 없다

**핵심 한 줄**: **출처 유형을 가리면 Higgs 수치는 전부 자기 보고다.**

출처 유형은 세 가지로 나눈다. **벤더 자체 발표**는 Boson 블로그·모델카드다. **회사 관계자 참여 평가**는 Boson 창업자가 공저한 벤치마크다. **제3자 평가**는 Boson과 저자가 겹치지 않는 평가다.

| 모델 | 평가셋 | 메트릭 | 점수 | 비교 기준 | 기준 시점 | 출처 유형 | 출처 |
|------|--------|--------|------|----------|----------|----------|------|
| TTS 2 | Seed-TTS Eval (EN) | WER / SIM | 2.44 / 67.70 | — | 모델카드 | 벤더 자체 발표 | [S-11] |
| TTS 2.5 | Seed-TTS Eval (EN) | WER / SIM | 1.38 / 73.09 | TTS 2 | 2026-01 | 벤더 자체 발표 | [S-44] |
| TTS 2.5 | Seed-TTS Eval (ZH) | WER / SIM | 1.35 / 76.22 | TTS 2: 1.89 / 73.21 | 2026-01 | 벤더 자체 발표 | [S-44] |
| TTS 2 | EmergentTTS-Eval Emotions | 승률 | 75.71% | gpt-4o-mini-tts | 모델카드 | 벤더 발표 + 관계자 참여 평가셋 | [S-11][S-01] |
| TTS 2 | EmergentTTS-Eval Questions | 승률 | 55.71% | gpt-4o-mini-tts | 모델카드 | 벤더 발표 + 관계자 참여 평가셋 | [S-11][S-01] |
| STT 3 | LibriSpeech test-clean | WER | 1.55 | Whisper-v3-large 2.10, Qwen3-ASR-1.7B 1.62 | 2026-03 | 벤더 자체 발표 | [S-45] |
| STT 3 | LibriSpeech test-other | WER | 3.20 | Whisper-v3-large 4.26, Qwen3-ASR-1.7B 3.40 | 2026-03 | 벤더 자체 발표 | [S-45] |
| STT 3 | CommonVoice-15 (EN) | WER | 6.80 | Whisper-v3-large 10.17 | 2026-03 | 벤더 자체 발표 | [S-45] |
| TTS 3 | Higgs-Multilingual (111개 언어) | macro WER/CER ×100 | 3.61 | 최고 경쟁 3.63 | 2026-06 | 벤더 자체 발표 (내부 평가셋) | [S-53] |
| (Higgs 전 모델) | 제3자 평가 | — | 수집 자료 0건 | — | 2026-09-11 | 제3자 평가 | — |

WER(Word Error Rate, 단어 오류율)은 낮을수록, SIM(Speaker Similarity, 화자 유사도)은 높을수록 좋다. EmergentTTS-Eval은 NeurIPS 2025 채택 논문이지만 Mu Li·Alex Smola가 공저자다 [S-01]. IHBench·WildASR도 같다 [S-36][S-43]. 따라서 이 셋은 **제3자 평가가 아니라 회사 관계자 참여 평가**다.

```
LibriSpeech test-other WER (낮을수록 좋음, 벤더 자체 발표) [S-45]
Higgs STT 3        ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░  3.20
Qwen3-ASR-1.7B     ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░  3.40
Whisper-v3-large   ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  4.26

Seed-TTS Eval EN WER, 세대 비교 (벤더 자체 발표) [S-11][S-44]
TTS 2              ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  2.44
TTS 2.5            ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░  1.38
```

WER 우위를 재현한 독립 결과는 없다 [S-45]. Whisper 원 논문에도 이 비교치는 없다 [S-09]. 풀-듀플렉스 표준 벤치마크는 따로 있다 [S-07][S-08][S-35]. 수집 자료에서 이들 벤치마크에 Higgs 결과가 실린 사례는 확인되지 않는다.

### 4-2. 비교 매트릭스 — 레이턴시 수치는 정의가 달라 순위를 매길 수 없다

**핵심 한 줄**: **같은 "ms"라도 재는 구간이 다르다.**

가격은 6개 접근 모두 수집 자료에 수치가 없다. 빈칸 대신 "공개 수치 없음(수집 자료 기준, 2026-09-11)"으로 적는다.

| 접근 | 아키텍처 | 레이턴시 (측정 구간·기준일) | 가격 | 라이선스·가중치 | 언어 커버리지 | 출처 |
|------|---------|---------------------------|------|----------------|--------------|------|
| **Higgs TTS 2 / 2.5** | Llama 백본 + DualFFN(v2), 1B 자기회귀(2.5) | 첫 토큰 생성 시간(§1 지표), 측정 HW 미공개, 2026-01 | 공개 수치 없음 | v2 `other` 오픈 가중치, 2.5 미확인 | 2.5: 4개 최적화 + 4개 제로샷 | [S-11][S-44] |
| **Higgs Realtime** | 지속 양방향 세션, 인터럽션·도구 호출. 4단계 학습 종단형 모델(벤더 설명), 파라미터·레이어 구성 미공개 | 0.70초 첫 오디오, 0.125초 바지인(barge-in) 정지 (벤더 블로그, 2026-08) | 약 90% 낮음(OpenAI API 대비, 벤더 주장·근거 미공개) | 폐쇄형 API | 100+ 언어, 언어별 설정 불필요 (벤더 발표) | [S-46][S-56][S-57] |
| **OpenAI Realtime API** | 오디오 네이티브 단일 모델, WebRTC·WebSocket, barge-in | API 문서 수치 없음. 참고: GPT-4o 오디오 응답 232~320ms (시스템카드, 2024-10) | 공개 수치 없음 | 폐쇄형 API | 공개 수치 없음 | [S-47][S-10] |
| **Google Gemini Live** | WebSocket 양방향 스트리밍, VAD 인터럽션, 128k 토큰 세션 | 공개 수치 없음 (문서 2026-09-04) | 공개 수치 없음 | 폐쇄형 API | 네이티브 오디오 출력 97개 언어 | [S-48] |
| **ElevenLabs** | 캐스케이드 오케스트레이션 + 억양 분석 턴테이킹 + 저지연 RAG | Flash 모델 추론 약 75ms. TTFA는 네트워크·버퍼링 포함 별도 지표 | 공개 수치 없음 | 폐쇄형 API | 공개 수치 없음 | [S-50][S-55] |
| **Kyutai Moshi** | 풀-듀플렉스 단일 LM, 병렬 스트림, Inner Monologue | 이론 160ms / 실측 200ms (논문, 2024-10) | 해당 없음 (오픈) | GitHub 공개, 라이선스 종류 Insufficient evidence | 공개 수치 없음 | [S-25] |
| **Sesame CSM** | Llama 백본 + 오디오 디코더 2단계, Mimi split-RVQ | 공개 수치 없음 | 해당 없음 (오픈) | Apache 2.0, 2B, transformers 지원 | 공개 수치 없음 | [S-14][S-49] |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_key_content_05.webp" alt="Getting started with the Realtime API | OpenAI API" />
<figcaption><em>Getting started with the Realtime API | OpenAI API, 출처: https://developers.openai.com/api/docs/guides/realtime</em></figcaption>
</figure>


VAD(Voice Activity Detection, 음성 구간 검출)는 사용자 발화 시작을 감지해 인터럽션을 처리한다. RAG(Retrieval-Augmented Generation, 검색 증강 생성)는 응답 전 문서를 검색해 붙인다. TTFA는 네트워크 왕복과 버퍼링을 더한 값이다 [S-50].

**왜 다른가**: 첫째, 측정 구간이 다르다. Higgs TTS는 첫 토큰 생성, Higgs Realtime은 첫 오디오 프레임까지의 왕복 시간, GPT-4o는 오디오 응답, ElevenLabs Flash는 모델 추론만 잰다 [S-44][S-56][S-10][S-50]. 사용자가 체감하는 TTFA는 이 값보다 항상 크다 [S-50]. 둘째, 구조가 지연이 쌓이는 위치를 정한다. 캐스케이드는 단계마다 대기가 생기고, 네이티브는 초당 생성할 오디오 프레임 수가 병목이 된다 [S-51][추론]. 프레임레이트가 높은 토크나이저는 같은 발화 길이에 디코딩 스텝이 더 많다 [S-12][S-49][추론].

**선택 기준**:
- 오픈 가중치로 내부 재현이 필요하면 Moshi·Sesame CSM·Higgs TTS 2를 검토한다 [S-25][S-14][S-11].
- 공식 문서 기준 언어 수가 필요하면 Gemini Live가 유일하게 세션형 수치를 공개했다 [S-48].
- 관리형 세션 API가 우선이면 OpenAI·Gemini·Higgs Realtime을 같은 TTFA 조건에서 A/B로 잰다.

### 4-3. 재현성은 생성 모델만 확보됐고 세션 API는 불가능하다

| 대상 | 코드 | 체크포인트 | 학습 레시피 | 재현 가능 범위 | 출처 |
|------|------|-----------|------------|--------------|------|
| TTS 2 (v2) | GitHub 링크 제공 | 공개 | 데이터 파이프라인 개요만 | 추론·미세조정 | [S-11] |
| 토크나이저 v2 | 공개 | 공개 | $N_q$·$N_{cb}$ 미공개 | 추론 | [S-12] |
| STT 3 | 커스텀 코드 | 공개 | 공개 데이터 사용 명시 수준 | 추론·WER 재측정 | [S-13] |
| TTS 3 | SGLang-Omni 쿡북 | 공개 (4B) | 미공개 | 추론 | [S-53] |
| Higgs Realtime | 없음 | 없음 | 없음 | API 호출만 | [S-46] |
| Moshi / CSM | 공개 | 공개 | 논문·블로그 | 추론·연구 | [S-25][S-14] |

**왜 진짜 중요한가**
표의 모든 Higgs 우위 수치는 자기 보고이거나 관계자 참여 평가셋 위에 있다. 그렇다고 수치가 틀렸다는 뜻은 아니다. STT 3와 TTS 2는 가중치가 공개돼 있어 우리가 직접 재현할 수 있다. 재현 가능성이 신뢰를 대신하는 유일한 경로다.

---

## 5. Adoption — 학계와 산업 (최소화) — Boson은 모델보다 평가셋으로 학계에 들어왔다

이 섹션은 "Higgs 모델군을 누가 어떻게 받아들이고 있는가"에 답한다.

### 5-1. 학계 기여는 벤치마크 3편이고, Higgs 모델 논문은 없다

**핵심 한 줄**: **Boson의 학술 흔적은 평가 도구 쪽에 있다.**

Boson 창업자는 TTS 표현력(EmergentTTS-Eval), 인터럽션 복귀(IHBench), ASR 강건성(WildASR) 벤치마크를 공저했다 [S-01][S-36][S-43]. TTS 2 모델카드는 EmergentTTS-Eval 논문을 태그로 연결한다 [S-11]. Higgs 아키텍처 자체를 다룬 arXiv 논문은 수집 자료에 없다 [S-52].

인접 연구는 활발하다. 역할·목소리 조건화 듀플렉스 모델, 오디오 RL 정렬 연구가 이어진다 [S-15][S-40][S-17].

### 5-2. 산업 통합은 HF·SGLang 경로이고, 시장 수치는 확인되지 않았다

TTS 2는 HF 다운로드 규모가 가장 크다(§1 산업 채택 신호) [S-11]. TTS 3는 SGLang-Omni 추론을 지원한다 [S-53]. Realtime·TTS 3·Avatar는 API 3종으로 제공된다 [S-46].

시장 신호는 두 가지만 적는다. Boson의 펀딩 규모는 About 페이지와 수집 자료 어디에도 없다 — Insufficient evidence [S-54]. 수집 단계에서 시장 키워드를 제외해 market_signal 출처는 0건이다(§9-2).

### 5-3. 성숙도는 과열기이고, IRL은 모델마다 2~7로 갈린다

| 대상 | IRL | 판정 근거 | 도입 시점 | 출처 |
|------|-----|----------|----------|------|
| Higgs TTS 2 (v2) | 7 | transformers 네이티브 클래스, 오픈 가중치 | 즉시 (PoC) | [S-11] |
| Higgs STT 3 | 4 | 체크포인트 공개, 원격 코드 필요 | 3~6개월 | [S-13] |
| Higgs TTS 3 | 4 | 4B 가중치 공개, 아키텍처 미공개 | 3~6개월 | [S-53] |
| Higgs TTS 2.5 | 2 | 가중치 공개 미확인, 벤더 발표만 | 1년+ | [S-44] |
| Higgs Realtime | 3 | 상용 API 가동, 지연·언어 벤더 발표, 파라미터·아키텍처 코드 비공개 | 6개월+ | [S-46][S-56] |

분야 전체 성숙도는 **과열기**로 판정한다 [추론]. 2025~2026년 풀-듀플렉스 벤치마크 4종이 새로 나왔지만 지연 정의는 아직 통일되지 않았다 [S-07][S-08][S-35][S-38].

**함의 (So what)**
- **[연구]** Higgs를 Full-Duplex-Bench-v2 같은 독립 벤치마크에 올리는 작업이 빠져 있다 [S-08].
- **[엔지니어링]** IRL 7인 TTS 2만 transformers 표준 경로로 붙일 수 있다 [S-11].
- **[조직]** Realtime은 지연·언어 수치가 공개돼 PoC 후보에는 넣되, 벤더 수치 독립 재현 전까지는 도입 확정을 보류하고 TTS 2로 먼저 역량을 쌓는다.

**왜 진짜 중요한가**
모델별 IRL 차이가 5단계에 이른다. 브랜드 하나로 묶어 도입하면 가장 약한 고리인 Realtime의 불확실성을 떠안는다. 모델 단위로 도입 시점을 따로 잡아야 한다.

---

## 6. Limitations & Open Problems — 가장 큰 한계는 독립 검증의 부재다

이 섹션은 "Higgs 모델군의 한계와 수집 자료로 답할 수 없는 문제는 무엇인가"에 답한다.

### 6-1. 명시된 한계는 이해상충·자기 보고·공개 수준 세 가지다

**핵심 한 줄**: **근거의 출처가 곧 한계다.**

- **이해상충**: 벤치마크 3편 모두 창업자가 공저했다 [S-01][S-36][S-43].
- **자기 보고**: STT 3의 WER 우위는 제3자 재현이 없다 [S-45].
- **공개 수준**: v2 첫 공개 블로그에는 DualFFN 세부가 없어 모델카드로 보완해야 한다 [S-52][S-11].
- **톤 편향**: v2 첫 공개와 TTS 3 블로그는 baseline 방법론을 공개하지 않았다 [S-52][S-53].
- **폐쇄형 경쟁사**: OpenAI·Gemini·ElevenLabs는 모델 크기와 학습 방법이 비공개다 [S-47][S-48][S-50].

### 6-2. 사용자 전제 중 세 가지는 근거와 다르다

| 전제 | 확인 결과 | 출처 |
|------|----------|------|
| Higgs가 94개 언어를 지원한다 | STT 3 한정 수치다. TTS 3와 Realtime은 각각 별도로 100개 이상을 발표했다 | [S-45][S-53][S-46][S-56] |
| Realtime이 100개 이상 언어를 지원한다 | 확인됨 — Higgs Realtime 제품 페이지·블로그가 "100+ languages, one voice across all of them"을 명시한다. 단 벤치마크 방법론은 비공개다 | [S-56][S-57] |
| EmergentTTS-Eval은 제3자 벤치마크다 | 창업자 공저로 회사 관계자 참여 평가다 | [S-01] |
| Feynman Flow가 제품 라인에 있다 | Insufficient evidence — 55건 중 언급 0건 | [S-46] |
| 창업자가 전 AWS·D2L 저자다 | About 페이지 미기재, 미확인 | [S-54] |

미해결 문제는 다음과 같다.
- Higgs Realtime의 모델 구조·파라미터 (지연·언어 수는 벤더 블로그로 일부 공개됨) [S-46][S-56][S-57].
- DualFFN을 다룬 peer-reviewed 논문과 ablation [S-11].
- STT 3 파라미터 불일치(2.07B vs 2.68B)의 원인 [S-45][S-13].
- OpenAI Realtime API와 Gemini Live의 공식 지연 수치 [S-47][S-48].
- 6개 접근 전부의 API 가격, Moshi 라이선스 종류, CSM 지연 [S-25][S-14].

### 6-3. 위험은 정확성과 운영 축에 몰려 있다

| NIST 축 | 위험 | 대응 |
|---------|------|------|
| 정확성 | 벤더 WER이 사내 도메인에서 재현되지 않을 수 있다 [S-45] | 사내 녹취로 WER 재측정 |
| 견고성 | 소음·억양 강건성 근거가 관계자 참여 벤치뿐이다 [S-43] | 독립 강건성 셋 병행 |
| 설명가능성 | DualFFN 라우팅 방식이 문서화되지 않았다 [S-11] | 코드 리뷰로 확인 |
| 운영 | 원격 코드 실행과 `other` 라이선스 [S-13][S-11], 100+ 언어 제로샷 클로닝 오남용 [S-53] | 보안·법무 검토, 클로닝 동의 절차 |

**왜 진짜 중요한가**
6-2 표의 전제 5개는 모두 근거와 어긋나거나 확인되지 않았다. 이 불일치를 그대로 두면 도입 문서의 숫자가 틀린다. 전제 검증이 기술 검토의 첫 산출물이어야 한다.

---

## 7. Outlook — 검증 가능한 지표 3개가 Higgs의 다음 12개월을 가른다

이 섹션은 "앞으로 Higgs 모델군은 어떻게 검증·진화하고, 우리는 무엇을 준비할지"에 답한다.

### 7-1. Three Horizons 전망

| Horizon | 기간 | 전망 (확률) | 검증 시점·기각 조건 |
|---------|------|-----------|---------------------|
| **H1 (실현됨)** | 2026-08 | Boson이 Realtime의 지연(ms)과 지원 언어 수를 공식 블로그에 기재했다 — 2026-08-04·08-20 블로그로 확인 [S-56][S-57] | 실현. 다음 관찰 대상은 파라미터·아키텍처 상세 공개 여부 |
| **H1** | ~2027-03 | 창업자 비공저 논문이 Higgs TTS·STT를 baseline으로 1편 이상 평가한다 (가능성 높음 >60%) | 2027-03-31 arXiv 검색 / 0편이면 기각 |
| **H2** | 2027~2028 | Higgs Realtime이 Full-Duplex-Bench-v2 또는 HumDial 리더보드에 등재된다 (시나리오 <60%) | 2027-12-31 리더보드 확인 / 미등재면 기각 |
| **H3** | 2029~2031 | 비교 대상 6개 접근 중 4개 이상이 캐스케이드 없이 단일 모델 세션 API를 제공한다 (시나리오 <60%) | 2029-12-31 공식 문서 / ElevenLabs 포함 3개 이하면 기각 |

### 7-2. Watchlist

- Higgs Realtime의 파라미터·아키텍처 상세·독립 벤치마크 공개 여부 (지연·언어는 2026-08 공개됨)
- TTS 2.5 가중치 공개와 라이선스
- STT 3 WER의 독립 재현 결과
- DualFFN ablation 또는 기술 리포트 공개
- 토크나이저 프레임레이트의 12.5Hz 이하 수렴 여부 [S-49][S-24]

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | TTS 2 오픈 가중치로 한국어 문장 200개 합성, WER·SIM 자체 측정 | ~3개월 | 벤더 수치 대비 편차 ±20% 이내 |
| **준비** | STT 3와 Whisper-v3-large를 사내 녹취로 비교, 원격 코드 보안 감사 | 3~6개월 | 사내 WER 격차 재현 여부 |
| **확장** | Realtime·OpenAI·Gemini를 같은 TTFA 조건으로 A/B | 6개월+ | 체감 TTFA p50·p95, 인터럽션 성공률 |

### 7-4. 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

**왜 진짜 중요한가**
세 전망 모두 "Boson이 무엇을 공개하는가"에 달려 있다. 공개가 늦어지면 PoC 결과가 유일한 판단 근거가 된다. 그래서 자체 측정 파이프라인을 먼저 갖추는 쪽이 어떤 시나리오에서도 손해가 없다.

---

## 8. References

> Tier 0 비율: 70.2% (절대 수 40개, 총 57건). Tier 3 비율: 3.5% (2개). Reproducible 23개. 기술 깊이 출처 93.0%, market_signal 0%.

| 분류 | 개수 | 대표 출처 |
|------|------|----------|
| Peer-reviewed | 16 | S-01, S-02, S-03 외 |
| Preprint | 23 | S-21, S-22, S-23 외 |
| 기업 Research-grade (모델카드·연구 블로그) | 6 | S-10, S-11, S-12 외 |
| 기업 Engineering-grade (공식 개발 문서) | 4 | S-46, S-47, S-48 외 |
| 보조 자료 (벤더 발표·회사 소개) | 8 | S-44, S-45, S-52 외 |

### 8-1. Peer-reviewed

- **S-01** | Manku et al. | EmergentTTS-Eval | NeurIPS 2025 (Datasets & Benchmarks), 2025-05 | https://arxiv.org/abs/2505.23009 | T0 · 재현 · COI(창업자 공저)
- **S-02** | Labiausse et al. | High-Fidelity Simultaneous Speech-To-Speech Translation (Hibiki) | ICML 2025, 2025-02 | https://arxiv.org/abs/2502.03382 | T0 · 재현
- **S-03** | Défossez et al. | High Fidelity Neural Audio Compression (EnCodec) | TMLR 2022, 2022-10 | https://arxiv.org/abs/2210.13438 | T0 · 재현
- **S-04** | Kumar et al. | High-Fidelity Audio Compression with Improved RVQGAN (Descript Audio Codec) | NeurIPS 2023 (Spotlight), 2023-06 | https://arxiv.org/abs/2306.06546 | T0 · 재현
- **S-05** | Zhang et al. | SpeechTokenizer | ICLR 2024, 2023-08 | https://arxiv.org/abs/2308.16692 | T0 · 재현
- **S-06** | Ye et al. | Codec Does Matter | AAAI 2024, 2024-08 | https://arxiv.org/abs/2408.17175 | T0 · 재현
- **S-07** | Lin et al. | Full-Duplex-Bench | ASRU 2025, 2025-03 | https://arxiv.org/abs/2503.04721 | T0 · 재현
- **S-08** | Lin et al. | Full-Duplex-Bench-v2 | ACL 2026, 2025-10 | https://arxiv.org/abs/2510.07838 | T0 · 재현
- **S-09** | Radford et al. | Robust Speech Recognition via Large-Scale Weak Supervision (Whisper) | ICML 2022 / OpenAI, 2022-12 | https://arxiv.org/abs/2212.04356 | T0 · 재현
- **S-15** | Roy et al. | PersonaPlex | ICASSP 2026, 2026-02 | https://arxiv.org/abs/2602.06053 | T0
- **S-16** | Gao et al. | Differentiable Reward Optimization for LLM based TTS system (DiffRO) | Interspeech 2025, 2025-07 | https://arxiv.org/abs/2507.05911 | T0
- **S-17** | Wang et al. | FlowTTS-GRPO | Interspeech 2026 (accepted per comments field), 2026-06 | https://arxiv.org/abs/2606.23190 | T0
- **S-18** | Mousavi et al. | Discrete Audio Tokens | TMLR 2025, 2025-06 | https://arxiv.org/abs/2506.10274 | T0
- **S-19** | Fang et al. | LLaMA-Omni | ICLR 2025, 2024-09 | https://arxiv.org/abs/2409.06666 | T0
- **S-20** | Arora et al. | On The Landscape of Spoken Language Models | TMLR 2025, 2025-04 | https://arxiv.org/abs/2504.08528 | T0
- **S-26** | Guo et al. | Recent Advances in Discrete Speech Tokens | IEEE TPAMI 2025, 2025-02 | https://arxiv.org/abs/2502.06490 | T0

### 8-2. Preprint

- **S-21** | KimiTeam | Kimi-Audio Technical Report | arXiv / Moonshot AI, 2025-04 | https://arxiv.org/abs/2504.18425 | T0 · 재현
- **S-22** | Zeng et al. | GLM-4-Voice | arXiv.org / THUDM, 2024-12 | https://arxiv.org/abs/2412.02612 | T0 · 재현
- **S-23** | Xie et al. | Mini-Omni | arXiv.org, 2024-08 | https://arxiv.org/abs/2408.16725 | T0 · 재현
- **S-24** | Hu et al. | Qwen3-TTS Technical Report | arXiv.org / Alibaba, 2026-01 | https://arxiv.org/abs/2601.15621 | T0 · 재현
- **S-25** | Défossez et al. | Moshi | arXiv.org / Kyutai, 2024-10 | https://arxiv.org/abs/2410.00037 | T0 · 재현
- **S-27** | Shao et al. | DeepSeekMath | arXiv.org / DeepSeek-AI, 2024-02 | https://arxiv.org/abs/2402.03300 | T0
- **S-28** | Kong et al. | Unified Audio Intelligence Without Regressing on Text Intelligence (Audex) | arXiv.org, 2026-07 | https://arxiv.org/abs/2607.05196 | T0 · 재현
- **S-29** | Zeghidour et al. | Streaming Sequence-to-Sequence Learning with Delayed Streams Modeling | arXiv.org / Kyutai, 2025-09 | https://arxiv.org/abs/2509.08753 | T0 · 재현
- **S-30** | Anastassiou et al. | Seed-TTS | arXiv.org / ByteDance, 2024-06 | https://arxiv.org/abs/2406.02430 | T0
- **S-31** | Du et al. | CosyVoice 2 | arXiv.org / Alibaba, 2024-12 | https://arxiv.org/abs/2412.10117 | T0
- **S-32** | Zhou et al. | VoxCPM | arXiv.org, 2025-09 | https://arxiv.org/abs/2509.24650 | T0 · 재현
- **S-33** | Sugiura et al. | Llama-Mimi | arXiv.org, 2025-09 | https://arxiv.org/abs/2509.14882 | T0 · 재현
- **S-34** | Xu et al. | Qwen2.5-Omni Technical Report | arXiv.org / Alibaba, 2025-03 | https://arxiv.org/abs/2503.20215 | T0
- **S-35** | Wang et al. | Full-Duplex Interaction in Spoken Dialogue Systems | arXiv preprint, 2026-04 | https://arxiv.org/abs/2604.21406 | T0 · 재현
- **S-36** | Salimi et al. | IHBench | arXiv.org, 2026-06 | https://arxiv.org/abs/2606.19595 | T0 · COI(창업자 공저)
- **S-37** | Wang et al. | AudioCodecBench | arXiv.org, 2025-09 | https://arxiv.org/abs/2509.02349 | T0
- **S-38** | Lu et al. | A Survey of Full-Duplex Spoken Dialogue Systems | arXiv preprint, 2026-06 | https://arxiv.org/abs/2606.19453 | T0
- **S-39** | Allbert et al. | Evaluating Speech-to-Text x LLM x Text-to-Speech Combinations for AI Interview Systems | arXiv.org, 2025-07 | https://arxiv.org/abs/2507.16835 | T0
- **S-40** | Liu et al. | Group Relative Policy Optimization for Text-to-Speech with Large Language Models | arXiv.org (submitted to ICASSP 2026), 2025-09 | https://arxiv.org/abs/2509.18798 | T0
- **S-41** | Gao et al. | Explore the Reinforcement Learning for the LLM based ASR and TTS system | arXiv.org, 2025-09 | https://arxiv.org/abs/2509.18569 | T0
- **S-42** | Peng et al. | VibeVoice Technical Report | arXiv.org / Microsoft, 2025-08 | https://arxiv.org/abs/2508.19205 | T0
- **S-43** | Tay et al. | Back to Basics | arXiv preprint, 2026-03 | https://arxiv.org/abs/2603.25727 | T0 · COI(창업자 공저)
- **S-51** | Ji et al. | WavChat | arXiv.org, 2024-11 | https://arxiv.org/abs/2411.13577 | T0

### 8-3. 기업 Research-grade (모델카드·연구 블로그)

- **S-10** | OpenAI | GPT-4o System Card | arXiv / OpenAI, 2024-10 | https://arxiv.org/abs/2410.21276 | T0
- **S-11** | Boson AI | Higgs Audio v2 model card (bosonai/higgs-audio-v2-generation-3B-base) | Hugging Face, 날짜 미기재 | https://huggingface.co/bosonai/higgs-audio-v2-generation-3B-base | T1 · 재현
- **S-12** | Boson AI | bosonai/higgs-audio-v2-tokenizer | Hugging Face, 날짜 미기재 | https://huggingface.co/bosonai/higgs-audio-v2-tokenizer | T1 · 재현
- **S-13** | Boson AI | bosonai/higgs-audio-v3-stt | Hugging Face, 2026-06 | https://huggingface.co/bosonai/higgs-audio-v3-stt | T1 · 재현
- **S-14** | Hugging Face | sesame/csm-1b | Hugging Face, 날짜 미기재 | https://huggingface.co/sesame/csm-1b | T1 · 재현
- **S-49** | Schalkwyk et al. | Crossing the uncanny valley of conversational voice | Sesame AI Blog, 2025-02 | https://www.sesame.com/blog/crossing-the-uncanny-valley-of-voice | T1





### 8-4. 기업 Engineering-grade (공식 개발 문서)

- **S-46** | Boson AI Docs | Welcome to Boson AI (Higgs API Overview) | Boson AI Docs, 날짜 미기재 | https://docs.boson.ai/overview | T2
- **S-47** | OpenAI Developer Docs | Realtime and audio (Getting started with the Realtime API) | OpenAI Developer Docs, 날짜 미기재 | https://developers.openai.com/api/docs/guides/realtime | T1
- **S-48** | Google AI for Developers | Live API capabilities guide | Google AI for Developers, 2026-09 | https://ai.google.dev/gemini-api/docs/live-api/capabilities | T1
- **S-50** | ElevenLabs Docs | Understanding latency | ElevenLabs Docs, 날짜 미기재 | https://elevenlabs.io/docs/eleven-api/concepts/latency | T1

### 8-5. 보조 자료 (벤더 발표·회사 소개)

- **S-44** | Boson AI Team | Boson AI Launches Higgs-Audio V2.5 Voice Model | Boson AI Blog, 2026-01 | https://www.boson.ai/blog/higgs-audio-v2.5 | T2
- **S-45** | Boson AI Team | Boson AI Launches Higgs Audio 3.0 Speech-to-Text Model | Boson AI Blog, 2026-03 | https://www.boson.ai/blog/higgs-audio-v3-stt | T2
- **S-52** | Boson AI Team | Introducing Higgs Audio — Advanced Audio Understanding and TTS | Boson AI Blog, 2025-04 | https://www.boson.ai/blog/higgs-audio | T2 · vendor_pitch
- **S-53** | Boson AI Team | Higgs TTS 3 | Boson AI Blog, 2026-06 | https://www.boson.ai/blog/higgs-audio-v3-tts | T2 · vendor_pitch
- **S-54** | Boson AI | About – Boson AI | Boson AI, 날짜 미기재 | https://www.boson.ai/about | T3 · 기술 깊이 부족
- **S-55** | Marko | Introducing ElevenLabs Conversational AI 2.0 | ElevenLabs Blog, 2025-05 | https://elevenlabs.io/blog/conversational-ai-2-0 | T3 · vendor_pitch · 기술 깊이 부족
- **S-56** | Boson AI Team | Higgs Realtime: cost-efficient, real-time speech-to-speech model | Boson AI Blog, 2026-08-04 | https://www.boson.ai/blog/higgs-realtime | T2
- **S-57** | Boson AI Team | Building voice AI that feels live: a hands-on guide to Higgs Realtime | Boson AI Blog, 2026-08-20 | https://www.boson.ai/blog/higgs-realtime-tutorial | T2

### 8-6. 코드·체크포인트·데이터셋

- Higgs TTS 2 (v2): https://huggingface.co/bosonai/higgs-audio-v2-generation-3B-base (현재 ID `bosonai/higgs-tts-2-3b-base`) [S-11]
- Higgs v2 토크나이저: https://huggingface.co/bosonai/higgs-audio-v2-tokenizer [S-12]
- Higgs STT 3: https://huggingface.co/bosonai/higgs-audio-v3-stt [S-13]
- Sesame CSM-1B: https://huggingface.co/sesame/csm-1b [S-14]
- Moshi: 논문 내 GitHub 링크 [S-25] · EmergentTTS-Eval 코드·데이터 [S-01]

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: scope.json의 primary 6개(Higgs Audio v2/v2.5/v3.0, Higgs RealTime, Boson AI), synonyms 7개, adjacent 10개
- 수집 연도: 2024~2026 (코덱·Whisper 등 seminal 참고문헌은 2022년 포함)
- 도구: arXiv API(paper-scout) + WebSearch + WebFetch
- 검증: tech-source-credibility v1.1 — 57건 유지, 0건 제외 (팩트체크 단계에서 S-56·S-57 Higgs Realtime 블로그 2건 추가 확인)
- 종합: tech-critical-synthesis v1.1 6단계
- 작성 단계 원문 재확인(2026-09-11): S-11 모델카드(AudioVerse·91%·FLOPs·벤치 수치, HF API의 라이선스 `other`·다운로드[최근 30일 기준]), S-12 비트레이트 2kbps, S-44 1B·FP16·언어 목록, S-45 2.07B·WER 세트, S-46 Feynman Flow 미언급, S-53 4B·111개 언어 평가셋, S-54 D2L·AWS 미기재, S-56·S-57 Higgs Realtime 지연 0.70초·언어 100+·4단계 학습 서술(2026-08 공개, 팩트체크 단계에서 신규 확인)

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 40 | 70.2% |
| Tier 1 | 8 | 14.0% |
| Tier 2 | 7 | 12.3% |
| Tier 3 | 2 | 3.5% |
| Reproducible | 23 | 40.4% |
| Peer-reviewed | 16 | 28.1% |
| 이해상충 플래그 (funded_by_subject) | 3 (S-01, S-36, S-43) | 5.3% |
| vendor_pitch 플래그 | 3 (S-52, S-53, S-55) | 5.3% |
| market_signal | 0 | 0% |

부분 면제: Higgs Realtime IRL은 팩트체크 단계에서 확인한 벤더 블로그(S-56·S-57)의 지연·언어 수치를 반영해 3으로 판정했다(파라미터·코드는 여전히 비공개). Higgs 아키텍처의 1차 출처는 Tier 1 모델카드이며, Tier 0 논문이 없다는 점을 §6에 명시했다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| ASR / STT | Automatic Speech Recognition / Speech-to-Text | 음성 인식 |
| TTS | Text-to-Speech | 음성 합성 |
| LLM | Large Language Model | 대규모 언어 모델 |
| FFN | Feed-Forward Network | 트랜스포머 레이어의 피드포워드 층 |
| DualFFN | Dual Feed-Forward Network | 텍스트·오디오 FFN을 나눈 Higgs v2 구조 |
| RVQ | Residual Vector Quantization | 잔차 벡터 양자화 |
| GRPO | Group Relative Policy Optimization | 그룹 상대 정책 최적화 |
| WER / CER | Word / Character Error Rate | 단어·문자 오류율 |
| SIM | Speaker Similarity | 화자 유사도 |
| TTFA | Time-to-First-Audio | 첫 오디오까지 체감 시간 |
| VAD | Voice Activity Detection | 음성 구간 검출 |
| RAG | Retrieval-Augmented Generation | 검색 증강 생성 |
| FLOPs | Floating-Point Operations | 부동소수점 연산량 |
| IRL | Implementation Readiness Level | 도입 준비도 (1~9) |
| HF | Hugging Face | 모델 공유 허브 |

### 9-4. 비교 매트릭스 평가 축 정의

| 축 | 정의 | 판정 규칙 |
|----|------|----------|
| 아키텍처 | 캐스케이드·반네이티브·네이티브·풀-듀플렉스 중 위치 | 공식 문서·논문 서술 기준 |
| 레이턴시 | 공개된 ms 수치와 측정 구간 | 구간이 다르면 순위를 매기지 않음 |
| 가격 | 공식 단가 | 수집 자료에 없으면 "공개 수치 없음" |
| 라이선스·가중치 | 가중치 공개 여부와 라이선스명 | HF 메타데이터·모델카드 기준 |
| 언어 커버리지 | 공식 문서의 지원 언어 수 | 모델·과제별로 분리 표기 |

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-09-11*

<!-- nav-start -->
---

← [이전 2026-08-28](<20260828-AI-기술리서치-claude-managed-agents-멀티채널-메신저-연동-아키텍처-vercel-chat>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-11](<20260911-AI-기술리서치-okf-agent-memory-persistent-memory>) →
<!-- nav-end -->
