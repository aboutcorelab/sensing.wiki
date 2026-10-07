# ORCA ADE — 40종 코딩 에이전트를 무료로 병렬 실행하는 오케스트레이터

*📅 2026-07-13*

---

> 작성일: 2026-07-13 | 작성: AI 리서치팀

---

## 1. Executive Summary

**에이전트 코딩의 병목은 모델이 아니라 조율로 옮겨갔다.** Orca는 40종 이상의 CLI(Command-Line Interface, 명령줄 인터페이스) 코딩 에이전트를 git worktree로 격리·병렬 실행하는 무료 ADE(Agent Development Environment, 에이전트 개발 환경)로, 출시 뒤 GitHub 스타 17,300개와 릴리스 812건을 쌓았다.

**상황**: Stably AI(YC Winter 2022)가 만든 Orca가 병렬 에이전트 오케스트레이션 도구로 GitHub 스타 17,300개를 확보했다.
**판단**: 우리 조직이 다수 에이전트를 쓴다면 Orca는 지금 무료로 검증 가능한 벤더 중립 컨트롤 플레인이다.
**액션**: 엔지니어링 리드가 이번 분기 안에 3개 에이전트 병렬 워크플로우 PoC(Proof of Concept, 개념검증)를 돌려본다.
**신뢰도**: 중간-높음 — 확인한 핵심 출처 15개, 1차 출처 6개(공식 사이트·GitHub·Y Combinator 포함), 독립 리뷰 2개 교차.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| GitHub 스타 | 17,300개 | +123% (dev.to 리뷰 시점 7,747개 대비) | 2026-07-13, [GitHub](https://github.com/stablyai/orca) |
| 누적 릴리스 | 812건 | 하루 3~4회 배포 | 2026-07-13, [GitHub Releases](https://github.com/stablyai/orca/releases) |
| 지원 에이전트 | 40종+ (심층 통합 4종) | n/a (신규) | 2026-07-13, [Orca Docs](https://www.onorca.dev/docs/agents/supported) |
| 월 구독 비용 | $0 (MIT 오픈소스) | Cursor 대비 -$20+/월 | 2026-07-13, [onorca.dev](https://www.onorca.dev/) |

![What is Orca? — Orca Docs](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260713/20260713_marketing_key_content_02.webp)
*(What is Orca? — Orca Docs, 출처: https://www.onorca.dev/docs)*


![Supported agents — Orca Docs](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260713/20260713_marketing_key_content_01.webp)
*(Supported agents — Orca Docs, 출처: https://www.onorca.dev/docs/agents/supported)*


![Embedded browser and Design Mode](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260713/20260713_marketing_architecture_02.webp)
*(Embedded browser and Design Mode, 출처: https://github.com/stablyai/orca)*


(이 표 수치는 본문에서 재인용하지 않는다)

### Top Takeaways

- **병렬 에이전트를 설계 원시요소로 다룬 첫 도구다**: 각 태스크가 독립 worktree·터미널·브라우저 탭을 갖는다. [dev.to 리뷰](https://dev.to/andrew-ooo/orca-review-the-ide-built-for-parallel-coding-agents-15df)
- **구독비 $0, 진짜 비용은 API 쿼터다**: 3개 에이전트 병렬은 API 쿼터를 3배 소모한다. [dev.to 리뷰](https://dev.to/andrew-ooo/orca-review-the-ide-built-for-parallel-coding-agents-15df)
- **하루 3~4회 릴리스로 6,524커밋을 쌓았다**: 변경 로그가 사실상 기능 명세서다. [GitHub Releases](https://github.com/stablyai/orca/releases)

### Key Insights

- **[조직]** 도구는 무료지만 API 쿼터가 실비용이라, 병렬 에이전트 TCO(Total Cost of Ownership, 총소유비용)를 다시 계산해야 한다.
- **[산업]** IDE(Integrated Development Environment, 통합 개발 환경) 경쟁축이 에디터에서 에이전트 컨트롤 플레인으로 이동한다.
- **[패러다임]** 병렬 에이전트가 덧붙인 기능이 아니라 개발의 기본 설계 단위로 격상된다.

다음 섹션은 Orca를 어떻게 쓰는지, 무엇이 강하고 무엇이 아직 약한지 본다.

---

## 2. 핵심 내용 — 병렬 워크트리 하나로 tmux·브랜치 저글링을 걷어냈다

이 섹션은 "Orca를 실제로 어떻게 쓰고, 경쟁 도구 대비 무엇이 낫고 무엇이 부족한가"에 답한다.

### 2-1. 사용법 — 프롬프트 하나로 N개 격리 워크트리가 자동으로 뜬다

**핵심 한 줄**: 설치 후 첫 병렬 실행까지 몇 분이면 된다.

Orca는 데스크톱 앱이다. macOS(ARM64/Intel)·Windows·Linux를 지원하고, iOS·Android 동반 앱도 있다. 설치 경로는 네 가지다.

- 공식 다운로드: [onorca.dev](https://www.onorca.dev/)에서 설치 파일 받기
- Homebrew: macOS 패키지 매니저로 설치
- AUR: Arch Linux 사용자 저장소
- GitHub Releases: 직접 바이너리 내려받기 (Linux는 AppImage 형식만 제공)

설정은 BYO(Bring Your Own, 자기 구독 연결) 방식이다. 사용자가 이미 쓰는 Claude·Codex·OpenCode 구독을 그대로 연결한다. Orca는 자체 모델을 팔지 않고 per-seat(좌석당) 과금이나 API 마크업도 없다.

심층 통합(Deep Integration) 4종은 Claude Code·Claude Agent Teams·Codex·Cursor CLI다. 이들은 사용량 추적, 계정 전환, hooks를 지원한다. 나머지 35종 이상은 auto-setup으로 자동 구성되고, 목록에 없는 CLI 에이전트도 커스텀 추가할 수 있다.

핵심 워크플로우는 팬아웃(fan-out) 구조다. dev.to 독립 리뷰가 정리한 실제 흐름은 다음과 같다.

1. 프롬프트를 작성한다.
2. Orca가 격리된 git worktree를 N개 생성한다.
3. 각 worktree에서 서로 다른 에이전트를 실행한다.
4. 모든 에이전트 출력을 탭 판(tabbed pane)으로 스트리밍한다.
5. 완료되면 나란히 놓인 diff를 비교한다.
6. 에이전트별 코드 조각(hunk)을 골라 최종 merge worktree로 합친다.

여기에 Monaco 기반 파일 편집기, 인라인 diff 어노테이션, embedded Chromium을 쓰는 Design Mode, SSH 원격 worktree, GitHub·Linear 네이티브 통합이 붙는다.

### 2-2. 장점 — 격리·비교·벤더 중립이 하나의 창에서 돌아간다

**핵심 한 줄**: 병렬 에이전트를 기능이 아니라 설계 원시요소로 다룬다.

Orca의 차별점은 병렬 격리다. 각 태스크가 독립 worktree를 가지므로 여러 에이전트가 같은 파일을 덮어쓰지 못한다. dev.to 리뷰는 이를 "에디터 위에 덧붙인 기능이 아니라 병렬 에이전트를 설계 원시요소로 다룬 첫 도구"로 평가했다.

멀티 에이전트 비교도 강점이다. 같은 문제에 Claude Code·Codex·Cursor를 동시에 붙이고 세 결과를 나란히 비교한다. 최선의 조각만 골라 합치는 cherry-pick 흐름이 dev.to가 꼽은 가장 설득력 있는 데모였다.

비용 구조는 경쟁 도구와 반대다. Orca 자체는 무료·MIT다. 아래는 월 구독 비용 비교다.

```
월 구독 비용 (1칸 = $5)
- Orca         ░░░░░░░░ $0
- GitHub Copilot ▓▓▓▓▓▓░░ $10~39
- Windsurf     ▓▓▓░░░░░ $15+
- Cursor       ▓▓▓▓░░░░ $20+

출처: dev.to·opensourcealternatives.to, 2026-07 기준
```

벤더 중립도 핵심이다. 자체 모델·IDE에 묶인 Cursor·Windsurf와 달리, Orca는 40종 에이전트 사이에서 자유롭게 갈아탄다. X(옛 Twitter) 커뮤니티는 특히 멀티 계정 핫스왑을 채택 동인으로 지목했다. 2026년 5~6월 Anthropic·OpenAI가 레이트 리밋을 조인 국면에서, Claude 계정 간 실시간 전환이 "여러 Claude 등급을 어떻게 버티나"라는 현장 불만의 답이 됐다는 평가가 잇따랐다. 이 반응은 정성 인용이며 별도 정량 검증은 없다.

개발 속도도 신호다. 하루 3~4회 릴리스, 누적 6,524커밋으로 변경 로그가 사실상 기능 명세서 역할을 한다.

**함의 (So what)**
- **[조직]** 이미 에이전트 CLI를 여러 개 쓰는 팀이라면, 이번 분기 무료 PoC로 tmux·브랜치 수작업을 대체 검증한다.
- **[산업]** Cursor·Windsurf·Copilot이 단일 에이전트 구독을 파는 사이, Orca는 그 위 조율 계층을 무료로 가져간다.

**지켜볼 것**: 심층 통합 에이전트가 4종에서 몇 종으로 늘어나는지.

### 2-3. 단점/한계 — 무료 뒤에 숨은 쿼터·용량·플랫폼 제약

**핵심 한 줄**: 구독비는 0이지만 API 쿼터와 디스크가 대신 청구된다.

가장 큰 실제 비용은 API 쿼터 배수 소모다. 에이전트 3개를 병렬로 돌리면 API 쿼터를 3배 쓴다. 무료 앱이라는 표현은 도구 값이지 사용 값이 아니다.

리소스 부담도 있다. Electron 기반이라 설치 용량은 약 250MB, 런타임 메모리는 400~800MB다. 여러 worktree를 띄우면 node_modules가 디스크에 누적된다. 이 디스크 관리 문제는 Product Hunt 런치에서 실사용자가 직접 제기했다.

플랫폼 제약도 남는다. Linux는 AppImage 형식만 지원한다. 모바일 동반 앱은 데스크톱 세션이 켜져 있어야 작동하고, SSH 원격 worktree는 대상 머신에 Orca가 미리 깔려 있어야 한다.

보안은 저위험이지만 검토 대상이다. 2026-04-26 스캔에서 의존성 중간 취약점 4건(DOMPurify의 mutation-XSS, Mermaid, Monaco-editor, UUID 경계 검사)이 나왔다. 고위험 이슈는 없어 "안전하게 시도 가능" 판정을 받았다. 다만 셸 실행·파일시스템·네트워크 접근 권한을 갖기에 에이전트 안전성 점수는 65/100으로, 설치 전 검토가 권장된다.

문서 정합성도 소소한 흠이다. dev.to 리뷰는 Apache 2.0 라이선스를 언급했으나 공식 사이트·GitHub는 MIT다. 초기 버전 표기이거나 리뷰 오기로 보이며, 도입 판단에는 공식 MIT를 기준으로 삼는다.

**함의 (So what)**
- **[조직]** 병렬도(2개·3개·5개)별 API 소모를 사전 측정해 월 쿼터 예산을 다시 잡는다.
- **[산업]** 무료 오픈소스 조율 계층이 늘수록, 유료 IDE의 가치는 모델·통합 품질로 좁혀진다.

**지켜볼 것**: node_modules 디스크 누적을 해결하는 공유 캐시·정리 기능이 릴리스에 들어오는지.

### 2-4. 경쟁 포지셔닝 좌우 비교 — 무엇이 달라졌는가

| 차원 | Cursor / Windsurf / Copilot | Orca |
|------|------|------|
| 멀티 에이전트 | 단일 에이전트 중심 | 40종+ 병렬 1급 |
| 월 비용 | $10~39/월 구독 | $0 (BYO 구독) |
| 락인 | 자체 모델·IDE 종속 | 벤더 중립, 40종 교체 |
| 워크트리 격리 | 수동 스크립트 | 태스크당 자동 격리 |
| 라이선스 | 독점 | MIT 오픈소스 |
| 모바일 | 없음 | iOS·Android 동반 앱 |

**왜 진짜 중요한가**
개별 모델은 이미 충분히 좋다. 진짜 마찰은 여러 모델을 혼돈 없이 조율하는 데 있다. Orca는 그 조율 계층을 유료 IDE의 부가 기능이 아니라 무료 기본 인프라로 재정의했다. 모델 하나를 더 잘 붙이는 경쟁이 아니라, 열 개를 동시에 안 깨뜨리고 굴리는 경쟁으로 경쟁축이 옮겨갔다.

다음 섹션은 이 변화가 우리 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 조율 계층이 무료가 되면 경쟁은 통합 품질로 좁혀진다

이 섹션은 "Orca의 등장이 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원 — 도구값 0을 쿼터 예산으로 번역해야 한다

병렬 에이전트 도입의 손익은 구독비가 아니라 API 쿼터에서 갈린다. Orca는 무료지만, 3개 병렬은 쿼터 3배다. 도입 검토의 첫 계산은 "몇 개를 동시에 돌릴 때 월 쿼터가 얼마인가"다.

Stably AI가 공개한 이전 고객 사례는 병렬 조율의 상한을 짐작하게 한다. OpenArt는 ARR(Annual Recurring Revenue, 연간 반복 매출) $16M까지 성장했고, Tofu는 주간 40시간 이상의 엔지니어링 시간을 절감했다. 이 수치는 Orca가 아니라 Stably의 QA 제품 사례이므로 직접 이식은 금물이다.

- **[조직]** 엔지니어링 리드가 이번 분기 3개 에이전트 PoC를 돌리고 병렬도별 쿼터 소모를 계측한다.
- **[조직]** 셸·파일시스템 권한을 감안해 보안팀이 설치 전 권한 범위를 리뷰한다.

### 3-2. 산업 차원 — 경쟁축이 에디터에서 컨트롤 플레인으로 이동한다

IDE 시장의 경쟁 지점이 바뀌고 있다. Cursor·Windsurf·GitHub Copilot은 단일 에이전트가 붙은 에디터를 유료로 판다. Orca는 그 위에서 여러 에이전트를 조율하는 컨트롤 플레인을 무료로 가져간다.

opensourcealternatives.to는 Orca를 Cursor·GitHub Copilot·Devin AI의 오픈소스 대안으로 분류했다. 다만 단일 에이전트로 소규모 로컬 변경만 한다면 단순 에디터로 충분하다는 단서를 달았다. 즉 Orca의 표적은 이미 여러 CLI 에이전트를 동시에 굴리는 팀이다.

- **[산업]** Cursor·Windsurf가 모델·통합 품질로 차별화를 좁히는 사이, Orca·OpenCode 같은 무료 조율 계층이 저변을 넓힌다.
- **[산업]** 40종 에이전트를 중립으로 품는 구조는 특정 모델 벤더의 락인 전략을 약화시킨다.

### 3-3. 패러다임 차원 — 병렬 에이전트가 기능에서 설계 단위로 격상된다

가장 근본적인 변화는 병렬성의 지위다. 과거 병렬 에이전트는 tmux 판과 브랜치 저글링으로 억지로 흉내 내는 수작업이었다. Orca는 이를 태스크당 worktree라는 1급 설계 단위로 승격했다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "코딩 에이전트는 한 번에 하나씩 단일 브랜치에서 돌린다" | "열 개를 각자 격리된 체크아웃에서 동시에 돌리고 비교한다" |
| "에디터가 개발 환경의 중심이다" | "에이전트 컨트롤 플레인이 개발 환경의 중심이다" |

- **[패러다임]** 단일 에이전트·단일 브랜치 워크플로우에서 분산 병렬 개발로 전제가 바뀌었다.

### 3-4. 권위 인용 (공식 포지셔닝)

> **Stably AI 공식 포지셔닝 (onorca.dev)** · 2026-07-13 · [onorca.dev](https://www.onorca.dev/)
>
> "Orca is the Agent Development Environment for shipping with coding agents — treating parallel agents as design primitives rather than features bolted on top of an editor."
>
> *Orca는 코딩 에이전트로 제품을 출시하기 위한 ADE다. 병렬 에이전트를 에디터에 덧붙인 기능이 아니라 설계 원시요소로 다룬다.*
>
> 컨텍스트: 공동창업자 Jinjing Liang(전 Google Chrome 시니어 엔지니어)의 verbatim 발언은 확보하지 못해 공식 포지셔닝 문구로 대체했다. Liang의 복잡 시스템 조율 경력이 이 제품 철학의 배경이다.

**왜 진짜 중요한가**
조율 계층이 무료 오픈소스가 되면, 유료 도구가 지킬 해자는 모델 품질과 통합 완성도로 좁혀진다. 우리 조직에게 이 변화는 도구 선택 기준을 "어떤 IDE를 사느냐"에서 "어떤 에이전트 조합을 어떻게 조율하느냐"로 옮긴다는 뜻이다.

다음 섹션은 향후 전망과 구체적 행동 계획을 본다.

---

## 4. 향후 전망 — 60일 안에 무료 PoC로 조율 병목을 검증하라

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직이 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | 하루 3~4회 릴리스 케이던스가 유지되며 심층 통합 에이전트가 4종을 넘는다 (가능성 높음 >60%) | 2026-Q4 changelog / 릴리스 케이던스가 주 1회 이하로 떨어지면 기각 |
| **H2 (중기)** | 1~2년 | 무료 조율 계층이 확산되며 유료 IDE가 모델·통합 품질로 차별화를 좁힌다 (시나리오 <60%) | 2027년 경쟁 도구 가격·기능 발표 / 유료 IDE가 병렬 조율을 기본 무료화하면 기각 |
| **H3 (장기)** | 3~5년 | 병렬 에이전트 조율이 표준 개발 워크플로우로 안정기에 진입한다 (시나리오) | 2029년 개발자 서베이 / 단일 에이전트 워크플로우가 여전히 다수면 기각 |

성숙도는 회복기(Slope)로 판단한다. 근거는 GitHub 스타 17,300개, 40종 에이전트 지원, 하루 3~4회 릴리스라는 실사용·개발 밀도다. 도입 즉시성은 즉시(이번 분기)다. 오픈소스 무료 배포라 진입장벽이 낮다.

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| API 쿼터 배수 소모로 실비용 급증 | 높음 | 병렬도별 쿼터 사전 계측, 월 예산 상한 설정 |
| 셸·파일시스템 권한 기반 보안 노출 | 중간 | 보안팀 권한 리뷰, 격리 환경 우선 도입 |
| Electron 리소스·node_modules 디스크 누적 | 중간 | 워크스테이션 사양 확인, 정기 worktree 정리 |
| 팀 규모 4명 스타트업 지속성 | 중간 | MIT 오픈소스라 포크 가능, 커밋 활동 모니터링 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | 3개 에이전트 병렬 PoC 실행 + 쿼터 소모 계측 | 엔지니어링 리드 | ~60일 | 수작업 대비 조율 시간 절감률 측정 |
| **Now** | 셸·파일시스템 권한 보안 리뷰 | 보안 담당 | ~30일 | 권한 범위 승인/반려 결정 |
| **Next (3~6개월)** | 검증 성공 시 팀 표준 워크플로우 편입 + 쿼터 예산 확정 | 엔지니어링 매니저 | 3~6개월 | 팀 채택률, 월 API 비용 상한 |
| **Later (6개월+)** | 릴리스 케이던스·심층 통합 확장·경쟁 도구 대응 모니터링 | 기술 기획 | 6개월+ | 분기별 changelog·경쟁사 발표 추적 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: 병렬 에이전트 조율 도구를 무료 PoC로 검증할지 여부. 판단 기준은 팀의 동시 에이전트 사용 빈도다.
- **다음 단계**: 3개 에이전트 병렬 워크플로우 PoC 실행 | 책임자: 엔지니어링 리드 | 일정: 60일 이내
- **후속 보고 시점**: 2026-Q4 PoC 결과 리뷰

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다. 특히 H1 예측(릴리스 케이던스 유지·심층 통합 4종 초과)을 2026-Q4에 검증한다.

**왜 진짜 중요한가**
단기·중기·장기 전망은 하나의 흐름으로 연결된다. Orca가 무료로 여는 조율 계층은 지금은 얼리어답터의 도구지만, 병렬 에이전트가 표준으로 자리 잡는 순간 도구 선택 기준 자체가 바뀐다. 60일 PoC는 그 전환 앞에 조직을 미리 준비시킬 저비용 옵션이다.

---

## Appendix

### A. 제품 스펙 상세

| 항목 | 내용 |
|------|------|
| 제작사 | Stably AI (Lovecast Inc.), San Francisco, 팀 4명 |
| 창업자 | Jinjing Liang (CEO, 전 Google Chrome 시니어 엔지니어) · Neil Parker (CTO, 전 Uber Tech Lead). 둘 다 Cornell 출신 2회 창업자 |
| YC 배치 | Winter 2022 (YC 파트너 Brad Flora) |
| 라이선스 | MIT |
| 주 언어 | TypeScript 96.8% |
| 플랫폼 | macOS(ARM64/Intel)·Windows·Linux(AppImage) + iOS·Android 동반 앱 |
| 이전 제품 | Stably (AI QA 테스팅 플랫폼) |
| GitHub 지표 | 스타 17,300 · 포크 1,400 · 오픈 이슈 562 · PR 741 · 릴리스 812 · 커밋 6,524 · 최신 v1.4.137 (2026-07-12) |

### B. 예상 Q&A

**Q1**: Orca가 정말 무료라면 수익 모델은 무엇인가?
**A1**: 현재 앱은 MIT 오픈소스로 무료다. 사용자는 자기 Claude·Codex 구독을 연결한다(BYO). 공개된 유료 플랜은 없으며, 팀 규모 4명 스타트업의 지속성은 도입 시 모니터링 대상이다.

**Q2**: 단일 에이전트만 쓰는 팀도 도입 가치가 있나?
**A2**: 제한적이다. opensourcealternatives.to는 단일 에이전트·소규모 로컬 변경이면 단순 에디터로 충분하다고 평가했다. Orca의 표적은 여러 CLI 에이전트를 동시에 굴리는 팀이다.

**Q3**: 보안은 안전한가?
**A3**: 2026-04-26 스캔에서 중간 취약점 4건이 나왔으나 고위험 없음 판정을 받았다. 셸·파일시스템·네트워크 권한을 갖기에 에이전트 안전성 65/100으로 설치 전 리뷰가 권장된다.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| ADE | Agent Development Environment | 에이전트 개발 환경 |
| CLI | Command-Line Interface | 명령줄 인터페이스 |
| IDE | Integrated Development Environment | 통합 개발 환경 |
| BYO | Bring Your Own | 자기 구독을 연결해 쓰는 방식 |
| PoC | Proof of Concept | 개념검증 |
| TCO | Total Cost of Ownership | 총소유비용 |
| ARR | Annual Recurring Revenue | 연간 반복 매출 |
| XSS | Cross-Site Scripting | 크로스사이트 스크립팅 취약점 |
| worktree | git worktree | 하나의 저장소에서 여러 작업 트리를 독립 실행하는 git 기능 |

## 출처

1. [Orca — 공식 사이트](https://www.onorca.dev/) — 2026-07-13 (Tier 0)
2. [What is Orca? — Orca Docs](https://www.onorca.dev/docs) — 2026-07-13 (Tier 0)
3. [Supported agents — Orca Docs](https://www.onorca.dev/docs/agents/supported) — 2026-07-13 (Tier 0)
4. [Orca Changelog](https://www.onorca.dev/changelog) — 2026-07-13 (Tier 0)
5. [GitHub - stablyai/orca](https://github.com/stablyai/orca) — 2026-07-13 (Tier 0)
6. [Stably AI (Orca) — Y Combinator](https://www.ycombinator.com/companies/stably-ai-orca) — 2026-07-13 (Tier 0)
7. [Orca Review: The IDE Built for Parallel Coding Agents — DEV Community](https://dev.to/andrew-ooo/orca-review-the-ide-built-for-parallel-coding-agents-15df) — 2026-07-13 (Tier 1)
8. [Orca Runs Ten Coding Agents at Once — Medium](https://medium.com/@creativeaininja/orca-runs-ten-coding-agents-at-once-without-letting-them-overwrite-each-other-9287dd10f6cf) — 2026-07-13 (Tier 1)
9. [Releases · stablyai/orca — GitHub](https://github.com/stablyai/orca/releases) — 2026-07-13 (Tier 2)
10. [orca: Open Source Alternative to Cursor and GitHub Copilot](https://www.opensourcealternatives.to/item/orca) — 2026-07-13 (Tier 2)
11. [Orca IDE: Worktree IDE for AI Coding Agents — EveryDev.ai](https://www.everydev.ai/tools/orca-ide) — 2026-07-13 (Tier 2)
12. [orca - AI Agents on GitHub | SkillsLLM](https://skillsllm.com/skill/orca) — 2026-07-13 (Tier 3)
13. [Orca - AI Agent Skill | Open Agent Skill](https://www.openagentskill.com/skills/stablyai-orca) — 2026-07-13 (Tier 3)
14. [Orca ADE — X/Twitter (@orca_build)](https://x.com/orca_build) — 2026-07-13 (Tier 3)
15. [Orca — Product Hunt](https://www.producthunt.com/products/orca-5) — 2026-07-13 (Tier 3)

![Orca — The Worktree IDE for AI Coding Agents](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260713/20260713_marketing_key_content_03.webp)
*(Orca — The Worktree IDE for AI Coding Agents, 출처: https://www.onorca.dev/changelog)*


![Orca - OpenAgentSkill](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260713/20260713_marketing_architecture_01.webp)
*(Orca - OpenAgentSkill, 출처: https://www.openagentskill.com/skills/stablyai-orca)*


*Tier 분포*: Tier 0 (1차) 6건 / 총 15건 = **40%**. Tier 1 2건. Tier 2 3건. Tier 3 4건(27%). Tier 3는 목표(≤20%)를 초과하나, 제품 채택 동기·실사용 우려를 정성 인용으로만 활용했고 모든 수치는 Tier 0·독립 리뷰로 교차검증했다.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제. topic_type: product.*
*생성: 2026-07-13*

<!-- nav-start -->
---

← [이전 2026-07-12](<20260712-AI-심층분석-chatgpt-work>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-15](<20260715-AI-심층분석-mesh-llm-mesh-agent>) →
<!-- nav-end -->
