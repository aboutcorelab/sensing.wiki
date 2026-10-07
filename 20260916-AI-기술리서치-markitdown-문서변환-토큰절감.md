# MarkItDown으로 PDF를 바꿔 넣으면 토큰이 줄어드는가 — 직접 재현으로 확인한 결과

*📅 2026-09-16*

---

> 작성일: 2026-09-16 | 작성: AI 기술 리서치팀

---

## 1. 30초 요약

**"PDF를 그냥 올리면 토큰을 크게 쓴다"는 전제는 맞지만, "그래서 MarkItDown을 써라"는 결론은 이번 재현에서 성립하지 않았다.**

전제는 벤더 문서로 확인된다. Anthropic은 PDF 페이지마다 텍스트를 뽑고 **동시에 그 페이지를 이미지로 바꿔** 넘긴다고 밝히며, 페이지당 1,500~3,000 토큰을 제시한다 [S-02]. OpenAI도 텍스트와 페이지 이미지를 함께 보낸다고 적는다 [S-06].

결론이 어긋나는 지점은 변환 도구 쪽이다. 공개 PDF 2건을 MarkItDown 0.1.7로 직접 변환해 토큰을 세어 보니, 산출물이 같은 PDF를 PyMuPDF4LLM으로 변환한 것보다 **토큰이 2.3배·1.5배 많았다**(25,803 대 11,158 / 54,805 대 36,688). 9페이지 논문에서는 Anthropic이 밝힌 네이티브 업로드 대역(13,500~27,000 토큰)의 상단에 거의 붙었다. 절감이 사라진 원인은 마크다운 포맷이 아니라 MarkItDown의 PDF 경로가 본문 산문을 표로 오탐해 글자 단위로 쪼갠 것이다.

- **적합한 상황**: 이미 구조가 있는 포맷(DOCX·PPTX·XLSX·HTML)을 일괄로 평문화할 때. PDF 경로는 문서 유형을 보고 판단해야 한다 [S-01].
- **가장 강한 근거**: 벤더 3사 공식 토큰 문서 [S-02][S-04][S-06] + 설치본 소스 코드 + 로컬 재현 2건.
- **중요한 한계**: MarkItDown은 OmniDocBench·olmocr-bench 어느 공개 리더보드에도 측정값이 없다 [S-13][S-15]. 품질을 같은 척도로 비교할 1차 수치가 없다.
- **다음 행동**: 도구를 고르기 전에 자사 문서 5~10건으로 변환 → 토큰 카운트 → 원문 대조를 한 번 돌린다. 본 리포트 8절에 그대로 실행 가능한 명령을 적었다.

---

## 2. 어떤 문제를 풀려고 만든 도구인가

입력은 PDF·Office 파일·HTML·이미지·오디오이고, 출력은 마크다운 문자열 하나다. MarkItDown은 이 변환을 포맷마다 다른 라이브러리로 처리하고 결과를 한 형식으로 모은다 [S-01].

문제의식은 저장소가 직접 적어 두었다. 마크다운은 평문에 가깝고 "Markdown conventions are also highly token-efficient"라는 것이다 [S-01]. 즉 사람이 읽을 고품질 문서를 만드는 도구가 아니라 텍스트 분석 도구와 LLM에 먹일 입력을 만드는 도구로 선언한다. 같은 문단에서 "may not be the best option for high-fidelity document conversions for human consumption"이라고 충실도 한계도 함께 고지한다 [S-01].

기존 병목은 둘이다. 첫째, PDF는 인쇄용 포맷이라 구조 정보를 대부분 버린다. 문자와 좌표만 남고 문단·표·읽기 순서는 명시되지 않는다 [S-11]. 둘째, LLM에 PDF를 그대로 넣으면 벤더에 따라 텍스트와 페이지 이미지가 이중으로 과금된다 [S-02][S-06].

이 리포트의 범위는 PDF 경로에 집중한다. 토큰 비용 주장이 PDF에서 제기됐고, 공개 벤치마크도 전부 PDF 기준이기 때문이다 [S-13][S-14][S-24]. Office 포맷의 토큰·충실도 비교는 공개 측정값을 찾지 못해 다루지 않는다.

---

## 3. MarkItDown은 PDF를 어떻게 마크다운으로 바꾸는가

### 3.1 구성요소와 설계 선택

PDF extra의 의존성은 `pdfminer.six>=20251230`과 `pdfplumber>=0.11.9` 두 개뿐이다 [S-07]. 레이아웃 분석 모델도, 표 구조 인식 모델도, 로컬 OCR 엔진도 의존성에 없다.

로컬 OCR이 없으므로 스캔 PDF는 Azure Document Intelligence, Azure Content Understanding, LLM Vision을 쓰는 외부 플러그인 중 하나를 켜야 처리된다 [S-01]. 켜지 않으면 스캔 문서에서 출력이 비는데, 이를 보고한 열린 이슈가 남아 있다 [S-34].

### 3.2 입력 한 건이 지나가는 경로

설치본 `_pdf_converter.py`를 읽으면 변환은 페이지 단위 분기로 돌아간다.

```
PDF 바이트
  ↓ pdfplumber로 열고 페이지마다 반복
  ├─ _extract_form_content_from_words(page) 가 문자열을 반환 → 그 페이지를 마크다운 표로 출력
  └─ None 을 반환 → page.extract_text() 로 평문 출력
  ↓
표를 만든 페이지가 한 장도 없으면 → 문서 전체를 pdfminer.high_level.extract_text() 로 다시 추출
  ↓ 예외가 나도 같은 pdfminer 폴백
마크다운 문자열
```

`_extract_form_content_from_words`가 판정의 전부다. 절차는 이렇다. 단어를 세로 좌표 5pt 단위로 묶어 행을 만들고, 가로 좌표가 50pt 넘게 벌어지면 다른 열로 센다. 열이 3개 이상인 행들의 좌표를 모아 간격의 70퍼센타일을 열 경계 허용오차로 잡고, 25~50pt로 자른다. 어떤 행이 그 열 경계 중 2개 이상에 맞으면 표의 행으로 본다. 표로 판정된 행이 전체의 20% 미만이면 None을 반환해 평문 경로로 넘긴다.

가드도 있다. 평균 열 너비가 30pt 미만이거나, 인치당 열이 10개를 넘거나, 열 수가 페이지 폭 기준 상한(letter 기준 20개)을 넘으면 None을 반환한다. 줄 길이가 페이지 폭의 55%를 넘고 글자가 60자를 넘으면 그 행은 문단으로 보고 표에서 뺀다.

여기서 중요한 사실이 하나 있다. 같은 파일에 `_extract_tables_from_words`라는 더 엄격한 판정 함수가 있다. 셀의 30% 이상이 30자를 넘으면 "산문이지 표가 아니다"라고 판단해 표를 버린다. 그런데 이 함수는 변환 경로에서 **호출되지 않는다**. `convert()`가 부르는 것은 완화된 쪽뿐이다. 산문을 표로 만들지 않기 위한 방어가 파일 안에 있지만 배선되어 있지 않다.

### 3.3 왜 이 설계를 골랐는지

이 파이프라인은 모델을 로드하지 않으므로 빠르고 가볍다. 다만 MarkItDown 자체의 변환 시간은 이번 재현에서 기록하지 않았다. 대조군 PyMuPDF4LLM은 같은 9페이지 PDF를 2.2초에 변환했다(직접 측정). 대신 레이아웃을 이해하지 않기 때문에 판정은 전부 좌표 휴리스틱이고, 문서가 가정에서 벗어나면 그대로 깨진다.

---

## 4. PDF를 그대로 올리면 토큰은 어떻게 계산되는가

릴스의 전제를 벤더 1차 문서로 확인했다. 결론부터 말하면 벤더마다 다르고, 한 곳은 정반대다.

| 벤더 | 산정 방식 | 공개 수치 | 한도 | 근거 |
|---|---|---|---|---|
| Anthropic | 추출 텍스트 + **페이지를 이미지로 변환**해 이미지 토큰 동시 과금 | 페이지당 1,500~3,000 토큰. 3페이지 PDF 기준 텍스트 전용 약 1,000 대 텍스트+이미지 약 7,000 | 32MB, 요청당 600페이지(컨텍스트 1M 미만이면 100페이지) | [S-02] |
| Anthropic (이미지 토큰 공식) | 28×28 패치 기준 `⌈width/28⌉ × ⌈height/28⌉` | 1000×1000px = 1,296 토큰. High-res 티어 최대 4,784, Standard 1,568 | 이미지 10MB | [S-03] |
| OpenAI | "extracts both text and page images and sends both to the model" | 페이지당 수치 미공개. `detail` 파라미터로 조절 | 파일당·합산 50MB | [S-06] |
| Google Gemini | 페이지 정액 + **내장 텍스트 무과금** | 페이지당 258 토큰 | 50MB 또는 1,000페이지 | [S-04][S-05] |

Anthropic이 인용한 Amazon Bedrock Converse 대조값이 이 구조를 가장 선명하게 보여준다. 같은 3페이지 PDF를 텍스트 추출로만 넣으면 약 1,000 토큰, 시각 이해까지 켜면 약 7,000 토큰이다 [S-02]. 약 7배다.

그러니 "PDF를 그냥 올리면 토큰을 크게 쓴다"는 주장은 **Anthropic과 OpenAI에서는 사실**이다. Gemini에서는 사실이 아니다. 페이지당 258 토큰 정액이고, 내장 텍스트는 뽑아서 모델에 주되 과금하지 않는다 [S-04].

### 왜 진짜 중요한가

같은 문장이 벤더마다 다른 답을 갖는다는 것은, 도구 선택보다 **어느 모델에 넣을지가 먼저**라는 뜻이다. Gemini로 보낼 문서를 마크다운으로 바꾸면 토큰이 줄기는커녕 크게 는다.

---

## 5. 변환하면 토큰이 실제로 줄어드는가 — 직접 재현

### 5.1 재현 조건 공개

공개 PDF 2건을 내려받아 MarkItDown으로 변환하고 tiktoken(o200k_base)으로 토큰을 셌다. 같은 PDF를 PyMuPDF4LLM으로도 변환해 대조군으로 삼았다.

- 환경: macOS(Darwin 25.6.0), Apple Silicon, **CPU only, GPU 불요**, Python 3.12 가상환경
- 버전: markitdown 0.1.7 / pdfminer.six 20260107 / pdfplumber 0.11.10 / pymupdf 1.28.2 / pymupdf4llm / tiktoken 0.14.0
- 대상: arXiv 2408.09869v5 Docling Technical Report(9페이지) · arXiv 2412.07626v2 OmniDocBench(32페이지)
- 소요: 설치 포함 약 6분(상한 10분 준수)
- **측정하지 않은 것**: 벤더 `count_tokens` 엔드포인트 실측(API 키 미보유). 네이티브 업로드 토큰은 벤더 공식 문서의 공개 수치를 그대로 인용했다.

### 5.2 결과

| 문서 | 네이티브 업로드 (Anthropic 공식 대역) [S-02] | Gemini 네이티브 [S-04] | MarkItDown 변환 후 | PyMuPDF4LLM 변환 후 | 원본 텍스트만 (PyMuPDF) |
|---|---|---|---|---|---|
| Docling TR (9p) | 13,500~27,000 | 2,322 | **25,803** | 11,158 | 11,932 |
| OmniDocBench (32p) | 48,000~96,000 | 8,256 | **54,805** | 36,688 | 34,125 |

Anthropic 대역 대비 절감폭을 계산하면 MarkItDown은 9페이지 문서에서 4.4%(대역 상단 기준)에서 마이너스(대역 하단 기준)까지, 32페이지 문서에서 42.9%에서 마이너스 14.2%까지 흔들린다. PyMuPDF4LLM은 같은 문서에서 각각 17.3~58.7%, 23.6~61.8%를 줄였다. Gemini 기준으로는 두 도구 모두 토큰이 크게 늘었다.

### 5.3 왜 MarkItDown이 더 많이 쓰는가

Docling TR 변환물에서 본문 산문이 표로 오탐되어 글자 단위로 쪼개진 구간이 355곳이었다.

```
|     | o b j e c t d e t e c t i o n m   | o d e l s . W e a l s o d e m o n  | ...
```

표 정렬 패딩 때문에 공백만 29,447개가 됐다(원본 추출 텍스트는 5,967개). 파이프 문자로 시작하는 줄은 107줄이었다. 같은 PDF를 PyMuPDF4LLM으로 변환하면 5줄이다. 그 줄들이 쓴 토큰만 따로 세지는 않았다.

### 왜 진짜 중요한가

토큰이 늘어난 것보다 나쁜 일이 함께 일어났다. 같은 변환물의 마크다운 헤딩은 **0개**였고 이미지 참조도 0개였다. 같은 PDF를 PyMuPDF4LLM으로 변환하면 헤딩 18개가 나온다. 즉 이 경우 MarkItDown은 토큰을 더 쓰면서 구조는 덜 남겼다. 비용과 품질이 같은 방향으로 나빠진 것이므로 트레이드오프가 아니라 그냥 손해다.

---

## 6. 기존 방법과 무엇이 다른가

같은 문제를 푸는 도구들의 설계 차이를 정리하면 갈림길은 하나다. **전용 모델을 쓰는가, 좌표 휴리스틱으로 버티는가.**

| 접근 | 설계상 차이 | 유리한 조건 | 제약 | 근거 |
|---|---|---|---|---|
| 네이티브 PDF 업로드 | 페이지 이미지를 모델이 직접 봄 | 도표·스캔·서식이 의미를 지는 문서 | Anthropic·OpenAI는 이중 과금 | [S-02][S-06] |
| MarkItDown | pdfplumber 폼 휴리스틱 + pdfminer 폴백 | 이미 구조가 있는 포맷, 빠른 일괄 평문화 | 레이아웃·OCR 없음, 공개 측정값 없음 | [S-01][S-07][S-13] |
| Docling | DocLayNet 레이아웃 모델 + TableFormer 표 인식, 읽기 순서 복원 | 표·읽기 순서가 중요한 PDF | 모델 로드 비용 | [S-09][S-10][S-11] |
| PyMuPDF4LLM | PyMuPDF 엔진 + 다단 레이아웃 처리 | born-digital PDF 일괄 처리 | AGPL-3.0 | [S-16][S-17] |
| Marker | pdftext → 레이아웃 검출 → surya VLM OCR → 표 복원 | 스캔이 섞인 문서 | GPU 권장, 모델 가중치 별도 라이선스 | [S-15] |
| Unstructured | 요소 목록으로 분해, fast/hi_res/ocr_only 전략 선택 | 청킹까지 한 번에 가는 RAG 전처리 | 전략 선택이 곧 품질·비용 | [S-20] |

아래 그림이 그 갈림길을 보여준다. Docling은 페이지를 읽은 뒤 레이아웃 분석과 표 구조 인식을 별도 단계로 통과시키고, 그 결과를 통합 문서 표현으로 모은 다음에야 마크다운으로 내보낸다 [S-10]. MarkItDown의 경로에는 가운데 두 단계가 없다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260916/20260916_tech-research_key_content_01.webp" alt="Docling 문서 처리 파이프라인 — 파싱, 레이아웃 분석, 표 구조 인식을 거쳐 통합 문서 표현으로 모으는 단계 구성" />
<figcaption><em>Docling 문서 처리 파이프라인. 출처: https://docling-project.github.io/docling/</em></figcaption>
</figure>


측정 수치가 있는 항목은 이렇다. OmniDocBench v1.6 전체 리더보드에서 MinerU-Pipeline 86.47, Marker 78.44다 [S-13][S-14]. Marker 자체 보고 olmocr-bench(PDF 1,403건)는 balanced 76.0%, fast 66.6%, **fast·OCR 없음(CPU) 43.6%**다 [S-15]. Granite-Docling-258M은 표 TEDS를 0.76에서 0.96으로 올렸다 [S-22]. IBM은 OCR을 피해 time-to-solution을 30배 줄였다고 보고한다 [S-21].

이 표에서 **MarkItDown 행만 수치가 비어 있다**. 어느 공개 리더보드에도 항목이 없기 때문이다 [S-13][S-15]. 이 공백을 "측정하지 않았을 뿐 비슷할 것"으로 채우지 않는다.

주의할 점이 하나 있다. 위 수치는 대부분 제작사 자체 보고다. Marker의 경쟁 도구 비교값도 Datalab이 직접 실행한 결과다 [S-15]. 검증된 출처 35건 중 제3자 평가는 4건(11.4%)이고 **독립 재현은 0건**이다. 서로 다른 하드웨어·데이터·추론 예산에서 나온 숫자이므로 단일 순위로 세우지 않는다.

### 왜 진짜 중요한가

MarkItDown이 나쁜 도구라는 뜻이 아니다. 설계 목표가 다르다. Docling과 Marker는 문서를 이해하려 하고, MarkItDown은 텍스트를 빨리 꺼내려 한다. 문제는 "토큰을 아끼려면 MarkItDown"이라는 조언이 이 차이를 지운다는 점이다. 토큰을 아끼는 쪽이 목적이면 더 싸고 더 정확한 선택지가 이미 있다.

---

## 7. 변환으로 무엇을 잃고, 어떤 문서에서 손해인가

### 7.1 관측된 손실 (직접 재현에서 확인)

- **단어 사이 공백 소실**: `ChristophAuer`, `state-of-the-artspecializedAImodels`처럼 붙는다. 글리프 간격에서 공백을 되살리는 추정이 실패한 것이다. 붙은 단어는 토크나이저가 잘게 쪼개므로 토큰도 함께 늘어난다.
- **읽기 순서 실패**: arXiv 좌측 세로 스탬프가 본문 한가운데 `4202 ceD 9 ]LC.sc[ 5v96890.8042:viXra`로 섞여 들어갔다. 좌표만 보고 읽으므로 세로 텍스트를 가로로 읽는다.
- **산문의 표 오탐**: 앞서 본 글자 단위 셀 분해. Docling TR에서 355곳.
- **구조 소실**: 헤딩 0개, 이미지 참조 0개. 문서의 절 구조가 남지 않는다.

### 7.2 문서 유형별 판단

- **손해가 큰 유형**: 다단 학술 논문, 여백에 세로 텍스트가 있는 문서, 병합 셀이 있는 재무·통계 표, 도표가 논지를 지는 문서, 스캔 PDF. 마지막 항목은 로컬 OCR이 없어 출력이 비는 문제로 이어진다 [S-07][S-34].
- **변환이 합리적인 유형**: 단단 일반 텍스트 PDF, 이미 구조가 있는 DOCX·PPTX·XLSX·HTML, 표가 없거나 단순한 문서. MarkItDown이 Office 포맷에서 쓰는 백엔드는 mammoth·python-pptx·pandas로, PDF 경로의 좌표 추정 문제를 겪지 않는다 [S-07].
- **판단이 갈리는 유형**: 표가 적당히 있는 보고서. 이 경우는 세어 보는 것 외에 방법이 없다.

병합 셀은 도구 문제가 아니라 포맷 문제이기도 하다. 마크다운 파이프 표 문법 자체가 병합 셀을 표현하지 못한다. 어느 도구를 쓰든 병합 셀 정보는 마크다운으로 나올 때 사라진다 [S-33].

### 7.3 저자가 밝힌 한계와 작성자가 추론한 한계

저자가 밝힌 것: MarkItDown은 고충실도 변환에 최선이 아닐 수 있다 [S-01]. Unstructured는 hi_res가 다단 문서에 약하다고 적는다 [S-20]. Marker는 CPU·OCR 없음 구성에서 정확도가 43.6%로 떨어진다고 자체 보고한다 [S-15]. pdfminer.six는 메인테이너 여력 부족을 README에 명시하고, 문자 순서 역전 이슈가 열려 있다 [S-08][S-35].

작성자가 추론한 것: 배선되지 않은 `_extract_tables_from_words` 가드와 산문 오탐 사이의 인과는 소스를 읽고 내린 판단이며, 개발자가 공개한 설명이 아니다. 관측된 오탐이 그 가드 부재 때문이라는 것은 정황 근거다.

---

## 8. 직접 적용하거나 재현하는 방법

아래 절차는 실제로 실행해서 5절의 수치를 얻은 것이다. Python 3.12 가상환경에서 돌렸고, PDF extra는 pdfminer.six와 pdfplumber만 설치하므로 모델 다운로드가 없다 [S-07].

```bash
# 1) 환경 (CPU만으로 충분, GPU 불요)
python3.12 -m venv md312
./md312/bin/pip install 'markitdown[pdf]' tiktoken pymupdf pymupdf4llm

# 2) 공개 PDF 내려받아 변환
curl -sL -o docling.pdf https://arxiv.org/pdf/2408.09869v5
./md312/bin/markitdown docling.pdf -o docling.md

# 3) 변환 전후 토큰 비교 (o200k_base 기준)
./md312/bin/python - <<'PY'
import tiktoken, pymupdf, pymupdf4llm
enc = tiktoken.get_encoding('o200k_base')
md  = open('docling.md', encoding='utf-8').read()
doc = pymupdf.open('docling.pdf')
raw = "\n".join(p.get_text() for p in doc)
print('pages          ', doc.page_count)
print('markitdown     ', len(enc.encode(md)))
print('pymupdf raw    ', len(enc.encode(raw)))
print('pymupdf4llm    ', len(enc.encode(pymupdf4llm.to_markdown('docling.pdf'))))
print('anthropic band ', doc.page_count*1500, '~', doc.page_count*3000)  # 공식 문서 대역
print('gemini         ', doc.page_count*258)
PY
```

선택 설치 그룹은 `all` / `pdf` / `docx` / `pptx` / `xlsx` / `xls` / `outlook` / `az-doc-intel` / `az-content-understanding` / `audio-transcription` / `youtube-transcription`이다 [S-01][S-07]. Azure 경로는 다음과 같이 켠다 [S-01].

```bash
markitdown file.pdf -o out.md -d -e "<document_intelligence_endpoint>"
```

라이선스는 도구마다 다르므로 상업 도입 전에 확인해야 한다. MarkItDown·Docling·pdfminer.six는 MIT, Marker 코드와 Unstructured·OmniDocBench는 Apache-2.0, PyMuPDF 계열은 AGPL-3.0이다 [S-01][S-09][S-15][S-16][S-19].

**직접 실행 여부 구분**: 위 명령과 5절 수치는 실제로 실행한 결과다. 반면 네이티브 업로드 토큰(Anthropic 대역, Gemini 258)은 벤더 문서의 공개 수치이며 API로 실측하지 않았다. 6절 벤치마크 점수는 전부 원 저자가 보고한 값이고 본 리포트가 재현하지 않았다.

---

## 9. 한계와 도입 전 확인사항

| 실패 조건 | 원인 | 영향 | 확인·완화 방법 |
|---|---|---|---|
| 다단 논문에서 본문이 표로 쪼개짐 | 완화된 폼 휴리스틱만 배선됨, 엄격한 가드는 미호출 | 토큰 증가 + 내용 파손 | 변환물에서 `\| a b c` 형태의 글자 분해 구간을 grep으로 센다 |
| 스캔 PDF 출력이 빔 | 로컬 OCR 없음 | 문서 전체 누락 | Azure DI·Marker·Docling으로 교체. 변환물 길이가 0에 가까우면 즉시 탐지 [S-07][S-34] |
| 표의 병합 셀 소실 | 마크다운 파이프 문법의 표현 한계 | 재무·통계 수치 오독 | 표가 핵심이면 마크다운이 아니라 JSON 출력을 쓰는 도구로 간다 [S-33] |
| 단어 공백 소실로 토큰 증가 | pdfminer/pdfplumber의 글리프 간격 추정 실패 | 비용·정확도 동시 악화 | 변환 전후 토큰을 세고, 늘어나면 도구를 바꾼다 [S-35] |
| Gemini에 마크다운으로 넣어 비용 증가 | 페이지 정액 258 토큰 + 내장 텍스트 무과금 구조 | 변환이 순손해 | 대상 모델의 과금 방식을 먼저 확인한다 [S-04] |

조사 자체의 한계도 분명히 둔다. 재현은 PDF 2건뿐이고 둘 다 영어 학술 논문이다. 한국어 문서, Office 포맷, 스캔 PDF, Azure 경로는 측정하지 않았다. MarkItDown 0.1.8b2가 2026-09-14에 나왔지만 PDF 컨버터 변경 이력을 확인할 1차 자료를 찾지 못해 0.1.7 기준으로만 말한다. 따라서 본 리포트의 수치는 "이 버전, 이 두 문서에서 이랬다"이지 도구 전반의 등급이 아니다.

---

## 10. 출처와 조사 범위

**기준일**: 2026-09-16. **검색 범위**: 2024-2026, arXiv API + 벤더 공식 문서 + GitHub 저장소·이슈. **제외 조건**: 펀딩·인수·밸류에이션 등 시장 신호(수집 결과 0건), 마케팅 랜딩, 측정 조건 미공개 자료.

**출처 통계**: 검증 35건. Tier 0 28건(80.0%), Tier 3 3건(8.6%). 기술 깊이 출처 100%, 시장 신호 0%. 평가 주체는 벤더 자체 보고 28건, 제3자 4건, **독립 재현 0건**, 커뮤니티 3건.

**재현 여부**: 직접 실행함(`reproduction.json`, `attempted: true`). 공개 PDF 2건 변환 + 토큰 카운트 + 대조 도구 비교. 벤더 토큰 실측과 벤치마크 재현은 하지 않았다.

### References

S-01. microsoft/markitdown — Microsoft. [원문](https://github.com/microsoft/markitdown)
S-02. PDF support — Anthropic. [원문](https://platform.claude.com/docs/en/build-with-claude/pdf-support)
S-03. Vision — Anthropic. [원문](https://platform.claude.com/docs/en/build-with-claude/vision)
S-04. Document understanding — Google Gemini API. [원문](https://ai.google.dev/gemini-api/docs/document-processing)
S-05. Understand and count tokens — Google Gemini API. [원문](https://ai.google.dev/gemini-api/docs/tokens)
S-06. File inputs (PDF files) — OpenAI. [원문](https://developers.openai.com/api/docs/guides/pdf-files)
S-07. markitdown pyproject.toml — Microsoft. [원문](https://raw.githubusercontent.com/microsoft/markitdown/main/packages/markitdown/pyproject.toml)
S-08. pdfminer.six — pdfminer community. [원문](https://github.com/pdfminer/pdfminer.six)
S-09. docling-project/docling — IBM Research. [원문](https://github.com/docling-project/docling)
S-10. Docling 공식 문서 — Docling Project. [원문](https://docling-project.github.io/docling/)
S-11. Docling Technical Report — IBM Research, 2024-08-19. [원문](https://arxiv.org/abs/2408.09869)
S-12. Docling: An Efficient Open-Source Toolkit for AI-driven Document Conversion — IBM Research, 2025-01-27. [원문](https://arxiv.org/abs/2501.17887)
S-13. OmniDocBench 저장소 — OpenDataLab. [원문](https://github.com/opendatalab/OmniDocBench)
S-14. OmniDocBench: Benchmarking Diverse PDF Document Parsing — OpenDataLab, 2024-12-10. [원문](https://arxiv.org/abs/2412.07626)
S-15. datalab-to/marker — Datalab. [원문](https://github.com/datalab-to/marker)
S-16. pymupdf/pymupdf4llm — Artifex. [원문](https://github.com/pymupdf/pymupdf4llm)
S-17. PyMuPDF4LLM 공식 문서 — Artifex. [원문](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/index.html)
S-18. pymupdf/PyMuPDF — Artifex. [원문](https://github.com/pymupdf/PyMuPDF)
S-19. Unstructured-IO/unstructured — Unstructured. [원문](https://github.com/Unstructured-IO/unstructured)
S-20. Partitioning — Unstructured 공식 문서. [원문](https://docs.unstructured.io/open-source/core-functionality/partitioning)
S-21. Docling: IBM's open-source toolkit for converting documents for generative AI — IBM Research, 2024-11-12. [원문](https://research.ibm.com/blog/docling-generative-AI)
S-22. ibm-granite/granite-docling-258M 모델 카드 — IBM Granite, 2025-09-17. [원문](https://huggingface.co/ibm-granite/granite-docling-258M)
S-23. SmolDocling: An ultra-compact vision-language model — IBM Research, 2025-03-14. [원문](https://arxiv.org/abs/2503.11576)
S-24. READoc: A Unified Benchmark for Realistic Document Structured Extraction — ISCAS, 2024-09-08. [원문](https://arxiv.org/abs/2409.05137)
S-32. Document-to-Markdown Converters for LLM Use — N. Durner, 2024-12-14. [원문](https://ndurner.github.io/markitdown-docling-document-parsing)
S-33. markitdown issue #293 — 표 변환 문제 보고. [원문](https://github.com/microsoft/markitdown/issues/293)
S-34. markitdown issue #2343 — 스캔 페이지 OCR 미수행 보고. [원문](https://github.com/microsoft/markitdown/issues/2343)
S-35. pdfminer.six issue #1138 — 추출 문자 순서 역전 보고. [원문](https://github.com/pdfminer/pdfminer.six/issues/1138)

> 본문 인용 마커는 24건(S-01~S-11, S-13~S-17, S-19~S-22, S-24, S-33~S-35)이다. References에 함께 실은 S-12·S-18·S-23·S-32는 조사 범위를 밝히기 위한 것이고 본문에서 근거로 쓰지 않았다. 나머지 검증 출처(S-25~S-31: 레이아웃 분석·OCR 모델 기술 리포트)는 `verified_sources.json`에만 보존했다.

### 부록 — 재현 원자료

`reproduction.json`에 실행 명령, 환경, 문서별 토큰 수, 관측된 변환 아티팩트 5종, 측정하지 않은 항목 4종을 기록했다. `verified_sources.json`의 `coverage_gaps` 9개 항목은 이번 조사에서 답을 찾지 못한 질문 목록이다.

<!-- nav-start -->
---

← [이전 2026-09-11](<20260911-AI-기술리서치-okf-agent-memory-persistent-memory>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-19](<20260919-AI-기술리서치-agent-skills-vs-multiagent>) →
<!-- nav-end -->
