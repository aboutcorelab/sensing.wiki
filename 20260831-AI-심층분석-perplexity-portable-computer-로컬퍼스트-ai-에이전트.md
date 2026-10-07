# 로컬 퍼스트는 AI 비용을 없애지 않는다 — Perplexity Portable Computer가 옮긴 것

*📅 2026-08-31*

---

> 작성일: 2026-08-31 | 작성: AI 리서치팀 | 핵심 사건 기간: 2025-10-13 ~ 2026-08-31 (배경 자료는 2023년까지 소급)

---

## 01. 표지 — 이 리포트가 다루는 것

**로컬 퍼스트는 비용을 없애지 않고 자본으로 옮긴다.**

Perplexity가 2026-08-25 Portable Computer를 내놓으며 "로컬 처리분에는 토큰 과금이 없다"고 선언했다. 과금은 정말 사라진다. 대신 4,699달러짜리 하드웨어와 구독료가 그 자리에 들어선다. 국내 예약가로는 700만원대다. 이 리포트는 그 교환이 언제 남는 장사인지를 숫자로 따진다.

### 대표 지표 5개

| 지표 | 수치 | Δ (기준 대비) | 출처 |
|------|------|---------------|------|
| 동일 모델·다른 하네스에서 확인된 최대 점수 차 | 29.2%p | GPT-5.4 mini 기준, Codex CLI 66.1% 대 Terminus 2 36.9% | [Terminal-Bench 2.1 공식 발표](https://www.tbench.ai/leaderboard) |
| 기기 한 대에서 도는 최고 모델과 프론티어의 격차 | 9.7점 | 동일 하네스 30개 모델 실행. 오픈 웨이트 최고 Kimi K3(2.8T) 85.0%와도 5.2점 차 | [Artificial Analysis](https://artificialanalysis.ai/evaluations/terminalbench-v2-1) |
| 에이전틱 코딩 1태스크 평균 API 비용 | 1.857달러 | 코드 챗 0.023달러 대비 80배 | [arXiv 2604.22750, 2026-04-29](https://arxiv.org/abs/2604.22750) |
| 하드웨어 진입가 (DGX Spark) | 4,699달러 | 초기 MSRP 3,999달러 대비 +18% | [NVIDIA Developer Forums, 2026-02-23](https://forums.developer.nvidia.com/t/2-23-2026-price-change-announcement/361713) |
| 에이전틱 AI 프로젝트 취소 전망 (2027년 말까지) | 40% 이상 | 1순위 사유는 비용 급증 | [Gartner, 2025-06-25](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) |

---

## 02. Executive Summary — 무엇이 달라졌나

이번에 달라진 것은 모델이 아니라 실행 위치다. 지금까지 온디바이스 AI는 요약·번역 같은 단발 작업이었다. Perplexity는 오케스트레이터·플래너·툴 라우터·스케줄러·작업 큐를 통째로 기기에 내렸다. 판단하고 도구를 고르고 여러 단계를 이어가는 층 전체가 로컬로 왔다.

같은 시기에 수요 쪽도 움직였다. Gartner는 2025-06 전망에서 에이전틱 AI 프로젝트 취소 사유 1순위로 비용 급증을 꼽았고, McKinsey 설문에서 응답자 20%가 AI 운영비용을 제약 요인으로 지목했다. Harvard Business Review는 2026-08-17 기고에서 지금의 도입이 벤더 보조금 위에 서 있다고 진단했다. 로컬 퍼스트는 이 압력에 대한 공급 측 응답이다.

### Top 4 Insights

| # | 인사이트 | 성숙도 | 시급도 |
|---|---------|--------|--------|
| 1 | 성능은 모델 단독이 아니라 모델-하네스 조합으로 결정된다 | 과열기 | 즉시 |
| 2 | 토큰 과금 0은 총비용 0이 아니다 — 손익분기는 하루 22회다 | 과열기 | 즉시 |
| 3 | 업계 전체가 로컬-클라우드 하이브리드로 수렴했다 | 과열기 | 3~6개월 |
| 4 | 국내에서 로컬 퍼스트의 구매 이유는 비용이 아니라 국외이전이다 | 태동기 | 3~6개월 |

성숙도 라벨의 기준선은 Gartner가 2026년에 처음 낸 에이전틱 AI 전용 Hype Cycle이다. 여기서 에이전틱 AI는 과열기(Peak of Inflated Expectations)에 있고 환멸기로 향하는 중이다. 조직의 17%만 AI 에이전트를 배포했으나 60% 이상이 2년 내 배포를 예상한다.

**신뢰도: 높음** — 1차 출처를 네 갈래로 확인했다. Perplexity 공식 문서 4건, 다른 벤더 공식 문서 12건(Apple 2·Google·Microsoft 2·NVIDIA 2·Anthropic 4·OpenAI), 권위 기관 자료 8건(Gartner 3·McKinsey·HBR·Stanford HAI 2·Forrester), 학술 실측 6건이다. 여기에 국내 공공 통계·법령 5건을 교차 확인했다. 다만 Perplexity가 제시한 벤치마크는 전부 자체 평가이며 제3자 재현이 없다. 이 리포트는 그 수치를 벤더 주장으로 명시해 다룬다.

---

## 03. AI Landscape — 지금 어디서 무엇이 움직이나

이 섹션이 답하는 질문은 하나다. 로컬 퍼스트가 특정 회사의 실험인가, 아니면 업계가 함께 가는 방향인가.

먼저 용어부터 풀고 간다. 하네스(harness)는 원래 말에 채우는 마구를 뜻한다. 말이 아무리 좋아도 마구가 헐거우면 수레를 못 끈다. AI 에이전트에서 하네스는 모델을 감싸고 대신 일하는 껍데기다. 모델에게 무엇을 시킬지 정하고 어떤 도구를 쥐어줄지 고르고 결과를 검사한 뒤 다음 단계로 넘길지 멈출지 결정한다. 모델은 문장을 만들 뿐이고 실제 업무를 끝내는 것은 이 껍데기다.

그래서 같은 모델이라도 어떤 하네스에 올리느냐로 결과가 갈린다. 이 사실이 2026년 로컬 퍼스트 전략의 출발점이다. 기기에 올릴 수 있는 모델은 작을 수밖에 없는데, 작은 모델일수록 마구를 잘 채우면 더 많이 끈다.

### 네 개 레이어에서 무슨 일이 벌어지나

| 레이어 | 2026년 8월 현재 상태 | 대표 근거 |
|--------|---------------------|-----------|
| Technology | 27B 덴스 모델이 4bit 양자화로 24GB 메모리에 들어간다. 컨텍스트는 262K를 표방하지만 100K를 넘기면 흔들린다 | [Qwen3.8-27B 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B) · [Perplexity Engineering](https://www.perplexity.ai/hub/blog/a-local-first-agent-for-private-and-cost-effective-knowledge-work) |
| Product | Apple은 온디바이스 3B·20B 스파스에서 Private Cloud Compute를 거쳐 외부 프론티어로 가는 3단 계층을, Google은 Gemma 4 소형 라인을, Microsoft는 하드웨어 요건 없는 Foundry Local을 세웠다 | [Apple, 2026-06-08](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models) · [Google, 2026-04-02](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) · [Microsoft, 2026-04-09](https://devblogs.microsoft.com/foundry/foundry-local-ga/) |
| Business | AI 지출은 2026년 2조 5,900억 달러로 47% 늘지만 EBIT 기여를 인정한 기업은 37%에 머문다. Forrester는 계획된 AI 지출의 25%가 2027년으로 밀린다고 본다 | [Gartner, 2026-05-19](https://www.gartner.com/en/newsroom/press-releases/2026-05-19-gartner-forecasts-worldwide-ai-spending-to-grow-47-percent-in-2026) · [McKinsey, 2026-08-25](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) · [Forrester, 2025-10-28](https://investor.forrester.com/news-releases/news-release-details/forresters-2026-technology-security-predictions-ais-hype-fades-0) |
| Ecosystem | 로컬 실행 런타임에 자본이 들어왔다. Ollama가 6,500만 달러를 조달했고 llama.cpp 팀은 Hugging Face에 합류했다 | [TechCrunch, 2026-07-09](https://techcrunch.com/2026/07/09/popular-open-source-ai-developer-tool-ollama-raises-65m-grows-to-nearly-9m-users/) |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260831/20260831_marketing_architecture_03.webp" alt="Google Gemma 4 오픈 모델 라인업 소개 이미지" />
<figcaption><em>Google이 2026-04-02 공개한 Gemma 4 오픈 모델 라인업, 출처: <a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/">Google</a></em></figcaption>
</figure>

Microsoft가 어디로 갔는지가 특히 선명하다. Copilot+ PC는 NPU 40 TOPS라는 하드웨어 문턱을 세웠는데, Build 2026 공식 리캡에는 그 브랜드가 등장하지 않는다. 대신 하드웨어를 가리지 않는 Foundry Local이 2026-04-09 정식 출시됐고 두 달 뒤 Build 2026에서 128GB 통합 메모리를 얹은 Surface RTX Spark Dev Box가 공개됐다. 문턱을 낮추면서 고사양 워크스테이션 시장에도 들어왔다.

**왜 진짜 중요한가**

로컬 퍼스트는 한 회사의 베팅이 아니다. Apple, Google, Microsoft, Perplexity가 서로 다른 출발점에서 같은 구조에 도착했다. 작은 모델을 기기에 두고 무거운 판단만 클라우드로 올린 뒤 그 경계에서 사용자 승인을 받는다. 다만 네 회사가 요구하는 하드웨어 문턱은 크게 다르다. Perplexity만 4,699달러짜리 전용 기기를 전제한다.

그 문턱을 넘을 만한 값어치가 있는지는 네 갈래로 갈린다.

---

## 04. Key Insights

이 섹션이 답하는 질문은 이것이다. 로컬 퍼스트가 실제로 무엇을 바꾸고, 그래서 내 조직은 무엇을 해야 하나.

### Insight 01. 성능은 모델 단독이 아니라 모델-하네스 조합으로 결정된다

`성숙도: 과열기` · `시급도: 즉시` · `신뢰도: 높음 (1차 출처 4개 — Perplexity Engineering, Harness-Bench, Terminal-Bench, Anthropic)`

#### 무엇이 바뀌나

**모델을 바꾸기 전에 껍데기를 바꿔라.**

2026년 들어 같은 모델에 다른 하네스를 채웠을 때의 격차가 반복해서 측정됐다. 이제 이것은 일화가 아니라 재현되는 현상이다. Perplexity의 설계 철학도 여기서 나왔다. 원문은 큰 모델용 하네스를 작은 모델에 떠맡기는 대신 "둘을 서로에 맞춰 빚었다"고 밝힌다.

핵심 신호 세 가지다.

- Anthropic은 같은 Opus 4.5로 단독 에이전트가 20분·9달러에 실패한 과제를 풀 하네스로 6시간·200달러에 완주시켰다. 하네스가 비용을 22배 늘리면서 결과 자체를 바꿨다. [Anthropic, 2026-03-24](https://anthropic.com/engineering/harness-design-long-running-apps)
- Harness-Bench는 106개 태스크·8개 모델·6개 하네스를 5,194회 실행한 뒤 "에이전트 역량은 베이스 모델이 아니라 모델-하네스 조합 단위로 보고돼야 한다"고 결론지었다. 같은 논문이 강한 모델일수록 하네스 간 편차가 작다고 밝힌다. 뒤집으면 약한 로컬 모델일수록 하네스가 더 결정적이다. [arXiv 2605.27922](https://arxiv.org/html/2605.27922v1)
- 다만 하네스 만능론은 근거가 없다. METR이 2024년에 측정했을 때 동일 scaffolding에서 post-training이 26%p를 올린 반면 프롬프트·도구 개선은 8%p에 그쳤고 통계적으로 유의하지 않았다. 벤더 하네스가 항상 이기는 것도 아니다. Gemini 3.1 Pro는 중립 하네스 70.7%가 자사 CLI 67.1%보다 높았다. [METR, 2024-03-15](https://metr.org/blog/2023-08-01-new-report/) · [Terminal-Bench 2.1](https://www.tbench.ai/leaderboard)

Terminal-Bench 인용 수치는 2.1 기준이다. tbench.ai 공식 보드는 2026-08-26 v4.0으로 전환돼 현재 4.0 결과만 서빙한다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260831/20260831_marketing_person_02.webp" alt="Hugging Face에 공개된 Qwen3.8-27B 모델 카드 페이지 이미지" />
<figcaption><em>PPLX 27B의 베이스가 된 Qwen3.8-27B는 Apache 2.0으로 공개돼 누구나 내려받는다, 출처: <a href="https://huggingface.co/Qwen/Qwen3.8-27B">Hugging Face</a></em></figcaption>
</figure>

같은 Qwen 3.8 27B를 서로 다른 하네스에 올렸을 때의 결과다. 벤더 자체 평가라는 점을 감안해 읽어야 한다.

```
Local Knowledge Work Bench (53개 태스크, 3회 시행) — Perplexity 자체 측정
Computer + PPLX 27B  ████████████████████████████████████ 85.4%
Computer + Qwen 27B  ██████████████████████████████████   82.6%
Pi + Qwen 27B        ████████████████████████████████     77.6%
Hermes + Qwen 27B    ██████████████████████████████       74.0%
```

Perplexity가 하네스를 짧게 유지한 방식도 구체적이다. 최소 시스템 프롬프트와 소수의 코어 툴만 상주시키고, 나머지 능력은 필요할 때 붙였다 떼는 스킬로 모듈화했다. 자주 쓰는 MCP 서버는 툴 정의가 컨텍스트를 많이 먹어서 간결한 명령줄 도구로 바꿨다. 이 판단에는 근거가 있다. Anthropic 측정으로 MCP 서버 5개를 붙이면 대화를 시작하기도 전에 약 55,000 토큰이 툴 정의로 사라진다.

#### 그래서 뭐가 달라지나

컨텍스트 윈도우가 넉넉하다는 말이 이제 통하지 않는다. Perplexity는 Qwen 3.8 27B가 262K 토큰을 표방하지만 100K를 넘기면 성능이 흔들린다고 직접 밝혔다. 별개 학술 측정도 같은 방향이다. 4bit 양자화 모델은 64K 토큰을 넘는 입력과 긴 출력이 겹치는 조건에서 성능이 최대 59%까지 떨어진다. 8bit는 전 조건 평균 손실이 0.8%다. 작은 모델을 로컬에서 쓰려면 컨텍스트를 아끼는 설계가 선택이 아니라 전제다.

| 기존 가정 | 지금의 변화 | 앞으로 |
|-----------|------------|--------|
| 모델 성능이 에이전트 성능을 결정한다 | 같은 모델이 하네스에 따라 다른 점수를 받는다 | 성능은 모델-하네스 조합 단위로 보고된다 |
| 컨텍스트가 크면 다 넣으면 된다 | 표방 용량의 40% 지점에서 품질이 꺾인다 | 온디맨드 로딩이 기본 설계가 된다 |
| 도구는 많이 붙일수록 좋다 | 도구 정의만으로 55,000 토큰이 소모된다 | 도구도 지연 로딩 대상이 된다 |

함의는 세 층으로 갈라진다.

- [조직] 모델 교체 전에 하네스 A/B를 먼저 돌린다. 같은 예산에서 정확도를 올릴 여지가 모델 업그레이드보다 크다.
- [산업] Anthropic Agent Skills 포맷을 OpenAI Codex, Google Gemini CLI, GitHub Copilot, AWS Kiro가 모두 채택했다. 하네스 계층이 표준화되면서 모델 벤더의 락인이 약해진다.
- [패러다임] 이전 가정은 "더 큰 모델을 사면 된다"였다. 새 가정은 "어떤 껍데기에 올릴지가 절반이다"이다.

단기로는 하네스 벤치마크가 모델 벤치마크와 나란히 인용된다. 중기로는 사내 하네스 표준화가 플랫폼 팀의 업무가 된다.

**행동**
- Now — 현재 쓰는 코딩 에이전트를 다른 하네스로 한 번 돌려 같은 과제 점수를 비교한다.
- Next — 자주 쓰는 사내 절차를 SKILL.md 형식으로 옮겨 상주 컨텍스트에서 뺀다.
- Later — 모델-하네스 조합 단위로 성능·비용을 기록하는 내부 대장을 만든다.

### Insight 02. 토큰 과금 0은 총비용 0이 아니다 — 손익분기는 하루 22회다

`성숙도: 과열기` · `시급도: 즉시` · `신뢰도: 높음 (1차 출처 5개 — Perplexity 제품·리서치 페이지, NVIDIA, 한국전력, arXiv)`

#### 무엇이 바뀌나

**과금은 사라지고 감가상각이 남는다.**

Perplexity는 세 페이지에서 각각 다른 표현으로 같은 말을 한다. 블로그는 "크레딧 과금 없음", 제품 페이지는 "토큰 과금 없음", 리서치 블로그는 "추론 수수료 없음"이다. 단위가 혼용되지만 뜻은 하나다. 기기에서 처리한 작업에는 사용량 요금이 붙지 않는다.

그 대신 붙는 것이 있다.

- 하드웨어. DGX Spark 4,699달러이고, 국내 예약가는 2025-07 기준 715만원으로 보도됐다. 초기 가격에서 18% 오른 이유는 128GB LPDDR5X 메모리 공급 제약이다. [NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/2-23-2026-price-change-announcement/361713)
- 구독료. Portable Computer는 Pro·Max 구독자 전용이고 별도 가격표가 없다. Pro는 월 20달러다. [Perplexity 요금 페이지](https://www.perplexity.ai/hub/pricing)
- 전기. 240W는 어댑터 정격이고 추론 실측은 60~90W다. TCO에 정격을 넣으면 전기요금이 약 3배 부풀려진다. [ServeTheHome, 2025-10-14](https://www.servethehome.com/nvidia-dgx-spark-review-the-gb10-machine-is-so-freaking-cool/4/)

Perplexity 자체 측정 수치만으로 손익분기가 나온다. Terminal Bench 2.1 기준 세 가지 경로가 있다.

| 실행 경로 | 정확도 | rollout당 API 비용 | 월 고정비 |
|-----------|--------|-------------------|-----------|
| 완전 로컬 (Qwen 3.8 27B) | 59.6% | 사실상 0 | 하드웨어 상각 + 구독 |
| 하이브리드 (로컬 + Claude Opus 5 어드바이저) | 73.0% | 0.415달러 | 하드웨어 상각 + 구독 |
| 클라우드 단독 (Claude Opus 5) | 82.4% | 0.65달러 | 0 |

본 리포트 자체 계산이다. 하드웨어 4,699달러를 3년 정액 상각하면 월 130달러, Pro 구독 20달러, 사무실 전기요금 약 2달러를 더하면 월 고정비가 약 152달러다. 하이브리드가 클라우드 단독보다 rollout마다 0.235달러를 아낀다. 152달러를 0.235달러로 나누면 월 647회, 하루 약 22회다.

> 하루 22회를 넘겨야 고정비를 회수한다. 그리고 그 대가로 정확도는 82.4%에서 73.0%로 9.4%p 내려간다.

#### 그래서 뭐가 달라지나

이 계산이 중요한 이유는 하루 22회라는 문턱이 생각보다 높기 때문이다. 에이전트 작업 한 건은 코드 챗 한 번이 아니다. Stanford Digital Economy Lab이 참여한 실측 연구는 에이전틱 코딩 태스크 하나가 평균 417만 토큰을 쓴다고 보고했다. 비용을 만드는 것은 출력이 아니라 라운드마다 반복 투입되는 입력이다. 원문은 캐싱을 켜도 그렇다고 명시한다. 이런 작업을 매일 22건 이상 돌리는 조직은 많지 않다.

반대로 그 문턱을 넘는 팀에게는 계산이 뒤집힌다. 저장소 전체 마이그레이션이나 대량 문서 요약처럼 같은 절차를 반복하는 일이 그렇다. Perplexity가 제품 페이지에서 예시로 든 것도 정확히 이 두 가지다.

한 가지 더 냉정하게 볼 대목이 있다. 무료 대안이 존재한다. 하네스만 놓고 보면 Pi는 MIT 라이선스 오픈소스이고 GitHub 스타 99,500개다. 같은 Qwen 27B에서 Perplexity 자체 평가 기준 5.0%p 뒤진다. 즉 월 20달러 구독이 하네스 층에서 방어하는 폭은 그 5.0%p다. 다만 모델까지 무료 대안으로 바꾸면 격차가 커진다. Meta가 8월에 공개한 Muse Glimmer 30B는 Apache 2.0에 4bit로 20GB 미만이지만 Terminal-Bench 2.1에서 51.7%로 Qwen3.8 27B의 79.8%에 28.1%p 뒤진다. 하드웨어에서는 AMD Strix Halo 시스템이 약 2,348달러로 FP8·FP16 추론에서 비슷한 성능을 낸다는 리뷰어 지적이 있다. Hacker News 반응이 미지근했던 이유도 여기 있다. 스레드는 20 포인트에 그쳤고 DGX Spark를 살 만큼 기술적인 사용자가 왜 비공개 오케스트레이터에 구독료를 내느냐는 지적이 나왔다.

> "Most agentic AI projects right now are early stage experiments or proof of concepts that are mostly driven by hype and are often misapplied."
>
> — Anushree Verma, Gartner Senior Director Analyst ([Gartner, 2025-06-25](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027))

함의는 이렇게 갈라진다.

- [조직] 로컬 도입 검토는 하드웨어 견적이 아니라 월간 에이전트 실행 횟수 집계에서 시작한다.
- [산업] 하네스가 무료로 풀린 시장에서 유료 구독은 정확도 우위를 제3자 재현으로 증명해야 한다. Perplexity는 아직 그것을 내놓지 않았다.
- [패러다임] 이전 가정은 "AI 비용은 사용량 요금"이었다. 새 가정은 "AI 비용은 사용량 요금과 자본 지출 사이의 선택"이다.

단기로는 하드웨어 구매가 아니라 활용률 측정이 먼저 필요하다. 중기로는 로컬-클라우드 분기 정책이 예산 항목으로 들어온다.

**행동**
- Now — 지난 30일 에이전트 실행 건수와 API 청구서를 붙여 실제 rollout 단가를 계산한다.
- Next — 하루 22회 문턱을 넘는 워크로드가 있는지 확인하고, 있다면 그 하나만 로컬로 시범 이관한다.
- Later — 하드웨어 구매 전에 무료 하네스와 오픈 웨이트 모델 조합으로 같은 워크로드를 재현해 본다.

### Insight 03. 업계 전체가 로컬-클라우드 하이브리드로 수렴했다

`성숙도: 회복기` · `시급도: 3~6개월` · `신뢰도: 높음 (1차 출처 4개 — Perplexity, Google, Microsoft, VentureBeat)`

#### 무엇이 바뀌나

**로컬이냐 클라우드냐는 이미 낡은 질문이다.**

네 회사가 같은 구조에 도착했다. 작은 모델이 기본값으로 기기에서 돌고, 무거운 판단이 필요할 때만 큰 모델로 올라간다. 차이는 그 경계를 누가 어떻게 지키느냐다.

- Perplexity는 오케스트레이터를 LLM이 아니라 결정적 코드로 짰다. 클라우드로 내용을 보내기 전 PII 분류기로 민감정보를 표시하고 사용자에게 무엇이 나가는지 보여준다. 어드바이저는 텍스트 지침만 돌려주고 기기 파일에는 접근하지 못한다.
- Google은 Gemma 4를 E2B·E4B·26B MoE·31B 덴스로 나눠 기기 등급별로 배치했다.
- Microsoft는 NPU TOPS 요건을 없앤 Foundry Local을 4월에 정식 출시하고 6월 Build 2026에서 128GB 워크스테이션을 올렸다.
- Perplexity 자신도 이 구조를 6월에 먼저 공개했다. Computex 2026에서 Intel Core Ultra Series 3와 Xeon 6+ 위에서 작업을 실시간으로 나누는 오케스트레이터를 시연했다.

에스컬레이션이 실제로 얼마나 회수하는지는 수치로 나와 있다. Perplexity 원문 표현은 "프론티어와의 격차 5분의 3을 프론티어 비용의 3분의 2로 되찾는다"이다.

```
Terminal Bench 2.1 (89개 태스크) — Perplexity 자체 측정
클라우드 단독      ████████████████████████████████ 82.4%
하이브리드         ████████████████████████████     73.0%
완전 로컬          ███████████████████████          59.6%
```

#### 그래서 뭐가 달라지나

수렴은 좋은 소식만은 아니다. 하이브리드는 두 세계의 비용을 모두 가진다. 하드웨어를 사고 구독을 유지하고 그러고도 클라우드 API를 쓴다. 대신 얻는 것이 데이터 경계의 통제권이다. 어떤 내용이 기기를 떠나는지 사용자가 보고 승인한다. 이 통제권이 값어치가 있는 조직에서만 하이브리드가 합리적이다.

기술적 한계도 분명하다. Portable Computer는 Linux에서 먼저 나왔고 Windows는 시점이 명시되지 않았다. Apple Silicon은 로드맵에 없다. 그리고 4bit Qwen 3.8 27B는 다운로드 27.6GB에 24GB RAM을 요구한다. 이 요건이 대다수 소비자 PC를 배제한다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260831/20260831_marketing_architecture_02.webp" alt="Apple AFM 3 Core Advanced 모델 아키텍처 다이어그램" />
<figcaption><em>AFM 3 Core Advanced의 스파스 구조 — 전체 가중치는 플래시에 두고 요청당 10억~40억 파라미터만 활성화한다, 출처: <a href="https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models">Apple Machine Learning Research</a></em></figcaption>
</figure>

Apple과 Perplexity의 계층 설계를 나란히 놓으면 차이가 분명하다. Apple 쪽 수치는 [Apple ML Research(2026-06-08)](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models)와 [WWDC26 Session 241](https://developer.apple.com/videos/play/wwdc2026/241/) 기준이다.

| Apple 방식 | Perplexity 방식 |
|-----------|----------------|
| 온디바이스 3B 덴스·20B 스파스(요청당 1~4B 활성) → Private Cloud Compute(32K 컨텍스트) → 외부 프론티어 | 온디바이스 27B → 사용자 승인 → 15개 이상 프론티어 |
| 기존 기기에서 그대로 동작 | 128GB 전용 기기 필요 |
| 프론티어 단을 Anthropic·Google Swift 패키지로 개방 | 오케스트레이터가 비공개 |
| 개발자가 API 키·과금을 직접 관리 | 구독에 포함 |

함의는 두 층이다.

- [산업] 온디바이스 경쟁의 축이 모델 파라미터에서 메모리로 옮겼다. DGX Spark 가격이 18% 오른 이유도, IDC가 2026년 PC 출하량을 11.3% 감소로 전망한 이유도 같은 메모리 공급난이다.
- [패러다임] 이전 가정은 "추론은 데이터센터에서 한다"였다. 새 가정은 "민감도와 연산량으로 나눠 두 곳에서 한다"이다.

단기로는 벤더 선택 기준에 "무엇이 기기를 떠나는지 보여주는가"가 추가된다. 중기로는 이 분기 판단 자체가 조달 심사 항목이 된다.

**행동**
- Now — 현재 쓰는 AI 도구가 어떤 데이터를 외부로 보내는지 목록을 만든다.
- Next — 민감 데이터가 걸린 업무 한 건을 골라 로컬 실행 가능성을 검토한다.
- Later — 하이브리드 라우팅 정책을 사내 보안 규정에 명문화한다.

### Insight 04. 국내에서 로컬 퍼스트의 구매 이유는 비용이 아니라 국외이전이다

`성숙도: 태동기` · `시급도: 3~6개월` · `신뢰도: 중간 (1차 출처 3개 — 개인정보보호위원회, 한국전력, 대한상공회의소. 국내 도입 통계가 2024-08 조사로 오래됐다)`

#### 무엇이 바뀌나

**국내에서 로컬이 팔리는 이유는 요금이 아니라 법이다.**

개인정보보호법 제28조의8은 개인정보의 국외 제공·처리위탁·보관을 원칙적으로 금지한다. 허용 경로는 다섯 가지인데, 해외 클라우드 LLM API를 별도 동의 없이 쓸 수 있는 현실적 통로는 사실상 하나다. 계약 이행에 필요한 처리위탁·보관으로 보고 처리방침에 공개하거나 통지하는 경우다.

개인정보보호위원회가 2025-08-22 낸 생성형 AI 안내서는 이 문제를 구체적 사례로 다룬다. 통화 녹음·요약 서비스가 서비스형 LLM을 호출할 때 통화 내용의 국외이전이 발생한다는 지적이다. 2023년 개정으로 과징금 상한이 전체 매출액의 3% 이하로 상향됐고 제28조의9에 국외이전 중지명령권이 신설됐다.

금융권은 문이 조금 열렸다. 2026-04-20 전자금융감독규정 시행세칙 개정으로 금융보안원 평가를 통과한 SaaS는 혁신금융서비스 심사 없이 내부 업무망에서 쓸 수 있다. 다만 해외 리전 SaaS에 그대로 적용되는지는 확인되지 않았다.

국내 도입 실태는 이 규제 환경과 맞물려 있다. 대한상공회의소와 산업연구원이 500개 기업을 조사한 결과, AI 필요 인식은 78.4%인데 실제 도입은 30.6%다. 중소기업은 28.7%에 그친다. 미도입 사유 2위가 비용 부담 23.1%다. 다만 이 조사는 2024년 8월에 실시됐고, 2026년 8월 현재 이보다 최신인 공식 통계를 찾지 못했다.

#### 그래서 뭐가 달라지나

여기서 국내 특유의 함정이 하나 있다. 전기요금 누진제다. 고성능 GPU 워크스테이션 한 대를 시스템 전체 1,000W로 잡고 24시간 돌리면 월 720kWh다. 이 사용량이 가정 전기에 얹히면 400kWh 초과분에 주택용 3구간 단가 kWh당 307.3원이 붙는다. 부가세 10%와 전력산업기반기금 3.7%는 별도다. 같은 기기를 사무실에 두면 초과분 단가가 일반용 저압 여름 요금 132.4원이다. 놓는 자리 하나로 초과분 단가가 2.3배 갈린다. 1인 사업자나 프리랜서가 집에서 로컬 AI를 돌릴 때 계산에서 빠지기 쉬운 항목이다.

단, DGX Spark는 사정이 다르다. 추론 실측이 60~90W이므로 하루 8시간 가동해도 월 20kWh 수준이다. 전기요금은 사실상 변수가 아니다. 이 구분을 흐리면 판단이 틀어진다.

| 비교 축 | 클라우드 API | 로컬 실행 |
|---------|-------------|-----------|
| 개인정보 국외이전 | 제28조의8 경로 확보 필요 | 발생하지 않음 |
| 비용 성격 | 변동비, 사용량에 비례 | 고정비, 초기 자본 지출 |
| 성능 | Terminal Bench 2.1 82.4% (Perplexity 자체 평가) | 완전 로컬 59.6% (동일 자체 평가) |
| 감사 대응 | 처리방침 공개·통지 필요 | 기기 내 로그로 완결 |
| 진입 문턱 | 신용카드 | 4,699달러 하드웨어 (국내 예약가 715만원 기준) |

함의는 세 층으로 갈라진다.

- [조직] 법무·개인정보 담당자가 AI 도구 선정 초기부터 들어와야 한다. 도입 후 국외이전 경로를 뒤늦게 맞추는 비용이 더 크다.
- [산업] 국내에서 로컬 퍼스트의 1차 시장은 개발자가 아니라 규제 산업이다. 금융, 의료, 법률, 공공 조달이 그렇다.
- [패러다임] 이전 가정은 "AI 도입의 걸림돌은 비용과 인력"이었다. 새 가정은 "데이터가 어디에 머무는지가 도입 가능 여부를 먼저 가른다"이다.

단기로는 규제 산업에서 온프렘 소형 모델 검토가 늘어난다. 중기로는 국외이전 없는 구성이 조달 요구사항으로 명문화된다.

**행동**
- Now — 현재 쓰는 AI 서비스의 데이터 처리 위치와 처리방침 기재 여부를 점검한다.
- Next — 개인정보가 포함되는 업무 한 건을 골라 국외이전 경로를 문서로 확정하거나 로컬로 옮긴다.
- Later — 규제 대응 비용까지 포함한 총비용으로 로컬과 클라우드를 다시 비교한다.

**왜 진짜 중요한가**

네 인사이트를 관통하는 것은 비용이 사라지지 않는다는 사실이다. 하네스를 잘 짜면 같은 모델로 더 많은 일을 하지만 설계 비용이 든다. 로컬로 옮기면 토큰 요금이 사라지지만 자본 지출과 성능 하락이 들어선다. 국외이전을 피하면 규제 비용이 줄지만 진입 문턱이 700만원대다. 어느 선택도 공짜가 아니다.

다음 섹션에서는 이 네 갈래가 서로를 어떻게 밀고 당기는지 본다.

---

## 05. Cross-Trend Analysis — 네 신호가 서로에게 하는 일

이 섹션이 답하는 질문은 이것이다. 네 인사이트를 한 문장으로 묶으면 무엇인가.

강화 관계가 둘 있다. 하네스 설계 기법이 좋아질수록(Insight 1) 작은 로컬 모델의 실용 구간이 넓어져서 손익분기가 낮아진다(Insight 2). 그리고 국외이전 규제가 조여질수록(Insight 4) 성능이 낮아도 로컬을 택할 이유가 생겨 하이브리드 수요가 커진다(Insight 3).

상쇄 관계도 둘이다. 하네스가 표준화되고 오픈소스로 풀릴수록(Insight 1) Perplexity가 구독료로 방어할 수 있는 폭이 줄어든다(Insight 2). 그리고 업계 전체가 하이브리드로 수렴할수록(Insight 3) 완전 로컬이라는 차별점 자체가 희석된다. Apple, Google, Microsoft가 모두 같은 구조를 이미 제공한다.

메모리가 이 네 갈래를 묶는 물리적 제약이다. DGX Spark 대역폭 273 GB/s가 토큰 생성의 병목이다. 같은 기기의 gpt-oss-120b 측정치가 초당 38.6 토큰(HardwareCorner)과 14.5 토큰(ServeTheHome)으로 갈리는데, 비교 대상인 RTX 3090 세 장 구성은 124.0 토큰을 낸다. 가격이 18% 오른 이유도 메모리 공급난이고, IDC가 2026년 PC 출하 감소를 전망하는 이유도 같다.

**숨은 메타 테제: 로컬 퍼스트는 AI 비용을 없애는 전략이 아니라 비용의 성격을 변동비에서 고정비로 바꾸는 회계적 선택이다.**

그래서 이 결정은 기술 부서가 아니라 재무와 법무가 함께 내려야 한다. Harvard Business Review가 AI를 소프트웨어 구매가 아니라 조직 설계 문제로 다루라고 한 것과 같은 이야기다.

> "The corporate AI era is on the verge of a massive shift. Currently, organizations are effectively being paid to adopt AI."
>
> — Stacia Garr, RedThread Research 공동창업자 ([Harvard Business Review, 2026-08-17](https://hbr.org/2026/08/how-to-respond-to-the-coming-ai-cost-shock))

**왜 진짜 중요한가**

벤더 보조금이 걷히면 변동비가 오른다. 그때 고정비로 미리 갈아탄 조직은 예측 가능한 비용 구조를 갖는다. 반대로 활용률이 낮은데 하드웨어를 산 조직은 감가상각만 떠안는다. 판단의 갈림길은 성능도 프라이버시도 아니고 활용률이다.

다음 섹션에서는 역할별로 무엇을 준비할지 정리한다.

---

## 06. Strategic Implications — 역할별 준비 사항

이 섹션이 답하는 질문은 하나다. 내 자리에서 이번 분기에 무엇을 결정해야 하나.

**경영**

로컬 도입을 하드웨어 구매 결정으로 다루지 않는다. 먼저 답해야 할 것은 우리 조직의 월간 에이전트 실행 횟수와 그중 민감 데이터가 걸린 비율이다. 이 두 숫자가 없으면 어떤 계산도 추정이다. Gartner가 에이전틱 AI 프로젝트 취소 1순위 사유로 비용 급증을 꼽은 이유가 여기 있다. 동일한 H100 자체 배포에서도 요청률 가정 하나로 백만 출력 토큰당 실효 단가가 최대 36배 벌어진다.

**제품**

하네스 계층을 벤더 종속 지점으로 인식한다. Agent Skills 포맷이 47개 클라이언트에서 지원되므로 절차 지식을 이 형식으로 축적하면 모델과 하네스를 갈아탈 때 자산이 남는다. 반대로 특정 오케스트레이터의 비공개 설정에 절차를 묻어두면 이전 비용이 커진다.

**마케팅**

로컬 퍼스트를 프라이버시 메시지로만 쓰지 않는다. 국내 구매자에게 실제로 작동하는 문구는 개인정보보호법 제28조의8 대응이라는 구체적 근거다. 다만 로컬이 성능을 낮춘다는 사실을 숨기면 도입 후 신뢰를 잃는다. Perplexity 자체 평가 기준으로 완전 로컬은 클라우드 단독보다 22.8%p 낮고, 제3자 재현은 아직 없다. 이 조건까지 먼저 말하고 그럼에도 왜 값어치가 있는지를 설명하는 편이 낫다.

**왜 진짜 중요한가**

세 역할이 각자 다른 숫자를 본다. 경영은 활용률, 제품은 이식성, 마케팅은 규제 근거다. 이 셋이 맞물리지 않으면 도입은 파일럿에서 멈춘다. MIT Project NANDA가 보고한 95% 실패는 모델 품질이 아니라 접근 방식의 문제였다. 정확히는 취약한 워크플로, 컨텍스트 학습 부재, 현업 미정렬이었다.

---

## 07. Watch List — 다음 리포트까지 볼 것

| 신호 | 확인 지표 | 임계값 | 확인 시점 |
|------|----------|--------|----------|
| Portable Computer 벤치마크의 제3자 재현 | Artificial Analysis 또는 Terminal-Bench 4.0 보드 등재 | 무료 하네스 대비 5%p 이상 우위 재현 | 2026-Q4 |
| Windows 지원 실제 출시 | Perplexity 공식 릴리스 노트 | 2026년 내 출시 여부 | 2026-Q4 |
| Perplexity 하네스 오픈소스화 | GitHub 저장소 공개 | 하네스 코드 공개 여부. 현재 공개 약속은 평가 벤치마크뿐 | 2027-Q1 |
| 메모리 공급난 해소 | DGX Spark 가격 및 AI PC 출하량 | 가격이 4,000달러 아래로 회귀하는지 | 2027-Q1 |
| 국내 AI 도입 통계 갱신 | 대한상의·NIA·과기정통부 신규 조사 | 2026년 기준 조사 발표 여부 | 2026-Q4 |
| 금융보안원 평가 SaaS 목록의 해외 리전 비중 | 금융보안원 공개 목록 | 해외 리전 LLM 비중 30% 도달 여부 | 2027-Q2 |

### 전망

**전망 1 — 2027-Q2까지 비공개 유료 하네스 단독 판매 모델은 축소된다.** 확률은 가능성 높음(60% 초과)으로 본다. 근거는 Pi가 MIT 라이선스로 99,500 스타를 모았고 Meta가 로컬 에이전트용 30B 모델을 Apache 2.0으로 풀었다는 점이다. 기각 조건은 명확하다. 2027-Q2까지 Portable Computer가 하네스를 계속 비공개로 유지하면서 제3자 재현 벤치마크에서 무료 하네스 대비 10%p 이상 우위를 입증하면 이 전망은 틀린다.

**전망 2 — 2026-Q4까지 로컬 27~35B 최상위 모델과 프론티어의 Terminal-Bench 계열 격차가 10점 이내로 유지된다.** 확률은 가능성 높음(60% 초과)이다. 현재 최상위는 Qwen3.8 27B 하나이고 격차는 9.7점이다. 이 급 전체가 그런 것은 아니다. 같은 크기대에서 Muse Glimmer 30B는 51.7%, Nemotron 3.5 Lightning은 24.3%로 내부 편차가 프론티어와의 격차만큼 크다. 기각 조건은 최상위 모델 기준 격차가 15점 이상으로 벌어지는 경우다.

**전망 3 — 2027-Q4까지 국내 규제 산업에서 온프렘 소형 모델 검토가 클라우드 API 검토를 앞선다.** 확률은 시나리오(60% 미만)다. 근거는 개인정보보호법 제28조의8 경로 제약과 금융권 망분리 완화의 적용 범위 불확실성이다. 기각 조건은 금융보안원 평가 통과 SaaS 목록에서 해외 리전 LLM 비중이 30%를 넘는 경우다.

**회고 면제 사유**: 이 주제로는 첫 발행이라 검증할 이전 예측이 없다. 다음 분기 재방문 시 위 세 전망을 회고 표로 검증한다.

---

## 08. Sources & Methodology

### 수집·검증 방식

2026-08-31 하루 동안 네 개 트랙을 병렬로 돌렸다. Perplexity 1차 공식 문서 4건은 원문을 직접 읽었다. 라이브 요청이 차단되어 Wayback Machine 원본 스냅샷(2026-08-26·08-27)으로 대체했다. 온디바이스 AI 경쟁 구도는 Apple·Google·Microsoft·NVIDIA 공식 발표와 시장조사 기관 자료로 확인했다. 로컬 LLM 생태계와 벤치마크는 GitHub API, Hugging Face API, 각 리더보드 원본에서 직접 조회했다. 비용 구조와 규제는 권위 기관 리포트, 공식 가격 페이지, 국내 법령·공공 통계로 맞췄다.

수집 항목 56건이 전부 검증을 통과했다(통과율 100%). 소스 신뢰도 감사 결과 차단(block) 대상은 0건이다.

| Tier | 정의 | 건수 | 비율 |
|------|------|------|------|
| Tier 0 | 권위 기관·AI 기업 공식 | 22 | 39.3% |
| Tier 1 | 주요 테크 미디어 | 3 | 5.4% |
| Tier 2 | 학술·연구 기관 | 7 | 12.5% |
| 미분류 | 벤더 1차 문서, 국내 공공, 커뮤니티 | 24 | 42.9% |
| **공신력 합계 (Tier 0~2)** | | **32** | **57.1%** |

버킷별 분포는 정량 24건, 공식 17건, 독립 검증 12건, 커뮤니티 3건이다. 커뮤니티 출처는 정성 신호로만 인용했고 수치 주장에는 쓰지 않았다.

### 이 리포트가 바로잡은 것

리서치 과정에서 널리 유통되는 수치 세 개가 틀렸음을 확인했다.

- 이 리포트의 초기 작업 지시서에 있던 "3bit 양자화 17.4GB"는 공식 문서와 다르다. 제품 페이지는 4bit 양자화, 다운로드 27.6GB, 필요 메모리 24GB로 적는다. 언론이 쓴 "24GB VRAM"도 원문 표현이 아니다.
- 추론 비용 280배 하락은 Stanford HAI AI Index 2025년판 수치다. 2026년판에는 해당 시계열이 없다. 2026년판 근거로 인용하면 틀린다.
- MIT의 95% 수치는 기업의 95%가 AI에 실패했다는 뜻이 아니다. 공식 파일럿 중 측정 가능한 재무 수익을 내지 못한 비율이다. 같은 보고서가 직원의 비공식 AI 사용은 기업의 90%에서 일어난다고 보고한다.

Perplexity가 언론 보도와 다르게 표기한 대목도 있다. 공식 제품 페이지는 "24GB RAM"으로 적고 "24GB VRAM"이라고 쓰지 않는다. Windows 지원 시점도 원문은 "coming soon"이며 9월이라는 시점은 언론 보도에만 있다. Enterprise 플랜 지원 여부는 어느 공식 페이지에도 없다.

### 알려진 한계

Perplexity가 제시한 모든 벤치마크는 자체 평가이고 제3자 재현이 없다. 비교 대상인 Pi와 Hermes도 Perplexity가 직접 실행해 측정했다. 국내 기업 AI 도입 통계는 2024년 8월 조사가 최신이라 2026년 현재 상태를 정확히 반영하지 못한다. DGX Spark 국내 판매가는 2025-07 예약가만 확인됐고 현재가는 확인하지 못했다.

### Glossary

| 용어 | 뜻 |
|------|-----|
| 하네스 (harness) | 모델을 감싸고 실제 업무를 수행하게 만드는 소프트웨어 층. 도구 호출·반복·중단을 관리한다. 어휘 자체가 2026년 초에 굳어진 신생어이고 최초 귀속은 논쟁 중이다 |
| 오케스트레이터 (orchestrator) | 작업을 쪼개고 순서를 정하고 어디서 실행할지 결정하는 부분. Perplexity는 이것을 LLM이 아닌 결정적 코드로 구현했다 |
| 양자화 (quantization) | 모델 가중치를 낮은 비트로 압축해 메모리 사용량을 줄이는 기법. 4bit는 짧은 컨텍스트에서 손실이 작지만 긴 입력에서 무너진다 |
| 통합 메모리 (unified memory) | CPU와 GPU가 같은 메모리를 나눠 쓰는 구조. 큰 모델을 올릴 수 있지만 대역폭이 병목이 된다 |
| 에스컬레이션 (escalation) | 로컬 모델이 감당하지 못하는 판단을 클라우드 프론티어 모델로 올려 보내는 것 |
| rollout | 에이전트가 과제 하나를 처음부터 끝까지 시도하는 1회분 실행 |
| MCP (Model Context Protocol) | 모델을 외부 데이터·도구에 연결하는 개방 규격. 2024-11 공개됐다 |
| PII (Personally Identifiable Information) | 개인을 식별할 수 있는 정보 |
| TOPS (Tera Operations Per Second) | 초당 1조 회 연산. NPU 성능 표기 단위 |
| TCO (Total Cost of Ownership) | 구매가뿐 아니라 전력·유지·감가상각까지 포함한 총소유비용 |

### 출처

**Perplexity 1차 문서**
- [Introducing Portable Computer for local-first AI](https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai) — 2026-08-25
- [A Local-First Agent for Private and Cost-Effective Knowledge Work](https://www.perplexity.ai/hub/blog/a-local-first-agent-for-private-and-cost-effective-knowledge-work) — 2026-08-25
- [Portable Computer 제품 페이지](https://www.perplexity.ai/hub/products/portable-computer)
- [Securing agents across Perplexity's client endpoints with Numbat](https://research.perplexity.ai/articles/securing-agents-across-perplexity%E2%80%99s-client-endpoints-with-numbat) — 2026-07-29

**권위 기관**
- [Gartner — AI 지출 47% 성장 전망](https://www.gartner.com/en/newsroom/press-releases/2026-05-19-gartner-forecasts-worldwide-ai-spending-to-grow-47-percent-in-2026) — 2026-05-19
- [Gartner — 에이전틱 AI 프로젝트 40% 취소 전망](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) — 2025-06-25
- [Gartner — Hype Cycle for Agentic AI 2026](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai)
- [McKinsey — The State of AI 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) — 2026-08-25
- [Harvard Business Review — How to Respond to the Coming AI Cost Shock](https://hbr.org/2026/08/how-to-respond-to-the-coming-ai-cost-shock) — 2026-08-17
- [Stanford HAI — 2026 AI Index Report](https://hai.stanford.edu/ai-index/2026-ai-index-report) — 2026-04
- [Stanford HAI — AI Index Report 2025](https://hai-production.s3.amazonaws.com/files/hai_ai_index_report_2025.pdf) — 2025-04
- [Forrester — 2026 Technology & Security Predictions](https://investor.forrester.com/news-releases/news-release-details/forresters-2026-technology-security-predictions-ais-hype-fades-0) — 2025-10-28
- [MIT Project NANDA — The GenAI Divide](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf) — 2025-07

**학술 실측**
- [How Do AI Agents Spend Your Money?](https://arxiv.org/abs/2604.22750) — 2026-04-29
- [Beyond Per-Token Pricing](https://arxiv.org/abs/2606.11690) — 2026-06-10
- [Harness-Bench](https://arxiv.org/html/2605.27922v1) — 2026-05-27
- [Holistic Agent Leaderboard](https://arxiv.org/html/2510.11977v1) — 2025-10-13
- [양자화 롱컨텍스트 성능 저하 측정](https://arxiv.org/abs/2505.20276) — 2025-05-26
- [SWE-agent: Agent-Computer Interfaces](https://arxiv.org/abs/2405.15793) — 2024-05-06
- [METR — scaffolding 정의](https://metr.org/blog/2023-08-01-new-report/) — 2023-07-31

**벤더 공식·벤치마크**
- [NVIDIA DGX Spark 제품 페이지](https://www.nvidia.com/en-us/products/workstations/dgx-spark/)
- [NVIDIA Developer Forums — 가격 변경 공지](https://forums.developer.nvidia.com/t/2-23-2026-price-change-announcement/361713) — 2026-02-23
- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — 2025-09-29
- [Anthropic — Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) — 2025-10-16
- [Anthropic — Advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use) — 2025-11-24
- [Anthropic — Harness design for long-running apps](https://anthropic.com/engineering/harness-design-long-running-apps) — 2026-03-24
- [Anthropic 공식 가격](https://platform.claude.com/docs/en/about-claude/pricing)
- [OpenAI 공식 API 가격](https://developers.openai.com/api/docs/pricing)
- [Apple ML Research — Introducing the Third Generation of Apple's Foundation Models](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models) — 2026-06-08
- [Apple Developer — WWDC26 Session 241](https://developer.apple.com/videos/play/wwdc2026/241/) — 2026-06
- [Google — Gemma 4](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) — 2026-04-02
- [Microsoft — Foundry Local GA](https://devblogs.microsoft.com/foundry/foundry-local-ga/) — 2026-04-09
- [Microsoft Build 2026 recap](https://developer.microsoft.com/blog/build-recap/) — 2026-06-08
- [Hugging Face — Muse Glimmer 30B](https://huggingface.co/blog/muse-glimmer) — 2026-08-10
- [Hugging Face — Qwen3.8-27B 모델 카드](https://huggingface.co/Qwen/Qwen3.8-27B) — 2026-08-14
- [Hugging Face — Harness, Scaffold, and the AI Agent Terms Worth Getting Right](https://huggingface.co/blog/agent-glossary) — 2026-05-25
- [Artificial Analysis — Terminal-Bench v2.1](https://artificialanalysis.ai/evaluations/terminalbench-v2-1)
- [Terminal-Bench 공식 리더보드](https://www.tbench.ai/leaderboard)

**미디어·커뮤니티**
- [VentureBeat — Perplexity Portable Computer](https://venturebeat.com/infrastructure/perplexity-partners-with-nvidia-to-launch-portable-computer-a-fully-local-ai-agent-with-zero-token-costs) — 2026-08-25
- [VentureBeat — Perplexity Computex 2026 하이브리드 추론](https://venturebeat.com/ai/perplexity-intel-computex-2026-hybrid-inference) — 2026-06-02
- [The Register — Now Perplexity is trying to get into the local AI action](https://www.theregister.com/ai-and-ml/2026/08/26/now-perplexity-is-trying-to-get-into-the-local-ai-action/5292449) — 2026-08-26
- [TechCrunch — Ollama raises $65M](https://techcrunch.com/2026/07/09/popular-open-source-ai-developer-tool-ollama-raises-65m-grows-to-nearly-9m-users/) — 2026-07-09
- [ServeTheHome — NVIDIA DGX Spark Review](https://www.servethehome.com/nvidia-dgx-spark-review-the-gb10-machine-is-so-freaking-cool/4/) — 2025-10-14
- [Hacker News 스레드](https://news.ycombinator.com/item?id=49439535) — 2026-08-25
- [Pi — 오픈소스 미니멀 에이전트 하네스](https://pi.dev)
- [Counterpoint Research — AI Advanced PC 전망](https://counterpointresearch.com/en/reports/ai-advanced-pcs-to-surpass-half-of-global-shipments-in-2026) — 2025-09-08
- [IDC — PC 및 AI 인프라 전망](https://www.idc.com/promo/pcdforecast/) — 2026-06-08
- [Flavio Copes — Running LLMs locally vs paying for an API](https://flaviocopes.com/local-llm-vs-api-cost/) — 2026-07-27

**국내 공공·법령**
- [대한상공회의소·산업연구원 — 국내기업 AI 기술 활용 실태조사](https://www.korcham.net/nCham/Service/Economy/appl/KcciReportDetail.asp?SEQ_NO_C010=20120938915) — 2024-08-29
- [과기정통부·SPRi — 2024년 인공지능산업 실태조사](https://spri.kr/posts/view/23852?code=stat_sw_ai_reports) — 2025-05-02
- [개인정보보호위원회 — 생성형 AI 개발·활용을 위한 개인정보 처리 안내서](https://www.privacy.go.kr/front/bbs/bbsView.do?bbsNo=BBSMSTR_000000000049&bbscttNo=20836) — 2025-08-22
- [한국전력공사 전기요금표](https://cyber.kepco.co.kr/ckepco/front/jsp/CY/E/E/CYEEHP00101.jsp)
- [ZDNet Korea — 금융권 망분리 규제 완화](https://zdnet.co.kr/view/?no=20260420161504) — 2026-04-20
- [Council of the EU — Digital Omnibus on AI](https://www.consilium.europa.eu/en/press/press-releases/2026/05/07/artificial-intelligence-council-and-parliament-agree-to-simplify-and-streamline-rules/) — 2026-05-07

<!-- nav-start -->
---

← [이전 2026-08-28](<20260828-AI-심층분석-ponytail-overengineering-guardrail>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-09-02](<20260902-AI-심층분석-aside-ai-브라우저>) →
<!-- nav-end -->
