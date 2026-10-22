# MOSS-Image-Base는 레이아웃을 모듈이 아니라 텍스트로 배웠다

*📅 2026-10-20*

---

> 7Bench 레이아웃 정합 mIoU_det 0.88로 차순위 0.44의 두 배다(저자 측정). 그런데 계산 병목인 5B DiT와 9B 텍스트 인코더 때문에 Mac mini M4 16GB에서 1024²·50스텝은 장당 약 20~31분으로 계산된다.

기준일 2026-10-20 · 분석 대상: MOSS-Image Technical Report(arXiv:2610.23374, 2026-10-16 v1), HF OpenMOSS-Team/MOSS-Image-Base(2026-10-11 공개) · 정독 출처 14건 · 리포트 유형: 기술 분석(모델)

## 1. 요약

MOSS-Image-Base는 MOSI.AI(MOSI Intelligence·SII·Fudan·SJTU)가 Apache-2.0으로 공개한 텍스트-이미지(T2I) 모델이다 [S-01][S-02]. 약 5B 파라미터의 단일 스트림 DiT(diffusion transformer, 잠재 패치를 토큰으로 다루는 확산 트랜스포머)를 처음부터 사전학습했고, 동결된 Qwen3.5-9B를 텍스트 인코더로, FLUX.2 VAE를 잠재 공간으로 쓴다 [S-01 p.14]. 선행 모델이 레이아웃용 grounding 모듈을 붙인 것과 달리, bbox JSON을 일반 프롬프트와 같은 텍스트 경로로 학습했다 [S-01 p.3][S-04]. 저자 측정으로 긴 글자 렌더링 벤치 LLTB Mean-6은 96.3으로 오픈웨이트 1위이고 7Bench mIoU_det는 0.8786이다 [S-01 Table 4·19]. 다만 품질 수치는 전부 저자 측정이고 공식 런타임은 CUDA를 전제한다 [S-02][S-03].

### 핵심 발견

1. **레이아웃 제어에 새 모듈이 없다.** JSON 레이아웃은 Qwen 채팅 템플릿을 거쳐 일반 텍스트처럼 인코딩되고 같은 42개 블록을 통과한다 [S-01 p.3][S-04 L314–336]. 저자 측정 7Bench mIoU_det는 0.8786으로 Ideogram 4.0(0.4449)의 약 2배다 [S-01 Table 19].
2. **추론 기본값은 리포트가 아니라 모델 카드·코드에 있다.** 50스텝·CFG 3·shift 5·22번 블록 skip이다 [S-02][S-04 L339–344].
3. **메모리의 대부분은 DiT가 아니라 텍스트 인코더다.** BF16 기준 DiT 10.16 GB, 인코더 16.79 GB, VAE 0.25 GB다 [S-06][S-08]. 그래서 16GB Mac은 BF16 전체를 동시에 올릴 수 없다 [S-50].
4. **계산 병목이라 양자화는 메모리만 줄인다.** M4 Pro에서 GPU 효율 약 75%가 측정됐고 양자화판이 bf16보다 느렸다 [S-57][S-49].
5. **Mac mini M4 16GB는 순수 MLX 단계별 로드 경로에서 실행 가능할 것으로 본다** [추론]. 측정 피크 7.4~9.3 GB가 16GB의 Metal wired 한도 약 10.88 GB 안에 든다 [S-49][S-50]. 다만 1024²·50스텝은 장당 약 20~31분 [계산]이고, M4 16GB 실측은 아직 없다.

표 1. 핵심 수치

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| DiT 구성 | 42블록, dim 3072, 24헤드×128, FFN 8192, 약 5.05B | config·코드 [S-04], 리포트 표기 "5B" [S-01 p.14] |
| 파일 크기(BF16) | DiT 10.16 · 인코더 16.79 · VAE 0.25 GB | [S-06][S-08] |
| 레이아웃 정합 | 7Bench mIoU_det 0.8786, Layout AUC 0.7031 | 224쌍·576객체, 저자 측정 [S-01 Table 19] |
| 긴 글자 렌더링 | LLTB Mean-6 96.3 (GPT Image 2 99.0) | 240과제, 저자 측정 [S-01 Table 4] |
| Mac 실측 예 | M4 Pro 1024²·50스텝·CFG 3 = 922 s | SFT, PyTorch MPS, 커뮤니티 측정 [S-57] |

## 2. 서론: 문제 정의와 이 리포트의 범위

오픈웨이트 T2I는 포스터·인포그래픽·UI처럼 긴 글자와 정해진 배치가 필요한 이미지에 약했다 [S-01 p.2]. 병목은 두 곳이다. 렌더링 쪽에서는 텍스트 인코더가 긴 문장을 손실 없이 넘겨야 한다. 그런데 명세 쪽에서는 사용자의 짧은 요청에 배치 정보가 없다. 그래서 MOSS-Image는 렌더링을 5B DiT에, 명세를 GPT-6 기반 Layout PE(prompt enhancer, 짧은 요청을 상세 명세로 확장하는 에이전트)에 맡긴다 [S-01 p.2–3].

리포트가 밝힌 기여는 네 가지다 [S-01 p.2–3][발표].

1. 5B 단일 스트림 DiT를 공개 데이터 약 3.2B장으로 처음부터 사전학습한 레시피
2. 자연어와 구조화 레이아웃이 하나의 텍스트 조건 경로를 공유하는 학습
3. 검색으로 지식을 보강해 8필드 JSON을 내는 Layout PE
4. 긴 글자 벤치 LLTB와 사람 평가 RLA

이 리포트는 이 기여를 여섯 질문으로 검토한다. 계산 흐름, 선행 모델과의 차이, 레이아웃 JSON의 동작, 양자화 변형의 메모리·품질, Mac mini M4 16GB 실행 경로와 장당 시간, 평가 조건이다.

주장 등급([발표]·[제3자]·[해석]·[추론]·[계산])의 정의는 부록 D에 둔다.

## 3. 배경과 선행 기술

### 3.1 정의

기술 리포트는 MOSS-Image를 "5B 단일 스트림 DiT 렌더러와 Layout PE를 결합한 T2I 시스템"으로 정의한다 [S-01 p.2–3]. 코드상 실체는 이미지·텍스트 토큰을 이어 붙여 같은 가중치 블록 42개에 통과시키는 velocity 예측기다 [S-04 L189–261]. 공통점은 단일 스트림 joint attention, 동결 LLM 인코더, 텍스트로 직렬화한 레이아웃이다.

### 3.2 스택 위치

표 3. 계층별 기존 방식과 MOSS-Image 방식

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 텍스트 인코더 | CLIP-G·CLIP-L·T5-XXL 세 개(SD3) | 동결 Qwen3.5-9B 최종층 하나 | [S-12 Fig.2][S-01 p.14] |
| 백본 | MMDiT, 모달리티별 가중치 두 벌 | 단일 스트림, 가중치 공유 | [S-12 §4][S-04 L252] |
| 레이아웃 조건 | grounding 토큰 모듈(GLIGEN) | JSON 텍스트, 같은 경로 | [S-16][S-01 p.5] |
| VAE | FLUX.2 VAE 표준 decoder | 같은 인코더 + small decoder(디코딩 약 1.4배 빠름) | [S-26][S-04] |
| 샘플러 | 해상도 의존 shift(1024²에서 3.0) | shift 5 고정, 동적 shift 끔 | [S-12 §5.3.2][S-04] |

### 3.3 접근 유형

분류 기준은 "레이아웃·글자 제어 신호를 어디에 넣는가"다.

표 4. 레이아웃 제어 접근 유형

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 보조 모듈형 | 동결 모델 옆에 조건 인코더·어텐션 층을 추가 학습 | ControlNet, GLIGEN, InstanceDiffusion | [S-17][S-16][S-39] |
| 구조화 캡션형 | 배치·속성을 캡션 필드로 학습 데이터에 넣음 | FIBO, MOSS-Image | [S-37][S-01] |
| 학습 없는 에이전트형 | 기존 생성기 앞에서 LLM이 프롬프트를 고침 | Qwen-Image-Agent | [S-38] |

보조 모듈형은 조건마다 모듈을 학습해야 한다. 게다가 공간 정렬만으로는 긴 글자 렌더링이 따라오지 않는다 [S-16][S-01 p.34]. 반면 에이전트형은 학습이 필요 없지만 생성기가 구조를 배운 적이 없어 자연어로만 소통한다 [S-01 p.35]. 그래서 MOSS는 구조화 캡션형에 명시적 bbox 좌표를 더하는 쪽을 택했다 [S-01 p.34].

## 4. 아키텍처와 작동 원리

그림 1. 프롬프트 한 건의 처리 흐름 (작성팀 작성, 구성요소 출처 [S-01 Fig.2][S-04])

```text
요청 ─(선택) Layout PE(GPT-6)→ JSON 명세
   └→ Qwen 채팅 템플릿(enable_thinking, ≤4,096 토큰)
      └→ Qwen3.5-9B(동결) 최종층 4096차원
         └→ Linear 4096→3072 + 텍스트 블록 2개
노이즈 잠재 (128, H/16, W/16) fp32 ─→ Linear 128→3072
   [텍스트 토큰 ; 이미지 토큰] ─→ 단일 스트림 블록 ×42 ─→ velocity
   └→ Euler 50스텝(shift 5, CFG 3, negative 분기 22번 skip)
      └→ BN 역정규화 → 32ch×2×2 unpack → FLUX.2 small decoder → 이미지
```


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261020/20261020_tech-research_architecture_01.webp" alt="그림 2. MOSS-Image 시스템 개요와 단일 스트림 DiT 블록 내부 (원문 Figure 2, p.4)" /><br />
<figcaption><p><sub>▲ 그림 2. MOSS-Image 시스템 개요와 단일 스트림 DiT 블록 내부 (원문 Figure 2, p.4) · 출처: <a href="https://arxiv.org/abs/2610.23374">MOSS-Image Technical Report</a></sub></p></figcaption>
</figure>

### 4.1 텍스트 인코더

프롬프트는 패딩 없이 한 건씩 Qwen 채팅 템플릿으로 감싸 인코딩한다. 코드 주석상 Qwen GDN의 패딩 효과를 피하려는 선택이다 [S-04 L321–329][발표]. Qwen3.5-9B는 32개 레이어 중 24개가 linear attention(Gated DeltaNet), 8개가 full attention인 하이브리드다 [S-04][S-25]. MOSS는 최종층 hidden state만 쓴다 [S-01 p.14]. 구현은 단순해지지만 16.79 GB 인코더를 매번 끝까지 돌려야 한다 [S-06][추론].

### 4.2 단일 스트림 DiT 블록

블록 하나는 RMSNorm → 공유 modulation의 scale·shift → QK-RMSNorm과 4D RoPE를 단 joint self-attention → gate → SiTU-GLU FFN → gate 순서다 [S-01 Fig.2]. 시간 조건은 Linear(3072→6×3072) 하나가 만들고 42개 블록이 공유한다 [S-04 L204–205]. DiT 원 논문의 adaLN은 블록마다 modulation을 두었다 [S-15]. 블록마다 두었다면 56.6M × 42 ≈ 2.38B가 필요했을 파라미터를 56.6M 하나로 줄인 셈이다 [계산].

### 4.3 잠재 공간과 토큰 수

FLUX.2 VAE 잠재(32채널, 1/8)를 2×2로 묶은 128값이 토큰 하나다 [S-01 p.14][S-04]. 그래서 이미지 토큰은 (H/16)(W/16)개로, 512²는 1,024개, 1024²는 4,096개다. 1024²에 약 30토큰 프롬프트를 주면 시퀀스는 약 4,126토큰이 되고 [S-57], 이것이 42블록을 스텝마다 두 번 지난다 [S-02].

### 4.4 공개 범위

표 5. 구성요소별 공개 범위

| 항목 | 공개 여부 | 출처 |
|---|---|---|
| 가중치(Base·SFT), 추론 코드 | 공개, Apache-2.0 | [S-02][S-06] |
| 사전학습 레시피·데이터 구성·옵티마이저 | 공개 | [S-01 §3, App. A–E] |
| SFT·RL·증류 단계 | 리포트 미기재 | [S-01] |
| 학습 GPU 종류·GPU 시간·추론 지연 | 미기재 (512 devices만 기재) | [S-01 p.15] |
| LLTB·RLA 평가 데이터·스크립트 | 미공개(이슈 #13) | [S-03] |
| 메모리 모드별 VRAM 수치 | 미기재 | [S-03 README] |

## 5. 핵심 기술과 설계 결정

표 6. 설계 결정별 효과와 대가 (출처: [S-01][S-04][S-05], 작성팀 정리)

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| 레이아웃을 JSON 텍스트로 학습 | bbox JSON을 채팅 템플릿으로 토큰화, 필드 dropout·순서 섞기 | 7Bench mIoU_det 0.8786 | 실험 기능, 사용 난이도 높음 | [S-01 p.19–20][S-05 L55–97] |
| 좌표계 혼합 학습 | 정규화[0,1000]·절대 픽셀·중심 원점 픽셀을 0.4/0.3/0.3 | 미학습 해상도에서 크기 유지(정성) | 정량 비교 없음 | [S-01 p.19, p.34] |
| annotate rather than filter | 품질 필터 대신 결함을 캡션에 기술 | 필터 시 OneIG text 0.5243→0.1180 하락 회피 | 소형 모델 실험 | [S-01 Table 10] |
| negative 분기 layer skip | 빈 프롬프트 forward에서 22번 블록 제거 | 추가 forward 없이 skip guidance | 22번 선택은 경험적 권장 | [S-04 L348–350][S-05 L15] |
| shift 5 고정 | σ=s·v/(1+(s−1)v), 동적 shift 끔 | 50스텝 중 42스텝을 σ>0.5에 배치 | 해상도 적응 없음 | [S-04 L267–287] |
| Muon–AdamW 혼합 | 2D 행렬은 Muon, 나머지 AdamW | 1B에서 목표 loss까지 step 1.40~1.50배 절감 | 런 1개씩 비교 | [S-01 App. E] |

### 5.1 레이아웃 JSON: 별도 경로 없이 학습시키는 방법

MOSS는 레이아웃 인코더나 특수 토큰을 만들지 않았다. 일부 고품질 이미지에 구조화 주석을 달고, 문자열로 직렬화해 캡션 자리에 넣었다 [S-01 p.6, p.19–20]. 모델 카드의 추론 형식은 `summary.caption`과 `items` 배열, `bbox_format: "yxyx"`, `bbox_coord_space: "abs_centralized"`다 [S-02]. `yxyx`는 `[y_min, x_min, y_max, x_max]`이고, `abs_centralized`는 캔버스 중심을 원점으로 둔 절대 픽셀 좌표다 [S-05 L88–89].

예를 들어 USERGUIDE 예시 텍스트 박스 `[-416, -384, -288, 384]`를 1024² 좌상단 좌표로 바꾸면 y 96~224, x 128~896이다 [S-05][계산]. 상단 가로 768px·세로 128px 띠에 제목을 놓으라는 뜻이다. 학습 때 summary는 확률 0.1로 지우고 items는 0.5로 섞어, 모델이 필드 순서에 기대지 않게 했다 [S-01 Table 12][발표]. 그런데 리포트의 Layout PE는 정규화 [0,1000] 좌상단 좌표를 내므로, Base에 넣을 때 좌표 변환 여부를 확인해야 한다 [S-01 p.24][추론].


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261020/20261020_tech-research_key_content_01.webp" alt="그림 3. 레이아웃 학습 스키마 scene/element와 summary/items 예시 (원문 Figure 6, p.20)" /><br />
<figcaption><p><sub>▲ 그림 3. 레이아웃 학습 스키마 scene/element와 summary/items 예시 (원문 Figure 6, p.20) · 출처: <a href="https://arxiv.org/abs/2610.23374">MOSS-Image Technical Report</a></sub></p></figcaption>
</figure>

### 5.2 guidance: CFG와 layer skip을 한 항에 합치기

직관은 약한 예측에서 멀어지는 쪽으로 밀면 이미지가 선명해진다는 것이다. CFG는 조건 없는 예측을, STG는 레이어 하나를 건너뛴 예측을 약한 예측으로 쓴다 [S-04][S-18 §4.3]. 그래서 MOSS는 둘을 겹쳐, 빈 프롬프트 forward에서 22번 블록을 건너뛴 결과를 uncond 자리에 넣는다 [S-04 L416–418].

```text
pred = u_skip + w · (c − u_skip)
```

c는 조건 예측, u_skip은 빈 프롬프트에 22번 블록을 뺀 예측, w는 guidance scale(기본 3.0)이다 [S-04 L418]. w=1이면 pred=c가 되어 forward가 1회로 줄고, w=0이면 약한 예측만 남는다 [S-04 L391]. 블록 제거는 잔차 입력을 그대로 넘기는 연산이라 STG-R과 같다 [S-18 Eq.18][S-04 L253–255]. 계산량은 스텝당 forward 2회로 일반 CFG와 같고, Diffusers식 SLG의 세 번째 forward가 없다 [S-02][S-04 L19]. 다만 근거가 얇다. 22번 블록을 고른 이유는 "22·24·26번 레이어 모두 도움"이라는 경험적 권장뿐이다 [S-05 L15][발표].

### 5.3 shift 5: 스텝을 고잡음 구간에 몰기

스케줄러는 균등 격자 v를 `σ = s·v/(1+(s−1)v)`로 휜다 [S-04 L278]. SD3의 해상도 shift 식과 같은 꼴이며 SD3는 1024²에서 α=3.0을 썼다 [S-12 Eq.23, §5.3.2]. MOSS는 해상도와 무관하게 5.0을 쓴다 [S-04]. 50스텝으로 재현하면 42스텝이 σ>0.5여서, 구도를 정하는 고잡음 단계에 계산을 몰아준다 [계산]. M4 Pro 스텝 스윕에서 50스텝 대비 평균 픽셀 차는 10스텝 25.1, 30스텝 9.7이었고, 글자는 10스텝부터 정상이었다 [S-57][제3자].

### 5.4 메모리 예산 [계산]

16GB Mac에서 모든 판단은 메모리 예산에서 시작한다. 그래서 정밀도별로 동시 상주와 단계별 로드(인코더 실행 → 해제 → DiT 실행)를 나눠 계산한다.

```text
[계산] 동시 상주 = DiT + 텍스트 인코더 + VAE
  BF16 : 10.16 + 16.79 + 0.25 = 27.20 GB          (입력 [S-08][S-06])
  8-bit: 5.41 (int8) + 9.75 (int8) + 0.25 = 15.41 GB (입력 [S-08])
  4-bit: 3.46 (GGUF Q4_K_S) + 5.68 (GGUF Q4_K_M) + 0.25 = 9.39 GB (입력 [S-51][S-09])
[계산] 단계별 로드 피크 ≈ max(인코더, DiT) + 활성값
  BF16 : max(16.79, 10.16) = 16.79 GB
  8-bit: max(9.75, 5.41)  = 9.75 GB
  비교 기준: 16GB Mac의 Metal wired 한도 ≈ 10.88 GB [S-50]
가정: 파일 크기 ≈ 상주 가중치. 활성값·프레임워크 오버헤드는 실측 피크로 대조한다.
```

BF16은 단계별로 나눠도 인코더 단계가 한도를 넘는다. 실측 피크도 순수 MLX bf16 16.6 GB, PyTorch MPS 단계별 27.4 GB였다 [S-49][S-57]. 8-bit는 단계별 로드일 때만 한도 안에 들고, 실측 피크 9.3 GB로 여유는 약 1.6 GB다 [S-49][계산]. 그래서 인코더를 6bit로 줄인 compact tier(피크 7.4 GB)가 16GB의 현실적 기본값이다 [S-49]. 4-bit 인코더는 코사인 유사도 최소 0.642로 기각된 사례가 있다 [S-50].

## 6. 기술적 차별점: 선행 기술 대비

표 7. 선행 기술 대비 차별점 (출처: 각 행 근거, 작성팀 정리)

| 차별점 | 선행 기술 방식 | 이 기술의 방식 | 효과(수치) | 대가·조건 | 근거 |
|---|---|---|---|---|---|
| 레이아웃 조건 | GLIGEN의 gated self-attention grounding 모듈 | JSON 텍스트를 같은 경로로 학습 | 7Bench mIoU_det 0.8786 vs Ideogram 4.0 0.4449 | 저자 측정, 실험 기능 | [S-16][S-01 Table 19] |
| 백본 가중치 | MMDiT 모달리티별 두 벌 | 단일 스트림 공유 + 공유 modulation | 5B로 LLTB 오픈웨이트 1위 | 단일·이중 직접 비교 없음 | [S-12 §4][S-01 Table 4] |
| 텍스트 인코더 | CLIP+T5 세 개, 또는 Qwen2.5-VL(Qwen-Image) | Qwen3.5-9B 최종층 하나 | 긴 프롬프트 최대 4,096토큰 | 인코더 16.79 GB > DiT | [S-12][S-32][S-04] |
| guidance | CFG(2 forward) 또는 SLG(3 forward) | uncond에 layer skip, 2 forward | SLG 계열 효과를 추가 forward 없이 | 층 선택 근거 경험적 | [S-18][S-04 L348–350] |
| 데이터 정책 | 품질 필터로 제거 | 결함을 캡션에 기술하고 유지 | OneIG text 0.5243 유지(필터 시 0.1180) | 소형 모델·256px 실험 | [S-01 Table 10] |

### 6.1 레이아웃: 모듈 대신 데이터 설계

GLIGEN은 동결 모델에 gated self-attention 레이어를 끼워 bbox를 grounding 토큰으로 넣는다 [S-16]. 그래서 조건 형식이 바뀌면 그 레이어를 다시 학습해야 한다. MOSS는 레이아웃을 학습 데이터의 일부로 만들어, 자연어와 구조 입력을 한 프롬프트에 섞을 수 있다 [S-01 p.5][S-05 L93]. 회자되는 주장은 "레이아웃 제어 1위"다. 그런데 측정은 저자가 했고, Ideogram 4의 자체 보고 mIoU 약 0.69와 저자 측정 0.2433이 크게 엇갈린다 [S-01 p.28–29]. 판정하면 새 메커니즘이 아니라, FIBO의 구조화 캡션에 명시적 좌표를 더한 조합이다 [S-37][해석].

### 6.2 백본: 단일 스트림은 추세의 연장

SD3의 MMDiT는 텍스트·이미지 가중치를 따로 두고 attention에서만 합친다 [S-12 §4]. MOSS는 가중치를 공유하고 텍스트 앞단에 전용 블록 2개만 둔다 [S-04 L113–123]. 이 방향은 Z-Image(6B)와 ERNIE-Image(8B)가 먼저 갔으므로 판정은 추세 연장이다 [S-31][S-33][해석]. MOSS의 LLTB 96.3은 Z-Image Base 40.8, ERNIE Image 55.7보다 높다 [S-01 Table 4]. 그러나 저자도 이 차이의 원인을 분리하지 않았으므로, 단일 스트림의 기여로 읽으면 안 된다 [S-01 p.8][추론].

### 6.3 guidance: 기존 기법의 비용 절감형 조합

SLG는 보통 조건 예측끼리 차이를 내므로 forward가 하나 더 든다 [S-04 L352–355]. MOSS는 약한 예측을 CFG의 uncond 자리로 옮겨 forward를 2회로 묶는다 [S-04 L348–350]. 판정은 조합이다. 이미지 모델에서 효과를 잰 정량 비교는 제시되지 않았다 [S-05][S-18].

### 6.4 선택 가이드

표 8. 상황별 권장 접근

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 포스터·인포그래픽처럼 글자가 길다 | MOSS-Image(+PE) | LLTB 96.3, 오픈웨이트 1위 | [S-01 Table 4] |
| 정확한 박스 배치가 필요하다 | MOSS 레이아웃 JSON | 7Bench Acc@0.9 0.4650, 타 모델 ≤0.0015 | [S-01 Table 20] |
| 가장 긴 중국어 문단 | 상용 모델 비교 후 선택 | ZH-L 92.4로 GPT Image 2 98.2보다 낮음 | [S-01 Table 4] |
| 16GB Mac에서 빠른 반복 | 증류 4~8스텝 + 512² | 1024²·50스텝은 장당 20분 이상 [계산] | [S-53][S-49] |

## 7. 평가와 성능 주장 검증

표 9. 평가 설계 (출처: [S-01 App. G–H])

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| LLTB 240과제 | OCR coverage %, 높을수록 좋음 | 상용 4 + 오픈 8 | 과제당 4장 전부, PE 없음 | Qwen2.5-VL-7B OCR | 저자 | [S-01 p.24–26] |
| 7Bench 224쌍·576객체 | mIoU_det·AUC, 높을수록 좋음 | 상용 4 + Ideogram 4 | 과제당 1장 | OWL-ViT 검출 IoU | 저자 | [S-01 Table 19] |
| RLA 61과제 | Bradley–Terry Elo, 높을수록 좋음 | 시스템 9종 | 고정 seed, 선별 없음, 약 1MP | 블라인드 쌍비교 | 사람 평가자(인원 미기재) | [S-01 p.26–27] |
| GPT-6 rubric 61과제 | 0~100, 높을수록 좋음 | RLA와 같은 그룹 | 실패 이미지도 분모 포함 | GPT-6 판정 | 자동(플래너와 같은 모델) | [S-01 App. H] |

### 7.1 축별 결과(저자 측정)

글자 렌더링에서 MOSS는 오픈웨이트 2위 Qwen Image 2512(64.9)를 31.4%p 앞서지만 GPT Image 2(99.0)와 Nano Banana Pro(96.6)에는 뒤진다 [S-01 Table 4][발표]. 포화된 LongTextBench에서는 10개 중 5위(97.63)다 [S-01 Table 18]. 사람 평가 Elo는 GPT Image 2 1844, MOSS+PE 1699로 2위다 [S-01 Fig.4c]. 프롬프트 전략은 지표에 따라 순위가 바뀐다. Elo에서는 JSON 레이아웃이 1위지만 GPT-6 rubric에서는 확장 프롬프트보다 0.52점 낮다 [S-01 p.9, Table 21].

### 7.2 해석의 한계

RLA의 task-pair 커버리지는 19.6~38.6%로 얇고, 신뢰구간은 과제·평가자 상관을 보정하지 않았다 [S-01 p.27]. rubric은 플래너와 같은 GPT-6가 채점한다 [S-01 p.30]. 따라서 이 수치는 벤더 자체 평가이고 조사 범위에서 독립 재현은 찾지 못했다. LLTB·RLA 데이터 공개 요청 이슈도 열려 있다 [S-03].

### 7.3 제3자 측정(런타임·충실도)

런타임과 포팅 충실도는 제3자가 측정했다(전체 기록은 부록 E 표 10). 대표값은 M4 Pro 64GB PyTorch MPS 1024²·50스텝 922 s [S-57], M4 Pro 48GB 순수 MLX 8bit 약 12.5분 [S-49], M1 16GB 512²·4스텝 종단 406 s [S-50]다.

felix-ab 포트는 공식 PyTorch fp32 대비 종단 PSNR 69.7 dB, 8bit tier는 14장 평가에서 OCR 결과가 모두 같았다 [S-49][제3자]. mflux PR의 "Fidelity"는 지표 이름이 없다 [S-58][해석].

## 8. 양자화 생태계와 Mac mini M4 16GB 실행 가능성

### 8.1 양자화·증류 변형

공개 열흘 안에 변형이 쏟아졌다. 그런데 무엇을 검증했는지는 변형마다 크게 다르다(부록 F의 표 11). Comfy-Org의 int8·w4a8 재패키지는 품질·속도 측정이 없다 [S-08]. GGUF는 Base Q4_K_S-v2 하나만 RTX 3070에서 스모크 테스트했다 [S-51]. 생성 품질을 수치로 보인 변형은 OCR·PSNR을 잰 순수 MLX 포트뿐이고 MLX 8bit 인코더는 임베딩 코사인만 보였다 [S-49][S-50].

증류판의 원리는 DMD(distribution matching distillation, 교사·학생 출력 분포 차이를 줄이는 증류)다 [S-19]. lodestones판은 data-space DMD로 50스텝×CFG를 8회 평가로 줄였다 [S-21][S-53]. 단, LoRA를 병합해 bf16으로 캐스팅하면 증류 효과가 대부분 사라진다고 경고한다 [S-53][발표]. 미병합 LoRA의 추가 연산은 원 선형 레이어 대비 약 6%다 [계산: rank 128, q 8.3%·ffn_up_gate 5.0%·ffn_down 5.7%].

### 8.2 Apple Silicon 런타임 경로

표 12. 2026-10-20 기준 Apple Silicon 경로

| 경로 | 상태 | 16GB 메모리 적합성 | 측정 | 근거 |
|---|---|---|---|---|
| diffusers MPS(공식) | float64 오류로 첫 스텝 실패, PR #7 open | 단계별 피크 27.4 GB, 부적합 | M4 Pro 922 s | [S-04 L236–237][S-57] |
| MLX 인코더 + MPS DiT | 커뮤니티 카드 | 인코더 피크 약 10 GB | M1 16GB 512²·4스텝 406 s | [S-50] |
| ComfyUI + GGUF | 본체 병합(#17095), GGUF는 브리지 노드 | 4-bit 9.39 GB [계산] | M5 Max bf16 DiT 242 s, GGUF·16GB 측정 없음 | [S-07][S-51][S-10][S-57] |
| mflux PR #895 | open, 미병합 | 인코더 bf16 16.79 GB, 부적합 | M3 Max 13.9 s/step | [S-58] |
| 순수 MLX(felix-ab) | 독립 저장소 | compact 피크 7.4 GB | M4 Pro 약 12.5분 | [S-49] |
| MLX INT4 + DMD(LocalMuseAI) | 커뮤니티 카드 | 3.0 + 4.47 + 0.59 = 8.06 GB [계산] | 측정 없음 | [S-55] |
| stable-diffusion.cpp(Metal) | MOSS 문서 있음 | 인코더 GGUF Q4_K_M 5.68 GB | Mac 측정 없음 | [S-09] |

공식 경로는 Mac에서 바로 실패한다. 시간 사인파를 float64로 계산하는데 MPS가 float64를 지원하지 않기 때문이다 [S-04 L236–237][S-57]. 그래서 16GB Mac에서 쓸 만한 경로는 인코더까지 MLX로 옮겨 단계별로 로드하는 경로로 좁혀진다 [추론].

### 8.3 장당 시간 추정 [계산]

측정은 M4 Pro뿐이고 목표 기기는 GPU 10코어 M4다 [S-30]. 이 모델은 계산 병목이므로 대역폭 비(2.28배)보다 GPU 코어 수 비로 환산한다 [S-57][추론]. 측정 기기 GPU가 16코어인지 20코어인지 출처에 없어 두 값을 범위로 쓴다 [S-30].

```text
[계산] M4 스텝 시간 = M4 Pro 실측 s/step × (M4 Pro GPU 코어 / 10)
  MLX 8bit 기준 : 15.0 × (16~20)/10 = 24.0 ~ 30.0 s/step   (입력 [S-49], 750 s ÷ 50)
  PyTorch MPS   : 18.4 × (16~20)/10 = 29.4 ~ 36.8 s/step   (입력 [S-57])
[계산] 1024², 50스텝, CFG 3 = 24.0~36.8 × 50 = 1,200 ~ 1,840 s ≈ 20 ~ 31분
[계산] 512² 비율: 블록 시간 200 ms 중 선형·기타 170 ms × (1,054/4,126 = 0.255)
       + attention 30 ms × 0.255² = 43.4 + 2.0 ≈ 45 ms → 0.23
       작은 행렬의 효율 저하를 가정해 0.23 ~ 0.35로 둔다   (입력 [S-57] 프로파일)
  512², 50스텝, CFG 3 = 24.0~36.8 × 0.23~0.35 × 50 = 276 ~ 644 s ≈ 5 ~ 11분
[계산] 8스텝 증류, CFG 1(스텝당 forward 1회 → 절반)
  1024²: 12.0 ~ 18.4 s/step × 8 = 96 ~ 147 s
  512² : 2.8 ~ 6.4 s/step × 8 = 22 ~ 52 s
가정: 클럭·효율 동일, 스왑 없음, 인코딩·모델 로드·VAE 디코드 제외.
```

표 13. Mac mini M4 16GB 장당 시간 추정 (모두 [계산], 측정값 아님)

| 조건 | 1024² | 512² | 비고 |
|---|---|---|---|
| 50스텝, CFG 3(기본) | 약 20~31분 | 약 5~11분 | MLX 8bit~PyTorch MPS 범위 |
| 8스텝 DMD, CFG 1 | 약 1.6~2.5분 | 약 0.4~0.9분 | 고정 비용 별도 |
| 고정 비용 | 인코딩 약 17 s 이상 + 로드 | 같음 | M1 16GB MLX 인코딩 실측 [S-50] |

위험이 하나 있다. M1 16GB의 512²·4스텝 종단 실측은 406 s였는데 [S-50], 연산만 보면 1분 안팎이어야 한다. 그래서 16GB에서는 로드·메모리 전환이 연산보다 클 수 있고, 증류 경로의 실제 시간은 표 13 하한의 몇 배일 수 있다 [추론].

### 8.4 판정

Mac mini M4 16GB에서 MOSS-Image-Base는 조건부로 실행할 수 있다 [추론]. 메모리는 인코더를 8bit 이하로 줄이고 단계별로 로드할 때만 한도 안에 든다 [S-49][S-50]. 기본 설정 1024²는 장당 20분을 넘으므로 대화형 반복보다 야간 배치에 맞다 [계산]. 빠른 반복용 증류 경로는 순수 MLX INT4 판(측정 없음)과 MLX 인코더 + PyTorch DiT 혼합판(M1 16GB 512²·4스텝 406 s)뿐이다 [S-55][S-50].

## 9. 구현·재현과 운영 고려사항

공개 자산은 Base·SFT 가중치(각 약 27 GB), diffusers custom pipeline, Gradio 데모·ComfyUI 노드다 [S-02][S-03]. 공식 의존성은 PyTorch 2.9·diffusers 0.38 이상과 NVIDIA CUDA다 [S-02]. 다만 이 리포트는 직접 재현을 하지 않았다(--repro 미지정). 그래서 아래 절차는 공개 측정에서 끌어낸 시험 순서다.

Mac mini M4 16GB에서 처음 돌려 볼 때는 다음 순서를 따른다 [추론].

1. 디스크 여유를 40 GB 이상 확보한다 [S-57].
2. 순수 MLX 포트의 compact tier로 512²·50스텝을 1장 생성한다 [S-49].
3. 생성 중 메모리 압력과 스왑을 기록해, 피크 7.4 GB가 16GB에서 유지되는지 본다 [S-49].
4. 정상이면 768², 1024² 순서로 올리며 장당 총 시간, 단계별 시간, OCR 글자 일치율을 기록한다. 양자화가 가장 먼저 깨뜨리는 것이 다줄 글자 순서이기 때문이다 [S-49].

## 10. 한계와 미해결 문제

### 10.1 근거의 한계

품질 수치는 모두 저자 측정이다 [S-01]. 사전학습 단계 수도 원문 안에서 엇갈린다. 본문은 3단계·최종 310K step EMA, PDF 표 1은 4단계·Stage 3 370K step이다 [S-01 p.6, p.14]. 리포트의 "CFG 3"은 초기 소형 모델 실험의 최적값일 뿐이고 추론 기본값은 모델 카드에서 왔다 [S-01 p.17][S-02]. Mac 시간 근거는 단일 시드 커뮤니티 측정이다 [S-57][S-49].

### 10.2 기술 자체의 한계

백본은 참조 이미지 조건과 편집을 지원하지 않고, Layout PE는 GPT-6의 사실 오류를 명세에 그대로 옮길 수 있다 [S-01 §8]. 학습 캡션이 주로 영어라 가장 긴 중국어에서 recall이 낮다 [S-01 p.8, p.16]. 공식 증류판은 아직 없다 [S-05 L187]. 텍스트 인코더가 DiT보다 커서 소형 기기에서는 인코더 양자화 품질이 병목이 된다 [S-50].

### 10.3 미해결 질문

1. Mac mini M4 16GB에서 compact tier의 실제 피크·스왑과 로드 비용은 얼마인가.
2. negative 분기 22번 skip은 이미지 모델에서 정량적으로 얼마나 기여하는가.
3. LLTB·RLA를 제3자가 재현해도 순위가 유지되는가.

## 11. 결론과 시사점

MOSS-Image-Base는 데이터·직렬화 설계로 레이아웃과 긴 글자 성능을 끌어올린 조합형 모델이다 [해석]. 단일 스트림과 LLM 인코더는 Z-Image·Qwen-Image의 추세를 잇고, 구조화 캡션은 FIBO를 잇는다 [S-31][S-32][S-37]. 그런데도 차별점이 있다. bbox 좌표를 텍스트 경로 하나로 학습시켜 7Bench에서 효과를 보였다 [S-01 Table 19]. 그 대가로 9B 인코더와 2-forward guidance의 추론 비용이 남는다 [S-02][S-06].

표 14. 의사결정 권고

| 시점 | 권고 | 조건 | 근거 |
|---|---|---|---|
| 즉시 | CUDA GPU에서 레이아웃 JSON 시험 | 공식 경로가 CUDA 전제 | [S-02] |
| 즉시 | Mac mini M4 16GB는 512² compact로 1장 시험 | 피크·스왑 기록 | [S-49] |
| 1개월 | mflux PR #895·공식 MPS PR #7 병합 확인 | 병합 전에는 패치 경로 | [S-58][S-57] |
| 3개월 | 공식 증류판 공개 후 16GB 대화형 사용 재평가 | 공식 DMD 미공개 | [S-05 L187] |
| 보류 조건 | 1024² 반복 작업은 16GB Mac에 두지 않음 | 장당 20분 이상 [계산] | 표 13 |

## 출처와 조사 범위

기준일은 2026-10-20이다. 검색 범위는 arXiv(2022~2026), HF 모델 카드, GitHub 저장소·이슈·PR, 공식 문서이고 펀딩·시장 기사는 제외했다. 검증 출처 58건 중 14건을 정독했다(S-01·02·04·05·08·12·18·30·49·50·51·53·57·58). `[계산]` 블록은 2개, 개별 [계산] 표시 값은 표 13 포함 12건이다. 직접 재현은 수행하지 않았다(--repro 미지정). 개정 이력: v1(2026-10-20).

- S-01. MOSS-Image Technical Report — MOSI.AI, 2026-10-16. [원문](https://arxiv.org/abs/2610.23374)
- S-02. MOSS-Image-Base model card — OpenMOSS-Team, 2026-10-11. [원문](https://huggingface.co/OpenMOSS-Team/MOSS-Image-Base)
- S-03. OpenMOSS/MOSS-Image (GitHub) — OpenMOSS, 2026-10-19. [원문](https://github.com/OpenMOSS/MOSS-Image)
- S-04. MOSS-Image-Base config files + pipeline_moss_image.py — OpenMOSS-Team, 2026-10-11. [원문](https://huggingface.co/OpenMOSS-Team/MOSS-Image-Base/tree/main)
- S-05. MOSS-Image User Guide — OpenMOSS, 2026-10-16. [원문](https://github.com/OpenMOSS/MOSS-Image/blob/main/USERGUIDE.md)
- S-06. MOSS-Image-SFT model card — OpenMOSS-Team, 2026-10-11. [원문](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT)
- S-07. ComfyUI PR #17095 MOSS-Image native support — Comfy-Org, 2026-10-16. [원문](https://github.com/Comfy-Org/ComfyUI/pull/17095)
- S-08. Comfy-Org/MOSS-Image repackage — Comfy-Org, 2026-10-16. [원문](https://huggingface.co/Comfy-Org/MOSS-Image)
- S-09. stable-diffusion.cpp MOSS-Image docs — leejet, 2026-10-18. [원문](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/moss_image.md)
- S-10. ComfyUI-GGUF — city96, 2026-01-12. [원문](https://github.com/city96/ComfyUI-GGUF)
- S-12. Scaling Rectified Flow Transformers for High-Resolution Image Synthesis — Esser et al., 2024-03-05. [원문](https://arxiv.org/abs/2403.03206)
- S-13. Flow Matching for Generative Modeling — Lipman et al., 2022-10-06. [원문](https://arxiv.org/abs/2210.02747)
- S-14. Flow Straight and Fast (Rectified Flow) — Liu et al., 2022-09-07. [원문](https://arxiv.org/abs/2209.03003)
- S-15. Scalable Diffusion Models with Transformers — Peebles & Xie, 2022-12-19. [원문](https://arxiv.org/abs/2212.09748)
- S-16. GLIGEN: Open-Set Grounded Text-to-Image Generation — Li et al., 2023-01-17. [원문](https://arxiv.org/abs/2301.07093)
- S-17. Adding Conditional Control to Text-to-Image Diffusion Models — Zhang et al., 2023-02-10. [원문](https://arxiv.org/abs/2302.05543)
- S-18. Spatiotemporal Skip Guidance for Enhanced Video Diffusion Sampling — Hyung et al., 2024-11-27. [원문](https://arxiv.org/abs/2411.18664)
- S-19. One-step Diffusion with Distribution Matching Distillation — Yin et al., 2023-11-30. [원문](https://arxiv.org/abs/2311.18828)
- S-21. Few-Step Generation via Data-Space Iteration — 2026-10-08. [원문](https://arxiv.org/abs/2610.12102)
- S-25. Qwen3.5-9B model card — Qwen, 2026-03-02. [원문](https://huggingface.co/Qwen/Qwen3.5-9B)
- S-26. FLUX.2 Small Decoder model card — Black Forest Labs, 2026-04-07. [원문](https://huggingface.co/black-forest-labs/FLUX.2-small-decoder)
- S-27. llama.cpp quantize README (GGUF quantization types) — ggml-org. [원문](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
- S-28. MLX docs: set_wired_limit — ml-explore, 2026-10-19. [원문](https://ml-explore.github.io/mlx/build/html/python/_autosummary/mlx.core.set_wired_limit.html)
- S-30. Mac mini (2024) Technical Specifications — Apple, 2024-10-29. [원문](https://support.apple.com/en-us/121555)
- S-31. Z-Image: An Efficient Image Generation Foundation Model with Single-Stream DiT — 2025-11-27. [원문](https://arxiv.org/abs/2511.22699)
- S-32. Qwen-Image Technical Report — Qwen, 2025-08-04. [원문](https://arxiv.org/abs/2508.02324)
- S-33. ERNIE-Image Technical Report — Baidu, 2026-05-25. [원문](https://arxiv.org/abs/2605.25347)
- S-37. Generating an Image From 1,000 Words (FIBO) — 2025-11-10. [원문](https://arxiv.org/abs/2511.06876)
- S-38. Qwen-Image-Agent — 2026-06-25. [원문](https://arxiv.org/abs/2606.26907)
- S-39. InstanceDiffusion — Wang et al., 2024-02-05. [원문](https://arxiv.org/abs/2402.03290)
- S-49. felix-ab/moss-image-mlx — felix-ab, 2026-10-19. [원문](https://github.com/felix-ab/moss-image-mlx)
- S-50. Ouinche/moss-image-qwen3.5-te-mlx-q8g64 — Ouinche, 2026-10-19. [원문](https://huggingface.co/Ouinche/moss-image-qwen3.5-te-mlx-q8g64)
- S-51. realrebelai/MOSS-Image_GGUFs — realrebelai, 2026-10-16. [원문](https://huggingface.co/realrebelai/MOSS-Image_GGUFs)
- S-53. lodestones/MOSS-Image-Base-8-steps-dmd — lodestones, 2026-10-18. [원문](https://huggingface.co/lodestones/MOSS-Image-Base-8-steps-dmd)
- S-54. darask0/MOSS-Image_4-step_adapter_lora — darask0, 2026-10-17. [원문](https://huggingface.co/darask0/MOSS-Image_4-step_adapter_lora)
- S-55. LocalMuseAI/mlx-moss-image-sft-dmd-4bit — LocalMuseAI, 2026-10-18. [원문](https://huggingface.co/LocalMuseAI/mlx-moss-image-sft-dmd-4bit)
- S-57. OpenMOSS/MOSS-Image issue #5 / PR #7 / PR #8 (Apple MPS) — 커뮤니티, 2026-10-18. [원문](https://github.com/OpenMOSS/MOSS-Image/pull/7)
- S-58. mflux PR #895 (MOSS-Image-SFT MLX) — vanch007, 2026-10-17. [원문](https://github.com/mflux-community/mflux/pull/895)

## 부록

### A. 시간선

| 날짜 | 사건 | 근거 |
|---|---|---|
| 2024-03 | SD3, rectified flow·해상도 shift | [S-12] |
| 2025-11 | Z-Image, 6B 단일 스트림 DiT | [S-31] |
| 2026-04 | FLUX.2 small decoder | [S-26] |
| 2026-10-11 | MOSS-Image Base·SFT HF 공개 | [S-02][S-06] |
| 2026-10-16 | 기술 리포트 v1, ComfyUI 네이티브 병합, GGUF 공개 | [S-01][S-07][S-51] |
| 2026-10-17 | mflux PR #895, 4-step LoRA | [S-58][S-54] |
| 2026-10-18 | 8-step DMD, MPS 수정 PR #7 | [S-53][S-57] |
| 2026-10-19 | 순수 MLX 포트, MLX 8bit 인코더 | [S-49][S-50] |

### B. 용어 풀이

- DiT(diffusion transformer): 잠재 패치를 토큰으로 보고 트랜스포머로 노이즈를 제거하는 확산 모델 [S-15]
- MMDiT: 텍스트·이미지에 가중치를 따로 두고 attention에서만 합치는 DiT [S-12]
- 단일 스트림: 텍스트·이미지 토큰이 같은 가중치 블록을 통과하는 구조 [S-04]
- flow matching / rectified flow: 노이즈와 데이터를 잇는 속도장을 회귀로 학습하는 방식 [S-13][S-14]
- shift: 스텝을 고잡음 쪽으로 옮기는 시간 변환 [S-12]
- CFG(classifier-free guidance): 조건 예측과 무조건 예측의 차이로 조건을 강화하는 기법 [S-04]
- SLG·STG(skip layer/spatiotemporal skip guidance): 레이어를 건너뛴 약한 예측과의 차이로 거는 guidance [S-18]
- DMD: 교사·학생 분포 차이를 줄여 적은 스텝 생성기를 만드는 증류 [S-19]
- GGUF: llama.cpp 계열 양자화 파일 형식 [S-27]
- MLX: Apple Silicon용 배열 프레임워크 [S-28]
- Metal wired 한도: GPU가 고정 사용할 수 있는 통합 메모리 상한 [S-50][S-28]

### C. 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "MOSS-Image-Base는 레이아웃을 모듈이 아니라 텍스트로 배웠다 — 5B 단일 스트림 DiT의 구조, 양자화 생태계, Mac mini M4 16GB 실행 판정". aboutcorelab 기술 리서치, 2026-10-20.
```

### D. 주장 등급 정의

표 2. 주장 등급 정의

| 등급 | 뜻 | 쓰는 조건 |
|---|---|---|
| [발표] | 저자·벤더의 1차 발표 | 기술 리포트·모델 카드·공식 코드 |
| [제3자] | 독립 주체의 관찰·측정 | 포팅 저자·통합 프로젝트의 실측 |
| [해석] | 외부 분석가의 판단 | 리뷰어·메인테이너 의견 |
| [추론] | 작성팀 추론 | 출처가 직접 말하지 않는 판단 |
| [계산] | 작성팀 계산 | 산식과 입력 출처를 공개한 값 |

### E. Apple Silicon 측정 기록

표 10. Apple Silicon 제3자·커뮤니티 측정

| 측정자 | 하드웨어 | 런타임 | 조건 | 결과 | 근거 |
|---|---|---|---|---|---|
| QueryType | Mac mini M4 Pro 64GB | PyTorch MPS(패치) | 1024², 50스텝, CFG 3 | 922 s(18.4 s/step), 피크 37.4 GB / 해제 시 27.4 GB | [S-57] |
| 같은 측정자 | 같음 | 같음 | CFG 1 | 467 s | [S-57] |
| felix-ab | Mac mini M4 Pro 48GB | 순수 MLX | 1024², 50스텝, CFG 3 | bf16 약 11.5분, 8bit 약 12.5분, 피크 16.6/9.3/7.4 GB | [S-49] |
| vanch007 | M3 Max | mflux DiT + PyTorch 인코더 | 1024² | bf16 13.9, 8bit 17.1, 4bit 20.9 s/step | [S-58] |
| Ouinche | M1 16GB | MLX 8bit 인코더 + MPS DiT | 512², 4스텝 DMD | 종단 406 s(인코딩 17 s) | [S-50] |
| ramirobuisan | M5 Max 128GB | ComfyUI MPS | 1024², 50스텝 | 242 s(4.51 s/it) | [S-57] |

### F. 양자화·증류 변형과 검증 범위

표 11. 주요 변형과 검증 범위

| 변형 | 대상·크기 | 검증 | 근거 |
|---|---|---|---|
| Comfy-Org int8_convrot / w4a8_gptq | DiT 5.41 GB, 인코더 9.75 / 7.34 GB | 품질·속도 측정 없음 | [S-08] |
| realrebelai GGUF | DiT Q2_K 2.25 ~ Q8_0 5.71 GB(인코더 제외) | Base Q4_K_S-v2만 RTX 3070 스모크 테스트 | [S-51] |
| MLX(vanch007) | DiT 9.52 / 5.03 / 2.66 GB | 지표 없는 Fidelity, PR 미병합 | [S-58] |
| 순수 MLX(felix-ab) | 8bit·compact tier | OCR·PSNR, 16GB 미검증 | [S-49] |
| lodestones 8-step DMD | rank 128 LoRA 1.19 GB, CFG 1 | 품질 수치 없음(WIP) | [S-53] |
| darask0 4-step LoRA | SFT용 | H100 DiT 16.2 s→0.81 s | [S-54] |

<!-- nav-start -->
---

← [이전 2026-10-05](<20261005-AI-기술리서치-claude-code-boris-cherny-talk>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-10-22](<20261022-AI-기술리서치-musemaxxing-meta-muse-personal-agent>) →
<!-- nav-end -->
