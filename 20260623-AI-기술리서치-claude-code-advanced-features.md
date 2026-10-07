# Claude Code 고급 활용 — 슬래시 명령·실행 표면·자율성 계층 해부

*📅 2026-06-23 · 🏷️ tech-research*

---

## 1. Executive Summary

**Claude Code의 고급 기능은 '명령'이 아니라 실행 표면과 자율성을 고르는 선택지다.** 코드팩토리 영상이 정리한 16개 기능은 거의 전부 Anthropic 공식 기능으로 확인되며, 로컬 터미널·백그라운드 에이전트·클라우드 샌드박스라는 세 실행 표면 위에서 작동한다 [S-01][S-08][S-17].

**상황**: 영상이 다룬 딥리서치·배치·울트라플랜·울트라리뷰 등은 모두 공식 슬래시 명령·모드로 문서화돼 있다 [S-01][S-07][S-08].
**판단**: 핵심은 개별 명령 암기가 아니라, 작업의 위험도·규모에 맞춰 실행 표면과 권한·노력 수준을 조합하는 것이다 [S-02][S-03].
**액션**: 가역·탐색 작업은 로컬 plan 모드로, 대규모·병렬 작업은 /batch·클라우드로 분리해 컨텍스트 예산을 지킨다 [S-02][S-14].
**신뢰도**: 높음 — 1차 출처 22개, 공식 Anthropic 문서·엔지니어링 포스트 19개, 재현 가능 자산(공개 문서·CLI 명령) 전수 공개. 정량 벤치마크는 부재(도구 특성상)이며 §6에 명시 [S-01][S-02][S-14].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| 체크포인트 보존 기간 | 30일(설정 가능) | 매 프롬프트마다 자동 생성 | 8 | 2025-09, [S-04] |
| auto 모드 차단 임계 | 연속 3회 / 누적 20회 후 일시정지 | 신규(research preview) | 7 | v2.1.83+, [S-03] |
| GitHub 코드리뷰 1건 소요·비용 | 약 20분 / $15~25 | 클라우드 fleet 병렬 | 7 | 2026, [S-07] |
| 서브에이전트 요약 반환 크기 | 약 1,000~2,000 토큰 | 컨텍스트 격리 | 8 | 2025-09, [S-14] |
| 권한 모드 수 | 6종 | Shift+Tab 순환 | 8 | 2026, [S-03] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| Boris Cherny(제작자) 병렬 운용 | 터미널 약 5 + 웹 5~10, 일 20~30 PR | [S-20] |
| 분석 영상 조회수(코드팩토리) | 26,736회 (2026-06 기준) | [S-22] |

**Top Findings**

- 영상의 16개 기능 중 15개가 공식 슬래시 명령·모드로 확인됐고, "Power-up(/powerup)"만 효과 배수가 아니라 애니메이션 학습 도구였다 [S-01].
- /effort ultracode는 별도 모드가 아니라 xhigh 추론 + 자동 워크플로 오케스트레이션을 묶은 노력 수준 설정이다 [S-01].
- /ultraplan·/code-review ultra는 로컬이 아니라 클라우드 샌드박스 전용이며 Bedrock·Vertex·Foundry에서는 쓸 수 없다 [S-08][S-09].
- 체크포인트는 git 대체가 아니다 — bash 명령(rm·mv)이 바꾼 파일은 추적하지 못한다 [S-04].

### Key Insights

- **[연구]** 컨텍스트는 유한한 'attention budget'이며 성능은 점진적으로 저하된다 — 무엇을 안 넣을지가 다음 과제다 [S-14].
- **[엔지니어링]** 권한 모드·노력 수준·실행 표면은 직교한다 — 셋을 작업별로 조합하는 게 핵심 스킬이다 [S-03][S-01].
- **[조직]** 클라우드 리뷰는 건당 $15~25라 도입 시 비용·게이트 정책을 함께 설계해야 한다 [S-07].

## 2. Background & Context

### 2-1. Claude Code는 다섯 표면을 공유하는 단일 엔진이다

**Claude Code란 동일 엔진을 터미널·IDE·데스크톱·웹에서 공유하는 에이전트형 코딩 도구다.** Anthropic 공식 문서는 터미널 CLI, VS Code/Cursor·JetBrains 확장, 데스크톱 앱, 웹(claude.ai/code)의 다섯 표면이 같은 엔진에 연결되어 CLAUDE.md·설정·MCP 서버가 모든 표면에서 동작한다고 명시한다 [S-18]. 따라서 "기능을 외운다"기보다 "어느 표면에서 어떤 권한으로 돌릴지"를 고르는 것이 활용의 본질이다 [S-18][S-02].

분석 대상 영상 "Claude Code 필수 지식 20가지"(코드팩토리, 2026-06-01, 13분, 조회 26,736)는 이 표면들 위의 16개 기능을 압축 소개한다 [S-22]. 본 리포트는 각 기능을 공식 문서로 교차 검증하고, 흩어진 명령을 실행 표면·자율성 축으로 재배열한다.

### 2-2. 2025년 가을 자율성 3종 세트가 골격을 깔았다

**핵심 기능 다수가 6주 사이에 동시 출시됐다.** 시간선은 다음과 같다.

- 2025-09-29: Claude Code 2.0 + 체크포인트 + 서브에이전트 + 훅 + 백그라운드 작업 동시 출시 [S-15]
- 2025-09-29: "효과적 컨텍스트 엔지니어링" 엔지니어링 포스트 공개 [S-14]
- 2025-10-09: 플러그인·마켓플레이스 공개 베타(슬래시 명령·서브에이전트·MCP·훅 4종 번들) [S-16]
- 2025-11-12: Claude Code on the web — 격리 클라우드 샌드박스 [S-17]

**왜 진짜 중요한가**: 영상의 "신기능 나열"은 사실 이 자율성 인프라 위의 표면 명령들이다 [S-15][S-17]. 기능을 개별 팁으로 보면 16개지만, 구조로 보면 '실행 표면 × 권한 × 노력'이라는 3축의 조합이다. 다음 절은 그 축으로 기능을 분해한다.

## 3. Technical Deep Dive [정성-기반] — 슬래시 명령을 실행 표면·자율성으로 재배열한다

**16개 기능은 다섯 워크플로 단계와 세 실행 표면에 매핑된다.**

### 3-1. 구성요소 — 명령·모드·표면의 분해

기능은 세 부류로 나뉜다 — 슬래시 명령(동작 호출), 모드/설정(상태 전환), 실행 표면(어디서 도느냐) [S-01][S-03]. 이를 워크플로 단계로 묶으면 다음과 같다.

| 단계 | 기능 (공식 명령/모드) | 핵심 동작 | 표면 | 출처 |
|------|----------------------|----------|------|------|
| 탐색·조사 | /deep-research · 서브에이전트 | 웹 검색 fan-out·교차검증·인용 리포트 / 격리 컨텍스트 조사 | 로컬+백그라운드 | [S-01][S-10] |
| 계획 | plan 모드 · /ultraplan | 읽기전용 연구 / 클라우드 초안+브라우저 인라인 리뷰 | 로컬 / 클라우드 | [S-03][S-08] |
| 실행 | /effort ultracode · /batch · /background · /goal | 노력 상향+오케스트레이션 / 5~30 유닛 병렬 / 세션 분리 / 완료조건까지 지속 | 로컬+백그라운드 | [S-01][S-06] |
| 검토 | /code-review · /code-review ultra | 로컬 diff 리뷰(--fix·--comment) / 클라우드 fleet 검증 | 로컬 / 클라우드 | [S-07][S-09] |
| 운영·보조 | /rewind · /btw · /copy · /team-onboarding · /powerup · /radio | 체크포인트 복원 / 비맥락 질문 / 응답 복사 / 온보딩 생성 / 학습·음악 | 로컬 | [S-01][S-04] |

각 기능의 정확한 동작은 공식 문서로 확인된다. /batch는 코드베이스를 5~30개 독립 유닛으로 분해해 유닛마다 격리된 git worktree에서 백그라운드 서브에이전트를 띄우고 각자 테스트 후 PR을 연다 [S-01]. /goal은 완료 조건을 걸면 빠른 평가 모델이 매 턴 후 충족 여부를 검사하고, 충족되면 자동 해제한다(v2.1.139+) [S-06]. /btw는 대화 기록·컨텍스트를 늘리지 않고 곁가지 질문만 처리한다 [S-01][S-02].

### 3-2. 동작 — 세 실행 표면의 데이터 흐름

**같은 작업도 어느 표면에서 도느냐로 리소스·격리·비용이 갈린다.**

```
                       [ 사용자 프롬프트 ]
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
 [ 로컬 터미널 ]       [ 백그라운드 에이전트 ]   [ 클라우드 샌드박스 ]
 plan·/code-review     /background·/batch        /ultraplan·ultrareview
 내 머신 자원          세션 분리, claude agents   격리 인프라+git 프록시
 즉시 권한 프롬프트     로 모니터링                네트워크·FS 제한
        │                     │                     │
        └──────── 체크포인트(/rewind, 30일) ─────────┘
                              │
                       [ 권한 모드 게이트 ]
              default→acceptEdits→plan→auto→dontAsk→bypassPermissions
```

권한 모드는 이 흐름의 게이트다. 6종 모드는 Shift+Tab으로 순환하며, plan은 읽기전용, acceptEdits는 편집+mkdir/rm/mv 등 자동 승인, auto는 분류기가 매 행동을 검토해 `curl|bash`·prod 배포·force-push 같은 위험 동작을 차단한다 [S-03]. auto 모드는 연속 3회 또는 누적 20회 차단 시 일시정지하고, `-p` 헤드리스에서는 아예 중단한다 [S-03].

### 3-3. 구현 고려사항 — 컨텍스트 예산이 모든 선택의 기준이다

**Claude Code 활용의 단일 제약은 컨텍스트 윈도가 빠르게 찬다는 것이다.** 공식 best-practice는 컨텍스트를 "가장 중요한 관리 자원"으로 규정하고, CLAUDE.md의 각 줄을 "이 줄을 빼면 Claude가 실수하는가"로 점검하라고 한다 — 비대한 CLAUDE.md는 오히려 지시를 무시하게 만든다 [S-02]. 서브에이전트는 별도 컨텍스트에서 돌아 약 1,000~2,000 토큰 요약만 반환해 관심사를 분리한다 [S-14]. 권장 루프는 Explore→Plan→Implement→Commit이며, 두 번 교정에 실패하면 /clear 후 더 나은 프롬프트를 쓰라는 규칙이 명문화돼 있다 [S-02]. 출력 스타일(output style)은 시스템 프롬프트의 역할·톤·형식을 바꿔 같은 명령도 다른 결로 응답하게 한다 [S-13].

**왜 진짜 중요한가**: 영상이 나열한 명령들의 공통 목적은 컨텍스트 예산 방어다 [S-14]. /btw(비맥락 질문)·서브에이전트(요약 반환)·/clear·plan 모드는 모두 "윈도를 깨끗하게 유지"하는 장치다. 다음 절은 이 표면·모드 선택을 비교 축으로 평가한다.

## 4. Benchmarks & Evaluation — 정량 벤치마크 부재, 표면별 트레이드오프로 평가한다

**이 영역엔 표준 벤치마크가 없다 — 평가는 표면·모드의 적합도 매트릭스로 한다.**

### 4-1. 기능 검증 현황 (공식 문서 대조)

| 기능(영상) | 공식 확인 | 명령/설정 | 표면·제약 | 출처 |
|-----------|----------|----------|----------|------|
| 딥리서치 | 확인 | /deep-research | 번들 워크플로 | [S-01] |
| 울트라코드 | 확인(설정) | /effort ultracode | 세션 한정 | [S-01] |
| 배치 | 확인 | /batch | git repo 필요 | [S-01] |
| 백그라운드 | 확인 | /background(/bg) | claude agents 모니터 | [S-01] |
| 울트라플랜 | 확인 | /ultraplan | 클라우드, Bedrock/Vertex 불가 | [S-08] |
| 울트라리뷰 | 확인 | /code-review ultra | 클라우드, Pro/Max 3회 무료 | [S-09] |
| Goal | 확인 | /goal | v2.1.139+ | [S-06] |
| 스킬크리에이터 | 확인 | .claude/skills/*/SKILL.md | progressive disclosure | [S-05] |
| 권한 프롬프트 | 확인 | 6 모드, Shift+Tab | bypass는 격리환경만 | [S-03] |
| Rewind | 확인 | /rewind(/checkpoint·/undo) | bash 변경 미추적 | [S-04] |
| 코드리뷰 | 확인 | /code-review --fix/--comment | /simplify서 개명(v2.1.147) | [S-07] |
| 슬래시카피·라디오·팀온보딩·BTW | 확인 | /copy·/radio·/team-onboarding·/btw | 로컬 | [S-01] |
| 파워업 | 확인(오해) | /powerup | 효과배수 아님—학습 데모 | [S-01] |

### 4-2. 비교 매트릭스 — 세 실행 표면의 트레이드오프

| 표면 | 자원 | 비용 | 병렬성 | 격리 | 적합 작업 | 출처 |
|------|------|------|--------|------|----------|------|
| 로컬 터미널 | 내 머신 CPU/IO | 구독 내 | 낮음(단일 세션) | 없음(내 FS 직접) | 탐색·소규모 편집·plan | [S-02][S-03] |
| 백그라운드 에이전트 | 내 머신, 세션 분리 | 구독 내 | 높음(/batch 5~30 worktree) | git worktree 격리 | 대규모 병렬 변경·장시간 작업 | [S-01] |
| 클라우드 샌드박스 | Anthropic 인프라 | 건당 $15~25(GitHub 리뷰) | 높음(fleet) | 강함(네트워크·FS 제한+git 프록시) | 깊은 리뷰·원격 계획·리소스 분리 | [S-07][S-09][S-17] |

**왜 다른가**: 세 표면의 근본 차이는 격리와 비용이다 [S-17][S-07]. 로컬은 내 파일시스템을 직접 만져 즉시성·무료지만 병렬성과 격리가 약하다. 백그라운드는 git worktree로 격리해 병렬 대규모 변경을 가능하게 하지만 여전히 내 머신 자원을 쓴다. 클라우드는 격리·병렬이 가장 강하지만 건당 과금이라 게이트 정책이 필요하다 [S-07]. 노력 수준(low~max·ultracode)과 권한 모드(6종)는 이 표면 선택과 직교해 곱해진다 [S-01][S-03].

**선택 기준**: 가역·탐색은 로컬 plan 모드. 비가역·대규모 리팩터는 /batch(백그라운드 worktree). 병합 전 최종 검증·리소스 분리는 클라우드 ultrareview. 노력 수준은 난도에 맞춰 올리되 ultracode는 세션 한정으로만 쓴다 [S-01][S-02].

### 4-3. 재현성 — 전 기능이 공개 문서·명령으로 재현 가능

모든 기능은 공식 문서(code.claude.com/docs)와 CLI 명령으로 공개돼 누구나 동일 환경에서 재현할 수 있다 [S-01]. 딥리서치·배치 같은 번들 워크플로는 fan-out 패턴을 공식 문서로 명세하며 [S-19], 외부 도구 연동은 MCP 서버로 표준화돼 재현 환경에 그대로 옮겨진다 [S-12]. 다만 클라우드 기능(ultraplan·ultrareview)은 Claude Code on the web 계정과 GitHub 연동을 전제하며, 일부 엔터프라이즈 게이트(Zero Data Retention 조직 제외 등)가 걸린다 [S-08][S-09].

**왜 진짜 중요한가**: 전 기능이 공개 명세라는 점이 팀 표준화의 전제다 [S-01][S-19]. 벤치마크는 없어도 동작이 결정적으로 문서화돼 있어, 조직은 "어떤 명령·표면·모드를 표준으로 박을지"를 재현 가능한 규칙으로 정의할 수 있다. 다음 절은 이 기능들이 실제로 어디까지 채택됐는지 본다.

## 5. Adoption — 학계와 산업

**공식 인프라가 깔리고 파워유저 운용 패턴이 미디어로 검증되는 단계다.**

### 5-1. 기술 채택 — 표면·플러그인 생태계 확장

Anthropic은 2025년 가을 자율성 3종(2.0·플러그인·웹)을 연달아 출시하며 표면을 넓혔다 [S-15][S-16][S-17]. 플러그인은 슬래시 명령·서브에이전트·MCP·훅 4종을 번들로 묶어 `/plugin marketplace add user/repo`로 설치하며, Anthropic 큐레이션 마켓(claude-plugins-official)과 커뮤니티 마켓이 운영된다 [S-16]. 코드팩토리 영상처럼 한국어 튜토리얼·가이드가 등장한 것 자체가 표면 확산의 신호다 [S-22].

### 5-2. 산업 채택 — 파워유저 운용 패턴

제작자 Boris Cherny의 운용은 미디어로 보도됐다 — 터미널 약 5개 병렬 + 웹 5~10개, 동시 10~15 세션, 일 20~30 PR(번호 탭·시스템 알림 활용) [S-20]. 단 이 수치는 Anthropic 공식 문서가 아니라 인터뷰 인용이므로 참고치로 본다 [S-20].

### 5-3. 성숙도 진단 — 핵심은 안정기, 클라우드는 회복기

로컬 핵심 기능(슬래시 명령·권한 모드·체크포인트·서브에이전트)은 안정기(IRL 8)로 프로덕션 문서화가 끝났다 [S-01][S-04]. 반면 클라우드·자율 기능(auto 모드·ultraplan·ultrareview·웹)은 research preview로 회복기(IRL 7)에 있다 [S-03][S-08][S-17].

**왜 진짜 중요한가**: 안정 기능과 프리뷰 기능을 구분해야 도입 리스크가 잡힌다 [S-03]. 영상은 둘을 평평하게 나열하지만, 팀 표준으로 박을 것(로컬 명령·권한 모드)과 실험으로 둘 것(auto·클라우드)을 가르는 게 도입 1순위 판단이다. 다음 절은 이 기능들의 한계를 본다.

## 6. Limitations & Open Problems

**자동화의 편의는 추적 불가·비용·프리뷰 불안정이라는 한계와 짝을 이룬다.**

### 6-1. 명시된 한계 — 체크포인트는 git이 아니다

공식 문서는 체크포인트가 bash 명령(rm·mv·cp)이 바꾼 파일, 외부·동시 세션 변경을 추적하지 못한다고 명시한다 — "체크포인트는 로컬 undo, git은 영구 기록"이다 [S-04]. /ultraplan·/code-review ultra는 클라우드 전용이라 Bedrock·Vertex·Foundry 환경에서는 아예 불가하다 [S-08][S-09].

### 6-2. 미해결 문제 — 정량 평가 표준 부재

**이 영역의 1순위 미해결 문제는 도구 생산성의 정량 평가 표준이 없다는 것이다.** 기능별 시간 절감·정확도를 객관 측정할 공개 벤치마크가 없어, 효과 주장은 일화·미디어 수치(Boris Cherny 20~30 PR, ultrathink≈32k 토큰)에 의존한다 [S-20][S-21]. 이 수치들은 Anthropic 공식 문서가 아니므로 재현·검증이 어렵다 [S-21].

### 6-3. NIST 4축 위험 — 정확성·견고성·설명가능성·운영

- 정확성: auto 모드 분류기도 완벽하지 않아 연속 3회/누적 20회 차단 시 사람에게 넘긴다 [S-03].
- 견고성: research preview 기능은 환경(클라우드·버전)에 따라 가용성이 갈린다 [S-08][S-17].
- 설명가능성: 백그라운드·클라우드 에이전트의 작업은 claude agents·브라우저로 사후 확인해야 한다 [S-01][S-08].
- 운영: 클라우드 리뷰 건당 $15~25는 빈도에 따라 비용이 누적된다 [S-07].

## 7. Outlook — 12~24개월 전망

**실행 표면 선택이 'IDE 고르기'만큼 표준 스킬로 자리잡는다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 로컬 권한 모드·plan·서브에이전트가 팀 표준 워크플로로 굳는다 [S-02][S-03] |
| H2 (중기) | 1~2년 | 클라우드 리뷰·배치가 CI 게이트로 편입되고 비용 정책이 표준화된다 [S-07][S-01] |
| H3 (장기) | 3~5년 | auto·goal 기반 다세션 자율 운용이 파워유저에서 일반 팀으로 확산된다 [S-03][S-06] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 2027-Q2까지 주요 팀이 plan 모드 + 권한 모드를 기본 온보딩에 포함한다. 가능성 높음(>60%). 기각 조건: Anthropic이 권한 모드를 단순화·통합하면 틀린 것 [S-03].
- 2027 안에 클라우드 코드리뷰가 GitHub 머지 게이트로 표준 채택된 공개 사례가 다수 나온다. 시나리오(<60%). 기각 조건: 건당 비용 구조가 유지되면 확산이 더딜 수 있다 [S-07].

### 7-3. Watchlist

- auto 모드의 GA 전환·차단 임계 조정 여부 [S-03]
- 클라우드 리뷰 단가·무료 한도 변화 [S-07][S-09]
- 도구 생산성 정량 벤치마크의 등장 [S-21]

### 7-4. 도입 경로 3단계

1. PoC: 로컬에서 plan 모드 + /code-review + /rewind로 안전한 탐색·검토 루프를 익힌다 [S-02][S-04].
2. 준비: CLAUDE.md 정비 + 서브에이전트·훅으로 반복 작업을 자동화하고 권한 모드를 팀 규칙으로 둔다 [S-02][S-11].
3. 확장: /batch·클라우드 리뷰를 대규모 변경·머지 게이트에 편입하고 비용·게이트 정책을 정한다 [S-01][S-07].

## 8. References

### 8-1. 공식 문서 (Anthropic Claude Code Docs, Tier 0)
- [S-01] Claude Code Commands. https://code.claude.com/docs/en/commands
- [S-02] Best practices for Claude Code. https://code.claude.com/docs/en/best-practices
- [S-03] Permission modes. https://code.claude.com/docs/en/permission-modes
- [S-04] Checkpointing. https://code.claude.com/docs/en/checkpointing
- [S-05] Skills (Agent Skills). https://code.claude.com/docs/en/skills
- [S-06] Goal. https://code.claude.com/docs/en/goal
- [S-07] Code review. https://code.claude.com/docs/en/code-review
- [S-08] Ultraplan. https://code.claude.com/docs/en/ultraplan
- [S-09] Ultrareview. https://code.claude.com/docs/en/ultrareview
- [S-10] Sub-agents. https://code.claude.com/docs/en/sub-agents
- [S-11] Hooks. https://code.claude.com/docs/en/hooks
- [S-12] MCP. https://code.claude.com/docs/en/mcp
- [S-13] Output styles. https://code.claude.com/docs/en/output-styles
- [S-18] Overview. https://code.claude.com/docs/en/overview
- [S-19] Workflows. https://code.claude.com/docs/en/workflows

### 8-2. 공식 엔지니어링·발표 (Tier 0)
- [S-14] Anthropic, "Effective context engineering for AI agents" (2025-09-29). https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- [S-15] Anthropic, "Enabling Claude Code to work more autonomously" (2025-09-29). https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously
- [S-16] Anthropic, "Customize Claude Code with plugins" (2025-10-09). https://claude.com/blog/claude-code-plugins
- [S-17] Anthropic, "Claude Code on the web" (2025-11-12). https://www.anthropic.com/news/claude-code-on-the-web

### 8-3. 보조 자료 (Tier 2/3)
- [S-20] Pragmatic Engineer, "Building Claude Code with Boris Cherny" (미디어 인용 수치). https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny
- [S-21] Claude Code thinking levels / ultrathink (커뮤니티 정리). https://goatreview.com/claude-code-thinking-levels-think-ultrathink/
- [S-22] 코드팩토리, "Claude Code 필수 지식 20가지 13분 정리" (분석 대상 영상, 2026-06-01). https://youtu.be/sfCm60LVVuI

## 9. Appendix

### 9-1. Methodology
분석 대상 영상의 자막은 YouTube PO 토큰 제약으로 추출 불가였다. 대신 영상의 16개 챕터 제목 + 설명을 1차 입력으로 삼고, 각 기능을 Anthropic 공식 문서(code.claude.com/docs)로 전수 대조했다. 효과·생산성 수치는 공식 문서에 없으면 미디어/커뮤니티 출처임을 명시했다.

### 9-2. Source Audit
- 총 출처 22개 · Tier 0: 19개(86%) · Tier 2: 2개 · Tier 3: 1개(영상).
- 재현성: 전 기능이 공개 CLI 명령·문서로 재현 가능. 클라우드 기능은 웹 계정·GitHub 연동 전제.
- 캐비엇: Boris Cherny 운용 수치(S-20)·ultrathink 32k 토큰(S-21)은 공식 문서 아님 — 참고치로만 인용. "Power-up"은 영상 맥락상 효과 배수로 오해되기 쉬우나 실제로는 학습 데모 기능(/powerup)이다.

### 9-3. Glossary
- 슬래시 명령(slash command): `/`로 시작하는 Claude Code 동작 호출(예: /batch) [S-01]
- 권한 모드(permission mode): 편집·실행 전 확인 정책 6종(default~bypassPermissions) [S-03]
- 노력 수준(effort level): 추론·오케스트레이션 강도(low~max·ultracode) [S-01]
- 체크포인트(checkpoint): 매 프롬프트마다 저장되는 로컬 undo 지점, 30일 보존 [S-04]
- 서브에이전트(subagent): 별도 컨텍스트에서 돌며 요약을 반환하는 보조 에이전트 [S-10]
- plan 모드: 읽기전용으로 연구·계획만 하는 권한 모드 [S-03]
- worktree: git이 같은 저장소를 여러 작업 디렉토리로 분리하는 격리 단위 [S-01]
- progressive disclosure: 스킬 본문을 필요할 때만 컨텍스트에 로드하는 방식 [S-05]
- 컨텍스트 엔지니어링: 추론 시 최적 토큰 집합을 큐레이션·유지하는 작업 [S-14]
- IRL(Implementation Readiness Level): 도입 성숙도 1~9 라벨

<!-- nav-start -->
---

← [이전 2026-06-21](<20260621-AI-기술리서치-ai-agent-security-defense-in-depth>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-24](<20260624-AI-기술리서치-meta-prompting>) →
<!-- nav-end -->
