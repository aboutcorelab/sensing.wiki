# Opus 4.8의 두 스위치 — Fast mode는 속도를, ultracode는 규모를 사는 기능이다

*📅 2026-05-31 · 🔖 Claude, Opus-4-8, fast-mode, ultracode, dynamic-workflows, 서브에이전트, ClaudeCode, 에이전트오케스트레이션, 토큰비용*

---

> 작성일: 2026-05-31 | 작성: AI 리서치팀

---

## 1. Executive Summary

**Fast mode와 ultracode는 둘 다 돈으로 시간을 사는 스위치다.** Anthropic은 2026-05-28 Opus 4.8과 함께 두 운영 기능을 내놨다. Fast mode는 최대 2.5배 빠른 응답을 토큰당 2배 비용으로 사고, ultracode는 최대 1,000개 서브에이전트를 띄워 대규모 작업을 자동 처리하되 토큰을 폭증시킨다. 둘 다 research preview다.

**상황**: Opus 4.8 출시와 함께 Fast mode 단가가 3분의 1로 내렸고, dynamic workflows·ultracode가 Claude Code에 들어왔다.
**판단**: 모델 선택보다 "언제 속도·규모 스위치를 켜고 끄느냐"가 단가와 생산성을 가르는 변수로 바뀌었다.
**액션**: 개발·실무 조직은 이번 분기 안에 두 기능의 비용 가드레일(usage credits 한도·경로 스코핑)을 먼저 설계하고 PoC를 붙인다.
**신뢰도**: 높음 — 확인한 핵심 출처 17개, 1차 출처 7개(Anthropic 공식 발표·dynamic workflows 블로그·Claude Code 공식 문서·Gartner), 권위 기관 포함.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| Fast mode 속도 | 최대 2.5배 | n/a (신규 단가) | 2026-05, [Claude Code Docs](https://code.claude.com/docs/en/fast-mode) |
| Fast mode 출력 단가 | $50 / 100만 토큰 | -67% ($150→$50, Opus 4.8) | 2026-05, [Claude Code Docs](https://code.claude.com/docs/en/fast-mode) |
| ultracode 서브에이전트 캡 | 동시 16 / 총 1,000 | n/a (신규) | 2026-05, [Claude Code Docs](https://code.claude.com/docs/en/workflows) |
| 대규모 포팅 사례 | 75만 줄 / 11일 | 99.8% 테스트 통과 | 2026-05, [Anthropic](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code) |
| 멀티에이전트 문의 증가 | 1,445% | Q1'24→Q2'25 | 2025, [Gartner/joget](https://joget.com/ai-agent-adoption-in-2026-what-the-analysts-data-shows/) |

(이 표 수치는 본문에서 재인용 금지)

### Top Takeaways

- **Fast mode의 "3배 싸다"는 정규 단가가 아니라 이전 fast 대비다**: 정규 $5/$25 대비 fast는 $10/$50으로 오히려 2배 비싸다 [출처](https://techsy.io/en/blog/claude-opus-4-8-whats-new).
- **ultracode는 effort를 xhigh로 고정하고 workflow를 자동 호출하는 한 줄 스위치다**: 'workflow' 단어만 넣어도 트리거된다 [출처](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code).
- **dynamic workflows는 75만 줄 Rust 포팅을 11일에 끝냈다**: 기존 테스트 99.8% 통과 [출처](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code).
- **켜는 순간 토큰이 폭증한다**: $20 Pro 플랜이 10분 만에 한도에 닿은 사례가 보고됐다 [출처](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/).

**왜 진짜 중요한가**
두 기능은 모델 성능이 아니라 운영 레버다. Fast mode는 지연시간을, ultracode는 작업 규모를 돈으로 산다. 잘 끄고 켜면 생산성이 오르지만, 가드레일 없이 켜두면 단가가 통제 불능으로 샌다. 도입의 승부가 "어느 모델"에서 "어느 스위치를 언제"로 옮겨갔다.

다음 섹션은 두 기능이 각각 무엇이고 어떻게 동작하는지 본다.

---

## 2. 핵심 내용 — 속도 스위치와 규모 스위치를 분해한다

이 섹션은 "Fast mode와 ultracode는 각각 무엇이고, 어떤 메커니즘으로 무엇을 사는가"에 답한다.

### 2-1. Fast mode는 같은 모델을 더 빨리 돌리는 설정이다 — 안정기·즉시·중요

**핵심 한 줄**: 모델은 그대로, 속도만 2.5배 산다.

Fast mode는 새 모델이 아니다. Opus를 그대로 쓰되 속도를 비용보다 우선하는 API 설정이다 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode). 품질과 능력은 정규 모드와 동일하고 응답만 최대 2.5배 빨라진다. Claude Code에서 `/fast`로 켜고 끄며, 켜지면 프롬프트 옆에 `↯` 아이콘이 뜬다.

지원 범위가 좁다. Opus 4.8·4.7·4.6에서만 동작하고 Sonnet·Haiku에는 없다. Claude Code CLI(v2.1.36 이상) 전용이며 VS Code 확장은 미지원이다 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode). Opus 4.6 fast mode는 4.8 출시 약 30일 후 폐기된다.

단가가 핵심이다. Opus 4.8 fast mode는 입력 100만 토큰당 $10, 출력 100만 토큰당 $50이다. Opus 4.7·4.6의 $30·$150에서 3분의 1로 내렸다 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode). 단 비교 기준을 봐야 한다. 정규 Opus 4.8은 $5·$25이므로, fast mode는 정규보다 오히려 2배 비싸다 [techsy.io](https://techsy.io/en/blog/claude-opus-4-8-whats-new). "3배 싸다"는 이전 fast 단가 대비일 뿐 정규 대비가 아니다.

비용 함정도 명확하다. 대화 중간에 fast mode를 켜면 그때까지 쌓인 전체 컨텍스트에 fast 단가가 적용된다 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode). 세션 시작부터 켜는 게 가장 싸다. 또 fast mode는 Bedrock·Vertex·Azure Foundry에서 안 되고 Anthropic API·구독 플랜에서만 동작하며, 구독 포함분이 아니라 usage credits에서 별도 과금된다.

**함의 (So what)**
- **[조직]** CS 챗봇·라이브 디버깅처럼 지연이 곧 비용인 워크로드만 fast mode로 분리한다. 책임자는 개발·운영 리드. 시점은 이번 분기.
- **[산업]** 프런티어 모델 경쟁이 절대 점수에서 지연시간·토큰 단가로 이동한다. Anthropic·OpenAI·Google이 같은 모델에 속도 티어를 따로 판다.

**지켜볼 것**: research preview 단가·가용 범위 변경 공지.

### 2-2. ultracode는 effort xhigh와 자동 오케스트레이션을 한 번에 켠다 — 회복기·즉시·중요

**핵심 한 줄**: 한 스위치가 깊은 사고와 병렬 스웜을 동시에 켠다.

ultracode를 이해하려면 그 아래 두 부품을 봐야 한다. 첫째는 effort level이다. Opus 4.8은 사고량을 low부터 max까지 단계로 조절한다. 기본 high는 Opus 4.7 기본과 비슷한 토큰으로 더 나은 성능을 내고, xhigh(extra)는 어려운 작업·장기 async에 권장되며, max는 최대 토큰 깊이다 [digitalapplied](https://www.digitalapplied.com/blog/claude-opus-4-8-release-dynamic-workflows-2026).

둘째는 dynamic workflows다. Claude가 오케스트레이션 스크립트를 직접 작성해 수십~수백 개 병렬 서브에이전트를 한 세션에서 돌린다 [Anthropic](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code). 동시 16개, 실행당 총 1,000개까지로 런타임에 박힌 하드 리밋이다 [Claude Code Docs](https://code.claude.com/docs/en/workflows). 로컬 자원 보호와 폭주 루프 방지가 목적이다. 설계가 영리하다. 중간 결과는 스크립트 변수에 담기고 Claude 컨텍스트에는 최종 답만 남아 컨텍스트 윈도가 막히지 않는다 [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/). 에이전트들이 독립 각도로 문제를 풀면 다른 에이전트가 반박하고, 답이 수렴할 때까지 반복한다 [MarkTechPost](https://www.marktechpost.com/2026/05/28/anthropic-ships-claude-opus-4-8-alongside-dynamic-workflows-and-cheaper-fast-mode-with-workflows-capped-at-1000-subagents/).

ultracode는 이 둘을 묶는 Claude Code 전용 설정이다. effort를 xhigh로 고정하고, Claude가 workflow를 언제 띄울지 자동으로 판단한다 [Anthropic](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code). 프롬프트에 'workflow'라는 단어만 넣어도 workflow가 트리거된다. 즉 ultracode는 "깊게 생각하고, 필요하면 알아서 스웜을 띄워라"를 한 줄로 켜는 스위치다.

실증 사례가 규모를 보여준다. Bun 런타임을 Zig에서 Rust로 옮긴 작업은 약 75만 줄 Rust를 11일에 끝냈고 기존 테스트의 99.8%가 통과했다 [Anthropic](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code). 파일마다 리뷰어 에이전트 2명이 붙고 수백 에이전트가 병렬로 움직였다.

**함의 (So what)**
- **[조직]** 레포 전체 마이그레이션·대규모 보안 감사 같은 며칠짜리 작업에만 ultracode를 켠다. 책임자는 엔지니어링 리드. 시점은 PoC 한정.
- **[산업]** 코딩 도구 경쟁축이 단일 응답 품질에서 에이전트 동시성·오케스트레이션으로 이동한다. Anthropic이 Claude Code, OpenAI·Cursor가 각자 멀티에이전트 모드로 맞붙는다.

**지켜볼 것**: research preview 단계의 동시성 캡·과금 모델 변경.

### 2-3. 두 기능은 비용 구조가 정반대다 — 과열기·즉시·긴급

**핵심 한 줄**: 켜는 순간 토큰이 새는 방향이 다르다.

Fast mode와 ultracode는 모두 "돈으로 산다"는 점은 같지만 새는 방식이 다르다. Fast mode는 토큰당 단가를 2배로 올린다. 즉 같은 작업을 더 비싼 단가로 빨리 끝낸다. 반면 ultracode는 단가가 아니라 토큰 총량을 폭증시킨다. 수백 에이전트가 몇 시간을 돌면 비례해 토큰이 쌓인다 [digitalapplied](https://www.digitalapplied.com/blog/claude-opus-4-8-release-dynamic-workflows-2026).

후자의 체감 비용이 더 가파르다. $200 Max 플랜에서 하루에 주간 한도의 20%를 태운 사례, $20 Pro 플랜이 약 10분 만에 한도에 닿은 사례가 보고됐다 [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/). 둘 다 usage credits에서 별도로 빠지므로 구독료만 보고 예산을 짜면 어긋난다.

가드레일이 있다. 경로를 특정 디렉토리로 스코핑하고, 값싼 단계는 작은 모델로 라우팅하며, `/usage-credits`로 월 한도를, `/usage`로 실시간 소진을 본다 [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/). fast mode는 세션 시작부터 켜고, 조직은 `fastModePerSessionOptIn`으로 세션마다 꺼진 상태로 시작하게 강제할 수 있다 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode).

품질 한계도 정직히 봐야 한다. 터미널 코딩 Terminal-Bench 2.1에서 Opus 4.8은 74.6%로 GPT-5.5(78.2%)에 진다 [techsy.io](https://techsy.io/en/blog/claude-opus-4-8-whats-new). research preview인 dynamic workflows는 "거친 부분이 있으니 프로덕션 핵심 마이그레이션에 검증 없이 쓰지 말라"는 권고가 붙는다.

**함의 (So what)**
- **[조직]** fast mode는 단가 티어를, ultracode는 토큰 한도를 각각 따로 모니터링한다. 책임자는 운영·재무.
- **[패러다임]** "AI 비용은 호출 수로 가정 가능"에서 "에이전트가 스스로 호출 수를 정하는 변수"로 바뀌었다.

**지켜볼 것**: 터미널·CI 영역 다음 분기 벤치마크 역전 여부.

### 2-N. 좌우 비교 — Fast mode와 ultracode는 무엇이 다른가

| 차원 | Fast mode | ultracode |
|------|-----------|-----------|
| 산다 | 응답 속도 (지연 ↓) | 작업 규모 (병렬 처리) |
| 메커니즘 | 같은 Opus, 속도 우선 API 설정 | xhigh effort + 자동 workflow 오케스트레이션 |
| 비용 형태 | 토큰당 단가 2배 ($10/$50) | 토큰 총량 폭증 (최대 1,000 에이전트) |
| 적합 작업 | 라이브 디버깅·빠른 반복 | 레포 마이그레이션·대규모 감사 |
| 켜는 법 | `/fast` 토글 | effort 메뉴 ultracode / 'workflow' 단어 |
| 상태 | research preview | research preview |

**왜 진짜 중요한가**
두 기능이 같은 출시에 묶여 나왔지만 운영 의미는 정반대다. Fast mode는 "작은 작업을 빨리", ultracode는 "큰 작업을 한 번에"다. 둘을 혼동해 일상 단일 파일 편집에 ultracode를 켜면 단가만 태운다. 스위치를 작업 크기에 맞게 고르는 판단이 곧 비용 통제다.

다음 섹션은 이 두 스위치가 조직·산업·기술 패러다임에 무엇을 바꾸는지 본다.

---

## 3. 인사이트 — 운영 레버가 모델 선택을 대체하기 시작했다

이 섹션은 "두 운영 기능이 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원 — 비용 가드레일이 기능보다 먼저다

두 기능 모두 켜는 것보다 통제가 어렵다. 토큰이 새는 구조를 모른 채 켜면, 생산성 이득보다 청구서가 먼저 온다. Gartner는 에이전트 운영 비용 통제를 위해 FinOps for agents를 별도 기술로 분류했다 [Gartner](https://joget.com/ai-agent-adoption-in-2026-what-the-analysts-data-shows/). 이는 두 기능 도입의 첫 단계가 모델 평가가 아니라 예산 가드레일 설계여야 함을 뜻한다.

- **[조직]** 개발 조직은 30일 내 ultracode를 한 디렉토리에 스코핑한 PoC 1건을 돌리고 토큰 소진을 측정한다. 책임자는 엔지니어링 리드.
- **[조직]** 운영·재무는 usage credits 월 한도와 fast mode per-session opt-in 정책을 이번 분기에 확정한다. 책임자는 운영 리드.

### 3-2. 산업 차원 — 경쟁축이 동시성·오케스트레이션으로 이동했다

멀티에이전트가 2026년의 핵심 축이 됐다. Gartner는 멀티에이전트 시스템 문의가 Q1'24에서 Q2'25까지 1,445% 늘었다고 집계했다 [Gartner](https://joget.com/ai-agent-adoption-in-2026-what-the-analysts-data-shows/). dynamic workflows는 이 흐름을 모델 공급자가 직접 제품화한 사례다.

- **[산업]** Anthropic은 Claude Code·dynamic workflows로, OpenAI·Cursor는 각자 병렬 에이전트 모드로 코딩 도구 시장에서 동시성 경쟁을 벌인다 [TechCrunch](https://techcrunch.com/2026/05/28/anthropic-releases-opus-4-8-with-new-dynamic-workflow-tool/).
- **[산업]** 비용 경제학이 단일 frontier 모델에서 이종 조합으로 옮겨간다. Gartner는 Plan-and-Execute 패턴이 frontier-only 대비 90% 비용을 줄인다고 본다. ultracode의 "값싼 단계는 작은 모델로 라우팅" 가드레일이 같은 논리다.

### 3-3. 패러다임 차원 — AI 비용이 사람이 정하는 값에서 모델이 정하는 변수로 바뀌었다

가장 큰 전환은 비용의 예측 가능성이다. 과거에는 호출 수와 단가를 사람이 정해 비용을 가정했다. ultracode에서는 Claude가 workflow를 띄울지, 몇 개 에이전트를 쓸지 스스로 정한다. 비용이 모델의 판단에 종속된 변수가 됐다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "AI 비용은 호출 수로 미리 가정 가능" | "에이전트가 스스로 호출 수를 정하는 변수" |
| "더 좋은 모델 = 더 좋은 결과" | "스위치를 작업 크기에 맞게 켜는 운영이 결과를 가른다" |
| "컨텍스트 윈도가 대규모 작업의 병목" | "스크립트 변수 오프로딩으로 병목이 토큰 예산으로 옮겼다" |

- **[패러다임]** "컨텍스트 윈도가 대규모 코드 작업의 한계"에서 "오케스트레이션 스크립트가 컨텍스트를 우회하고, 한계는 토큰 예산"으로 바뀌었다 [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/).

### 3-4. 권위 인용 (Founder Quote)

> **Alessio Vallero (Senior Engineering Manager, Anthropic)** · 2026-05-28 · [Anthropic](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code)
>
> "Dynamic workflows have been especially valuable for discovery and review tasks across large codebases."
>
> *dynamic workflows는 대규모 코드베이스 전반의 탐색·리뷰 작업에서 특히 유용했다.*
>
> 컨텍스트: 신규 코드 작성보다 "탐색·리뷰"를 첫 가치로 든 점이 중요하다. 큰 코드베이스를 병렬로 훑어 이해·감사하는 용도가 ultracode의 실제 적합 영역임을 보여준다.

**왜 진짜 중요한가**
세 계층이 한 방향을 가리킨다. 모델은 충분히 좋아졌고, 차별은 운영 레버로 옮겨갔으며, 비용은 사람이 아니라 모델이 정하는 변수가 됐다. 승부는 어느 모델을 고르느냐가 아니라, 속도·규모 스위치를 작업에 맞게 켜고 끄는 운영 규율에서 갈린다.

다음 섹션은 향후 전망과 우리 조직의 행동 계획을 본다.

---

## 4. 향후 전망 — 스위치 운영 규율이 도입 성패를 가른다

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직이 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | Fast mode·dynamic workflows가 research preview를 벗어나 단가·가용 범위가 확정되고 Bedrock·Vertex로 확대된다 (확률: 높음 >60%) | 2026-Q4 / GA 전환·플랫폼 확대가 없으면 기각 |
| **H2 (중기)** | 1~2년 | 2027년 말까지 멀티에이전트 오케스트레이션이 코딩 도구의 기본 기능으로 자리 잡고, FinOps for agents가 도입 필수 절차가 된다 (확률: 높음) | 2027-Q4 / 주요 코딩 도구 절반 미만이 병렬 에이전트를 제공하면 기각 |
| **H3 (장기)** | 3~5년 | 비용 자가 결정 에이전트가 일상화되며 토큰 예산 거버넌스가 클라우드 비용 관리만큼 표준화된다 (시나리오 <60%) | 2029 / 에이전트 비용이 여전히 수동 가정으로 통제되면 기각 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| ultracode 토큰 폭증으로 예산 초과 | 높음 | 경로 스코핑·`/usage-credits` 월 한도·작은 모델 라우팅 선적용 [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/) |
| research preview 단가·가용 범위 변경 | 중간 | 모델 비종속 워크플로 설계, 분기 단위 재평가 |
| fast mode 정규보다 비싼데 무분별 상시 사용 | 중간 | 지연 민감 워크로드만 분리, per-session opt-in 강제 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode) |
| 터미널·CI 영역 품질 열위 | 중간 | 터미널 코딩은 GPT-5.5와 비교 후 선택 [techsy.io](https://techsy.io/en/blog/claude-opus-4-8-whats-new) |
| 에이전트 프로젝트 높은 실패율 | 높음 | 운영 모델·ROI 지표 선정. Gartner는 2027년까지 40%+ 취소 경고 [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | 지연 민감 워크로드 1개에 fast mode 적용·단가 측정 | 개발 리드 | 30일 | 응답 지연 40% 단축 / 미달 시 정규 복귀 |
| **Now** | usage credits 월 한도 + per-session opt-in 정책 확정 | 운영·재무 | 30일 | 비용 가드레일 문서화 |
| **Next (3~6개월)** | 디렉토리 스코핑 ultracode PoC 1건 (감사·리뷰 작업) | 엔지니어링 | 90일 | 토큰 대비 작업 완료율 측정 |
| **Later (6개월+)** | 이종 모델 라우팅 + FinOps for agents 체계 도입 | 엔지니어링·재무 | 6개월+ | GA 전환·플랫폼 확대 추적 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: 두 기능을 누구에게 어떤 한도로 허용할지 결정. 판단 기준은 (1) 작업 빈도·규모 (2) 지연 민감도 (3) 토큰 예산 통제 가능성.
- **다음 단계**: 비용 가드레일 설계 + fast mode·ultracode PoC 워크로드 선정 | 책임자: 개발·운영 | 일정: 30일.
- **후속 보고 시점**: 2026-08 (PoC 토큰 소진·생산성 결과 + research preview GA 여부 점검).

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 fast mode·ultracode GA 전환과 토큰 단가 변화에 대한 회고 표를 추가한다.

**왜 진짜 중요한가**
H1·H2·H3 전망은 한 방향을 가리킨다. 두 기능은 GA로 정착하고, 멀티에이전트 오케스트레이션은 기본값이 되며, 비용 거버넌스가 도입 필수가 된다. 이 흐름에서 이기는 조직은 가장 센 모델을 고른 곳이 아니라, 속도·규모 스위치를 규율 있게 운영한 곳이다.

---

## Appendix

### A. Fast mode 운영 핵심 정리

- 토글: `/fast` (Claude Code CLI, VS Code 확장 미지원). `↯` 아이콘 표시. v2.1.36+ 필요 [Claude Code Docs](https://code.claude.com/docs/en/fast-mode).
- 지원 모델: Opus 4.8·4.7·4.6만. Sonnet·Haiku 불가. Opus 4.6 fast는 4.8 출시 ~30일 후 폐기.
- 단가: Opus 4.8 $10/$50, Opus 4.7·4.6 $30/$150 (100만 토큰 input/output). 1M 컨텍스트 전체에 균일 적용.
- 제약: Bedrock·Vertex·Azure Foundry 미지원. usage credits 필수, 플랜 포함분과 별도 과금. 첫 토큰부터 fast 단가.
- rate limit: Opus 4.8·4.7·4.6 fast가 같은 풀 공유. 한도 초과 시 정규 속도·단가로 자동 폴백, 쿨다운 후 재활성.

### B. ultracode / dynamic workflows 운영 핵심 정리

- 트리거: effort 메뉴에서 ultracode 켜기(effort=xhigh + 자동 workflow) / 프롬프트에 'workflow' 단어 포함 [Anthropic](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code).
- 활성화: Pro는 `/model opus` 후 `/config`에서 Dynamic workflows 켜기. Max·Team 기본 on. Enterprise는 admin 활성화 [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/).
- 캡: 동시 16 에이전트 / 실행당 총 1,000 에이전트 (런타임 하드 리밋, CPU 코어 적으면 동시 수 줄어듦) [Claude Code Docs](https://code.claude.com/docs/en/workflows).
- 가용: research preview. Claude Code v2.1.154+ 필요. 유료 플랜 전체 + Anthropic API + Bedrock·Vertex·Foundry 지원 (fast mode와 달리 클라우드 마켓플레이스 가용) [Claude Code Docs](https://code.claude.com/docs/en/workflows).
- 비용 통제: 경로 스코핑, 작은 모델 라우팅, `/usage-credits`(월 한도), `/usage`(실시간 소진).
- 적합/부적합: 75만 줄 마이그레이션·레포 전체 감사 적합 / 단일 파일 편집·모호한 프롬프트 부적합. "엔지니어 한 명이 오후에 끝낼 일이면 스웜을 소환하지 마라" [findskill](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/).

### C. effort level 5단계

- low: 빠른 응답, rate limit 소비 적음.
- high (기본): 토큰 대비 품질 균형. Opus 4.7 기본과 비슷한 토큰으로 더 나은 성능.
- xhigh (extra): 어려운 작업·장기 async 권장.
- max: 최대 토큰 깊이, 품질 우선.
- ultracode: xhigh + Claude 자동 workflow 판단 (Claude Code 전용).

### 예상 Q&A

**Q1**: 1인 창업자가 fast mode를 상시 켜도 되나.
**A1**: 권장하지 않는다. 정규보다 2배 비싸므로 라이브 디버깅·빠른 반복 같은 지연 민감 순간에만 켜고, 끝나면 끈다. 세션 시작부터 켜야 가장 싸다.

**Q2**: ultracode를 일반 코딩에 쓰면.
**A2**: 토큰만 태운다. $20 Pro가 10분 만에 한도에 닿은 사례가 있다. 며칠짜리 대규모 작업에만 디렉토리를 스코핑해 쓴다.

**Q3**: 두 기능을 같이 켤 수 있나.
**A3**: fast mode와 effort는 독립 설정이라 조합 가능하다. 단 fast mode는 단가, ultracode는 토큰 총량을 각각 올리므로 동시 사용은 비용이 곱으로 늘 수 있다. PoC에서 소진을 먼저 측정한다.

## Glossary — 이 리포트에서 쓴 용어

| 약어/용어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| fast mode | 빠른 모드 | 같은 Opus를 최대 2.5배 속도로 돌리는 고비용 API 설정 |
| ultracode | 울트라코드 | effort를 xhigh로 고정하고 workflow를 자동 호출하는 Claude Code 설정 |
| dynamic workflows | 다이내믹 워크플로 | Claude가 오케스트레이션 스크립트를 짜 병렬 서브에이전트를 실행하는 기능 |
| effort level | 노력 수준 | 모델이 한 단계에 들이는 사고량 (low~max) |
| subagent | 서브에이전트 | 한 작업을 나눠 병렬로 처리하는 하위 에이전트 |
| MTok | Million Tokens | 100만 토큰 단위 단가 기준 |
| usage credits | 사용 크레딧 | 구독 포함분과 별도로 과금되는 사용량 크레딧 |
| FinOps | Financial Operations | 클라우드·AI 비용을 운영 관점에서 통제하는 재무 운영 |
| GA | General Availability | 정식 출시 (research preview 다음 단계) |

## 출처

1. [Anthropic — Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) — 2026-05-28 (Tier 0)
2. [Anthropic — Introducing dynamic workflows in Claude Code](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code) — 2026-05-28 (Tier 0)
3. [Claude Code Docs — Speed up responses with fast mode](https://code.claude.com/docs/en/fast-mode) — 2026-05 (Tier 0)
4. [Claude Code Docs — Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows) — 2026-05 (Tier 0)
5. [Claude API Docs — What's new in Claude Opus 4.8](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-8) — 2026-05 (Tier 0)
6. [Anthropic — Claude Opus 제품 페이지](https://www.anthropic.com/claude/opus) — 2026-05 (Tier 0)
7. [Gartner — Enterprise AI Agents 전망 (40% by 2026)](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) — 2025-08 (Tier 0)
8. [Gartner/IDC 인용 — AI Agent Adoption 2026 (멀티에이전트 1,445%·FinOps·Plan-and-Execute 90%)](https://joget.com/ai-agent-adoption-in-2026-what-the-analysts-data-shows/) — 2026 (Tier 0 인용)
9. [TechCrunch — Anthropic releases Opus 4.8 with new dynamic workflow tool](https://techcrunch.com/2026/05/28/anthropic-releases-opus-4-8-with-new-dynamic-workflow-tool/) — 2026-05-28 (Tier 1)
10. [VentureBeat — Opus 4.8 3X cheaper fast mode](https://venturebeat.com/technology/anthropics-claude-opus-4-8-is-here-with-3x-cheaper-fast-mode-and-near-mythos-level-alignment) — 2026-05-28 (Tier 1)
11. [MarkTechPost — Dynamic Workflows capped at 1,000 subagents](https://www.marktechpost.com/2026/05/28/anthropic-ships-claude-opus-4-8-alongside-dynamic-workflows-and-cheaper-fast-mode-with-workflows-capped-at-1000-subagents/) — 2026-05-28 (Tier 1)
12. [Neowin — Opus 4.8 lower fast mode pricing](https://www.neowin.net/news/anthropic-launches-claude-opus-48-with-better-coding-and-lower-fast-mode-pricing/) — 2026-05-28 (Tier 1)
13. [gHacks — Opus 4.8 effort controls and dynamic workflows](https://www.ghacks.net/2026/05/30/anthropic-releases-claude-opus-4-8-with-effort-controls-and-dynamic-workflows-for-claude-code/) — 2026-05-30 (Tier 1)
14. [findskill.ai — Dynamic Workflows & Ultracode how-to](https://findskill.ai/blog/claude-dynamic-workflows-ultracode-claude-code/) — 2026-05 (Tier 2)
15. [techsy.io — Opus 4.8 What Changed and Where It Loses](https://techsy.io/en/blog/claude-opus-4-8-whats-new) — 2026-05 (Tier 2)
16. [digitalapplied — Opus 4.8 Benchmarks, Effort & Dynamic Workflows](https://www.digitalapplied.com/blog/claude-opus-4-8-release-dynamic-workflows-2026) — 2026-05 (Tier 2)
17. [OpenRouter — Claude Opus 4.8 (Fast) API Pricing](https://openrouter.ai/anthropic/claude-opus-4.8-fast) — 2026-05 (Tier 2)
18. [TechTimes — Dynamic Workflows: Scripts Replace Context Windows, Ultracode Automates Orchestration](http://www.techtimes.com/articles/317363/20260529/claude-code-dynamic-workflows-scripts-replace-context-windows-ultracode-automates-orchestration.htm) — 2026-05-29 (Tier 2)

*Tier 분포*: Tier 0 (1차) 8건 / 총 18건 = **44%**. Tier 1 5건. Tier 2 5건. Tier 3 0건. (Anthropic 공식 6건 + Gartner 2건. Tier 3 SNS 0%로 공신력 게이트 충족)

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-05-31*

<!-- nav-start -->
---

← [이전 2026-05-30](<20260530-AI-심층분석-비개발자-풀스택-5분-셋업>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-06-01](<20260601-AI-심층분석-world-model-vs-llm>) →
<!-- nav-end -->
