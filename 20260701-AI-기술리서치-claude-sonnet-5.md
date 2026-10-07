# Claude Sonnet 5 — effort 다이얼이 Sonnet·Opus 티어를 하나로 합치다

*📅 2026-07-01 · 🏷️ tech-research*

---

## 1. Executive Summary

**Sonnet 5는 스티커 가격을 낮췄지만, effort를 올리면 작업당 비용이 Opus 4.8을 넘어선다.** Anthropic이 2026-06-30 공개한 Claude Sonnet 5는 중간 티어에 Opus급 에이전트 능력을 담았고, low~max 5단계 effort 다이얼로 Sonnet과 Opus의 경계를 하나의 비용-성능 곡선으로 합쳤다 [S-01][S-04].

**상황**: Sonnet 5는 가장 에이전트적인 Sonnet으로, 계획·도구 사용·자율 실행에서 이전 Sonnet을 크게 넘어섰다 [S-01].
**판단**: 티어 선택("Sonnet이냐 Opus냐")이 effort 선택("얼마나 깊게 = 작업당 얼마")으로 바뀌었다 [S-04][S-05].
**액션**: low·medium은 Sonnet 5로 값을, high·xhigh는 Opus 4.8과 작업당 비용을 비교해 고른다 [S-05][S-07].
**신뢰도**: 높음 — 1차 출처(Anthropic 공식 announcement·System Card·docs) 다수 + 독립 벤치마크(Artificial Analysis). 단 announcement의 벤치마크는 이미지라 수치는 System Card·집계처 기준 [S-02][S-05].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 출처 |
|------|------|--------------|-----|------|
| SWE-bench Verified (코딩) | 85.2% | 신규 SOTA급 | 8 | [S-02] |
| SWE-bench Pro | 63.2% | +5.1pp (vs 4.6 58.1) | 8 | [S-02] |
| OSWorld-Verified (컴퓨터 사용) | 81.2% | +2.7pp (vs 4.6 78.5) | 8 | [S-02] |
| GDPval-AA v2 (Elo) | 1618 | Sonnet 최초로 Opus 4.8(1615) 초과 | 8 | [S-07] |
| 작업당 비용(Intelligence Index) | $2.29 | Opus 4.8 $1.99보다 +15% | 8 | [S-05] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| 출시가(~8/31) / 표준가 | $2·$10 / $3·$15 (input·output, 1M tok) | [S-01] |
| 기본 모델 적용 | Free·Pro 기본, Max·Team·Enterprise·Claude Code·API | [S-01] |

**Top Findings**

- Sonnet 5는 effort 5단계(low·medium·high·xhigh·max)를 제공하고 기본은 high, xhigh는 Sonnet 최초다 [S-04].
- 새 토크나이저로 같은 입력이 약 30%(1.0~1.35배) 더 많은 토큰이 되며, 출시가는 이를 상쇄해 "비용 중립"으로 설계됐다 [S-01][S-08].
- 안전성은 4.6 대비 크게 개선(악성 요청 거부율 76.6%→92.4%, 아첨 거짓말률 최저 3.1%)됐으나, 환각·정렬 일부 지표는 Opus 4.8보다 뒤진다 [S-02].
- GDPval-AA에서 Sonnet이 처음으로 Opus를 앞섰지만, 작업당 실비용은 Sonnet 5가 Opus 4.8보다 비싸다는 역설이 핵심 논쟁이다 [S-05][S-07].

### Key Insights

- **[연구]** effort 다이얼이 티어 taxonomy를 연속 곡선으로 바꾼다 — 세 벤더(Anthropic·OpenAI·Google) 모두 effort/thinking 다이얼을 노출한다 [S-04][S-10][S-11].
- **[엔지니어링]** 같은 텍스트가 토큰 30% 늘고 고effort는 턴이 최대 6배라, 비용은 스티커가 아니라 effort·토큰이 정한다 [S-05][S-08].
- **[조직]** 모델 선택 기준이 "Sonnet/Opus"에서 "작업 난도별 effort 예산"으로 이동한다 — Opus가 대부분 워크로드에서 선택 사항이 된다 [S-05][S-06].

## 2. Background & Context

### 2-1. Sonnet 5는 중간 티어에 Opus급 에이전트를 담은 모델이다

**Claude Sonnet 5란 계획·도구 사용·자율 실행을 중간 가격에 제공하는 Anthropic의 에이전트형 모델이다.** 공식 소개는 "몇 달 전만 해도 더 크고 비싼 모델이 필요했던 수준의 자율 실행을, 브라우저·터미널 도구를 쓰며 해낸다"고 규정한다 [S-01]. 스스로 계획을 세우고, 시키지 않아도 출력을 자체 점검하며, 이전 Sonnet이 중간에 멈추던 복잡한 작업을 끝까지 수행한다 [S-01]. API 이름은 `claude-sonnet-5`, 1M 토큰 컨텍스트, 최대 출력 128K, `claude-sonnet-4-6`의 drop-in 교체다 [S-03].

### 2-2. effort 다이얼과 새 토크나이저가 등장 맥락이다

**티어를 나누던 시대에서 다이얼을 돌리는 시대로 넘어갔다.** 시간선은 다음과 같다.

- 2026-04: OpenAI GPT-5.5 출시($5/$30, effort 티어) [S-10]
- 2026-05: Google Gemini 3.5 Flash(I/O, $1.50/$9, thinking level) [S-11]
- 2026-06-12~16: Kimi K2.7-Code·GLM-5.2 등 오픈 모델이 저가·고성능으로 압박 [S-12][S-13]
- 2026-06-30: Claude Sonnet 5 — Sonnet에 xhigh effort 신설, Free·Pro 기본 [S-01][S-04]

**왜 진짜 중요한가**: 세 주요 벤더가 모두 effort/thinking 다이얼을 노출한 시점에 Sonnet 5가 나왔다 [S-10][S-11]. 이는 우연이 아니라 "모델 이름"이 아니라 "얼마나 깊게 = 얼마"가 선택 축이 됐다는 공통 신호다. 다음 절은 그 다이얼의 메커니즘을 분해한다.

## 3. Technical Deep Dive — effort가 토큰·턴·비용을 한 다이얼로 묶는다

**effort는 하드 예산이 아니라 텍스트·도구호출·사고 전반의 토큰 지출을 조절하는 다이얼이다.**

### 3-1. 핵심 메커니즘 — 5단계 effort와 적응형 사고

effort는 low·medium·high·xhigh·max 5단계이며, Sonnet 5 기본값은 high(파라미터 생략과 동일), xhigh는 Sonnet 4.6엔 없던 신설 단계다 [S-04]. 낮은 effort는 도구 호출이 적고 출력이 짧으며, 높은 effort는 도구를 더 부르고 행동 전 계획을 명시한다 [S-04]. Sonnet 5는 적응형 사고가 기본 on이라, 수동 확장 사고(`budget_tokens`)나 비기본 샘플링(temperature 등)을 지정하면 400 오류가 난다 [S-04].

```
        [ 사용자 요청 + effort=low..max ]
                     │
        ┌────────────▼─────────────┐
        │  적응형 사고(기본 on)     │  effort↑ → 사고·계획 토큰↑
        └────────────┬─────────────┘
                     ▼
        [ 도구 호출 루프 (브라우저·터미널·코드) ]
          effort low  = 도구 적게·짧게
          effort max  = 턴 최대 6배(vs low), 계획 명시
                     │
                     ▼
        [ 자체 출력 점검 → 완료 ]
   비용 = (입력·출력·사고·도구 토큰) × 단가 × 토크나이저 배수(≈1.3×)
```

**Quotable**: effort는 예산이 아니라 지출 성향을 바꾸는 다이얼이다.

### 3-2. 분류 체계 — effort로 하나가 된 Sonnet·Opus 곡선

**핵심 분기는 모델 티어가 아니라 effort 수준이다.** Anthropic 문서는 "medium effort Sonnet 5 ≈ high effort Sonnet 4.6"으로 규정하고, announcement은 "고effort는 일부 작업에서 Opus 4.8을 따라잡는다"고 밝힌다(정성 표현, 수치 표는 없음) [S-04][S-01]. 즉 Sonnet 5와 Opus 4.8은 별개 티어가 아니라, effort로 이동하는 한 곡선 위 두 점이 됐다 [S-05]. 같은 흐름이 GPT-5.5(effort 티어)·Gemini(thinking level)에도 있다 [S-10][S-11].

### 3-3. 구현 고려사항 — 토크나이저 30% 증가가 숨은 비용이다

**단가는 그대로여도 토큰 수가 늘어 같은 작업이 더 비싸진다.** 새 토크나이저는 같은 입력을 약 1.0~1.35배(문서 기준 평균 약 30%) 더 많은 토큰으로 만든다 [S-01][S-08]. 여기에 effort가 올라가면 작업당 출력 토큰이 4.6 대비 약 40% 늘고, 지식 작업 에이전트 턴이 약 3배, max는 low의 약 6배가 된다 [S-05]. 그래서 Anthropic은 Chat·Cowork·Claude Code·플랫폼의 레이트 리밋을 상향했다 [S-08].

**왜 진짜 중요한가**: 비용을 정하는 건 스티커 가격이 아니라 토큰·effort·토크나이저 배수의 곱이다 [S-05][S-08]. 도입 측은 "$2/$10"만 보고 예산을 잡으면 안 되고, 실제 워크로드의 effort·턴 수로 작업당 비용을 재야 한다. 다음 절은 그 비용을 벤치마크와 함께 본다.

## 4. Benchmarks & Evaluation — 능력은 앞서고, 작업당 비용은 역전된다

**벤치마크는 Sonnet 5의 우위를, 비용 지표는 Opus 4.8의 우위를 보인다.**

### 4-1. 능력 벤치마크 (System Card, max effort·5회 평균)

| 벤치마크 | Sonnet 5 | Sonnet 4.6 | GPT-5.5 | Gemini 3.5 Flash | 출처 |
|----------|----------|-----------|---------|------------------|------|
| SWE-bench Pro | 63.2 | 58.1 | 58.6 | 55.1 | [S-02] |
| Terminal-Bench 2.1 | 80.4 | 67.0 | 83.4(Codex) | 76.2 | [S-02] |
| BrowseComp | 84.7~86.6 | 76.2 | 84.4 | – | [S-02] |
| OSWorld-Verified | 81.2 | 78.5 | 78.7 | 78.4 | [S-02] |
| HLE (도구 사용) | 57.4 | 46.8 | 52.2 | – | [S-02] |
| GDPval-AA v2 (Elo) | 1618 | 1395 | 1509 | 1357 | [S-02][S-07] |

SWE-bench Verified는 별도로 85.2%다 [S-02]. GDPval-AA에서 Sonnet 5(1618)가 Opus 4.8(1615)을 근소하게 넘어, Sonnet이 처음으로 Opus를 앞선 벤치마크가 됐다 [S-07]. 단 SWE-bench Pro는 Opus 4.8이 69.2로 여전히 앞선다 [S-07].

### 4-2. 비교 매트릭스 — effort별 비용·성능 트레이드오프

| 접근 | 작업당 비용 | 지능 지수 | 강점 | 약점 | 선택 시점 | 출처 |
|------|------------|----------|------|------|----------|------|
| Sonnet 5 low·medium | 낮음(medium≈4.6 high) | 준수 | 값·속도 | 최고난도 부족 | 일상 보조·대량 | [S-04][S-05] |
| Sonnet 5 high(기본) | $2.29/작업 | 53(=GPT-5.5 high) | 균형 | 4.6 대비 토큰↑ | 표준 에이전트 | [S-05] |
| Sonnet 5 xhigh·max | Opus 초과 가능 | 최고 | 최난도 코딩 | Opus보다 비쌈 | 드문 고난도 | [S-07] |
| Opus 4.8 | $1.99/작업 | 최상위 | 최난도·저환각 | 스티커가 높음 | 고effort 대안 | [S-05] |

**왜 다른가**: Sonnet 5는 스티커가 낮지만, 고effort에서 토큰·턴이 급증해 작업당 실비용이 Opus 4.8을 넘는다 — Artificial Analysis 측정으로 Sonnet 5 $2.29 vs Opus 4.8 $1.99(약 15% 저렴)다 [S-05]. 즉 "싼 모델"이라는 직관이 고effort에서 뒤집힌다. 반대로 low·medium에선 Sonnet 5가 4.6이 못 사던 품질을 값싸게 준다 [S-07].

**선택 기준**: 대량·일상 보조는 Sonnet 5 low·medium. 표준 에이전트는 Sonnet 5 high. 최난도 코딩은 xhigh를 쓰되 작업당 비용을 Opus 4.8과 비교해 더 싼 쪽을 고른다 [S-05][S-07].

### 4-3. 재현성 — 공개 벤치마크·시스템 카드, 단 일부 조건 주의

수치는 145쪽 System Card로 공개돼 재현 가능하나, announcement의 표는 이미지라 기계 판독이 안 된다 [S-02]. BrowseComp는 10M 토큰 한도(표준 1M과 다름), OSWorld의 4.6 점수는 평가 수정 후 재산정치다 [S-02]. 경쟁 모델 수치(GLM·Kimi 등)는 벤더 자체 벤치마크가 많아 독립 검증이 부족하다 [S-13].

**왜 진짜 중요한가**: 벤치마크 우위와 비용 우위가 갈린다 [S-05][S-07]. 도입 결정은 리더보드 1위가 아니라 자기 워크플로의 effort·작업당 비용으로 내려야 한다. 다음 절은 이 모델이 경쟁 구도에서 어디 서는지 본다.

## 5. Adoption — 학계와 산업

**저가 오픈 모델의 압박 속에, effort 다이얼로 Opus 수요를 흡수하는 포지셔닝이다.**

### 5-1. 기술 채택 — Free·Pro 기본 + 전 클라우드 배포

Sonnet 5는 Free·Pro의 기본 모델이 됐고 Max·Team·Enterprise·Claude Code·API, 그리고 AWS Bedrock·Google Vertex·Microsoft Foundry(preview)에 배포됐다 [S-01][S-03]. Zapier의 엔지니어는 "예전엔 중간에 멈추던 자동화를 끝까지 해냈다"고 평했다 [S-06].

### 5-2. 산업 채택 — 경쟁 가격·오픈 모델 압박

가격 지형은 다음과 같다(1M 토큰, input·output) [S-01][S-10][S-11][S-12][S-13].

| 모델 | input | output | 성격 |
|------|-------|--------|------|
| Sonnet 5(출시가) | $2 | $10 | 중간티어 에이전트 |
| Opus 4.8 | $5 | $25 | 최상위 |
| GPT-5.5 | $5 | $30 | 프런티어 |
| Gemini 3.5 Flash | $1.50 | $9 | 저가·고속 |
| GLM-5.2(오픈) | ≈$0.95~1.40 | ≈$3~4.4 | 오픈 MIT, SWE-bench Pro 62.1 |
| Kimi K2.7-Code(오픈) | $0.95 | $4 | 오픈, 벤더 벤치 |

오픈 모델 GLM-5.2는 "GPT-5.5를 장기 코딩에서 앞서며 약 6분의 1 비용"이라는 벤더 주장으로 압박한다(독립 검증 일부 부족) [S-12]. 이 압박이 Sonnet 5의 저스티커·비용중립 포지셔닝의 배경이다 [S-01].

### 5-3. 성숙도 진단 — 안정기, effort 곡선은 회복기

Sonnet 5의 핵심 능력은 안정기(IRL 8)로 즉시 프로덕션 배포 가능하다 [S-01][S-03]. 반면 "effort로 티어를 합친다"는 운영 패러다임과 그 비용 최적화는 회복기(IRL 7)로, 사용자가 effort 예산을 다루는 관행이 아직 정립 중이다 [S-05].

**왜 진짜 중요한가**: 값싼 오픈 모델과 effort 다이얼이 동시에 압박하면서, Opus 같은 최상위 전용 티어의 수요가 좁아진다 [S-05][S-12]. 조직은 "언제 Opus를 쓰나"를 effort·작업당 비용으로 재정의해야 한다. 다음 절은 남은 한계를 본다.

## 6. Limitations & Open Problems

**저스티커의 이면에 비용 역설·과설계·안전 회귀가 있다.**

### 6-1. 명시된 한계 — 비용 역설과 사이버 약점

고effort Sonnet 5는 작업당 비용이 Opus 4.8을 넘을 수 있다 — 스티커만 보면 오해한다 [S-05][S-07]. Anthropic은 Sonnet 5를 사이버 능력에 의도적으로 학습시키지 않았고(Firefox 익스플로잇 완성 0.0%), 기본 사이버 안전장치를 켠 채 출시했다 [S-02]. announcement도 "Opus 4.8보다 사이버 성능이 상당히 낮다"고 명시한다 [S-01].

### 6-2. 미해결 문제 — 과설계와 환각

개발자 커뮤니티는 Sonnet 5가 2~3줄이면 될 단순 문제를 과설계한다고 지적하며, 일부는 더 싼 오픈 모델(GLM-5.2·Kimi)로 옮긴다고 밝혔다 [S-09]. 환각은 4.6(오답률 35.0%)보다 낮은 26.5%지만 Opus 4.8(21.2%)보다 높고, 학습 후반이 "unhealthy"로 표시돼 보정에 영향 가능성이 있다 [S-02].

### 6-3. NIST 4축 위험 — 정확성·견고성·설명가능성·운영

- 정확성: 환각 오답률 26.5%로 4.6보다 낫지만 Opus 4.8보다 뒤진다 [S-02].
- 견고성: 프롬프트 인젝션 저항은 Opus 4.8과 비슷, 4.6보다 개선 [S-02].
- 설명가능성: adaptive thinking 기본이라 사고 예산 수동 제어가 막혀 있다(400 오류) [S-04].
- 운영: 토크나이저 30%↑·고effort 토큰 급증이 비용·레이트리밋을 압박한다 [S-05][S-08].

## 7. Outlook — 12~24개월 전망

**모델 선택이 "어느 티어"에서 "얼마짜리 effort"로 넘어간다.**

### 7-1. Three Horizons

| 시점 | 전망 |
|------|------|
| 지금 | low·medium은 Sonnet 5로, 최난도는 Opus/xhigh 비교로 — effort가 1차 선택축 [S-05] |
| 내년 | 벤더 공통으로 effort/thinking 다이얼이 표준화되고, 작업당 비용 관측 도구가 붙는다 [S-10][S-11] |
| 3년 뒤 | 프리미엄/표준 티어 구분이 옅어지고 연속 비용-성능 곡선이 기본이 된다 [S-05] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 2027-Q2까지 주요 3사가 effort별 "작업당 비용" 관측을 기본 제공한다. 가능성 높음(>60%). 기각 조건: 둘 이상이 effort 다이얼을 숨기거나 단일화하면 틀린 것 [S-04][S-10].
- 2027 안에 Opus급 전용 티어의 신규 사용 비중이 줄고, 고effort 중간티어가 그 자리를 상당 대체한다. 시나리오(<60%). 기각 조건: 최난도 작업에서 Opus 우위가 커지면 틀린 것 [S-05].

### 7-3. Watchlist

- effort별 작업당 실비용 관측 도구의 등장 [S-05]
- 오픈 모델(GLM·Kimi)의 독립 벤치마크 검증 진척 [S-12][S-13]
- Sonnet 5 환각·정렬 지표의 후속 버전 개선 [S-02]

### 7-4. 도입 경로 3단계

1. PoC: 기본 high로 대표 작업을 돌려 작업당 토큰·턴·비용을 실측한다 [S-05].
2. 준비: 작업 난도별 effort 프리셋(대량=low·medium, 표준=high, 최난도=xhigh)을 정하고 Opus 4.8과 비용을 비교한다 [S-04][S-07].
3. 확장: effort 예산·레이트리밋·환각 게이트를 운영에 넣고, 저가 오픈 모델을 라우팅 후보로 병행 평가한다 [S-08][S-12].

## 8. References

### 8-1. 공식 1차 (Anthropic, Tier 0)
- [S-01] Anthropic, "Introducing Claude Sonnet 5" (2026-06-30). https://www.anthropic.com/news/claude-sonnet-5
- [S-02] Anthropic, "Claude Sonnet 5 System Card" (2026-06-30). https://www.anthropic.com/claude-sonnet-5-system-card
- [S-03] Anthropic, "What's new in Claude Sonnet 5" (Platform Docs). https://platform.claude.com/docs/en/about-claude/models/whats-new-sonnet-5
- [S-04] Anthropic, "Effort" (Platform Docs). https://platform.claude.com/docs/en/build-with-claude/effort

### 8-2. 독립 벤치마크·분석 (Tier 1)
- [S-05] Artificial Analysis, "Claude Sonnet 5: strong agentic performance at a higher cost per task" (2026-06-30). https://artificialanalysis.ai/articles/claude-sonnet-5-agentic-cost
- [S-10] Artificial Analysis, "OpenAI GPT-5.5" (2026-04). https://artificialanalysis.ai/articles/openai-gpt5-5-is-the-new-leading-AI-model

### 8-3. 미디어·커뮤니티 (Tier 2~3)
- [S-06] TechCrunch, "Anthropic launches Claude Sonnet 5 as a cheaper way to run agents" (2026-06-30). https://techcrunch.com/2026/06/30/
- [S-07] MarkTechPost, "Claude Sonnet 5 vs Sonnet 4.6 vs Opus 4.8" (2026-06-30). https://www.marktechpost.com/2026/06/30/
- [S-08] Yellow.com, "Claude Sonnet 5 Challenges Opus 4.8, But Token Costs Complicate The Math" (2026-06-30). https://yellow.com/news/claude-sonnet-opus-token-costs
- [S-09] Hacker News, "Claude Sonnet 5" 토론 (2026-06-30). https://news.ycombinator.com/item?id=48736605
- [S-11] MarkTechPost, "Google Gemini 3.5 Flash at I/O 2026" (2026-05-20). https://www.marktechpost.com/2026/05/20/
- [S-12] VentureBeat, "Z.ai's open-weights GLM-5.2 beats GPT-5.5 on long-horizon coding" (2026-06). https://venturebeat.com/technology/
- [S-13] MarkTechPost, "Moonshot AI releases Kimi K2.7-Code" (2026-06-12). https://www.marktechpost.com/2026/06/12/

## 9. Appendix

### 9-1. Methodology
GeekNews(hada.io) 글의 원문(Anthropic announcement)을 앵커로, System Card·Platform Docs 등 1차 자료와 독립 벤치마크(Artificial Analysis)·미디어·커뮤니티를 병렬 수집했다. 모든 수치에 [S-NN]을 매핑했다.

### 9-2. Source Audit
- 총 출처 14개 · Tier 0(Anthropic 공식): 6개(43%) — S-01~04 + 시스템카드/문서 계열 · Tier 1: 2개 · Tier 2~3: 6개.
- 캐비앗: (1) announcement 벤치마크는 이미지라 수치는 System Card·집계처 기준. (2) "Opus 4.8을 따라잡는다"는 정성 표현으로, 능력 요약표엔 Opus 열이 없다. (3) 작업당 비용($2.29 vs $1.99)은 Artificial Analysis 측정. (4) 경쟁 오픈 모델(GLM·Kimi) 수치는 벤더 자체 벤치가 많아 독립 검증 부족. (5) HN 인용은 요약처 페러프레이즈로, 원문 대조 전 직접 인용 지양.

### 9-3. Glossary
- effort: 텍스트·도구호출·사고 토큰 지출을 조절하는 다이얼(low·medium·high·xhigh·max) [S-04]
- xhigh: Sonnet 5에 신설된 고effort 단계(4.6엔 없음) [S-04]
- adaptive thinking: 요청 난도에 맞춰 사고량을 자동 조절(기본 on) [S-04]
- 토크나이저 배수: 같은 입력이 더 많은 토큰이 되는 비율(Sonnet 5 약 1.0~1.35배) [S-01]
- 작업당 비용(cost per task): 한 벤치마크 작업 완수에 드는 실제 비용(토큰×단가×배수) [S-05]
- SWE-bench / Terminal-Bench / OSWorld / BrowseComp: 코딩·터미널·컴퓨터사용·에이전트검색 벤치마크 [S-02]
- GDPval-AA: 경제적 가치 작업의 Elo 기반 평가 [S-02]
- IRL(Implementation Readiness Level): 도입 성숙도 1~9 라벨

<!-- nav-start -->
---

← [이전 2026-06-28](<20260628-AI-기술리서치-ai-agent-3events-4axes>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-07-04](<20260704-AI-기술리서치-chatgpt-agent-openai-agentic-architecture>) →
<!-- nav-end -->
