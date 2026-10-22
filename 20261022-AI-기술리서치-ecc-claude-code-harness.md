# ECC는 Claude Code 확장 표면을 전부 채웠고 순서 강제는 텍스트에 맡겼다

*📅 2026-10-22*

---

> 스킬 311개의 이름·설명 100,956자는 200K 컨텍스트 윈도우 스킬 목록 예산(창의 1%)의 12.6~16.8배다. 계획-TDD-리뷰 순서를 검사하는 훅은 27개 엔트리 중 0개다.

기준일 2026-10-22 · 분석 대상: affaan-m/ECC 커밋 90606c8(v2.2.3)과 X 게시글 @angeldot_(2026-10-21) · 정독 출처 15건 · 리포트 유형: 기술 분석

## 1. 요약

ECC(everything-claude-code)는 Claude Code 플러그인 하나에 에이전트 71개, 스킬 311개, 커맨드 97개, 훅 27개 엔트리를 묶은 하네스 구성이다 [발표][S-01][S-03]. 부품은 모두 공식 확장 모델(스킬 점진적 공개, 서브에이전트 격리, 훅 강제)을 따른다 [발표][S-07][S-08]. 스킬 15개로 절차만 주입하는 obra/superpowers와 달리, ECC는 설명 95,503자의 카탈로그에 GateGuard 편집 게이트와 스캐너 AgentShield를 더한다 [계산][S-41][S-05][S-02]. full 설치의 스킬 목록은 200K 윈도우 예산의 12.6~16.8배라서 설명이 잘리는 형태로 비용이 나타날 가능성이 높다 [계산][추론][S-08]. 계획-TDD-리뷰 순서는 텍스트로만 걸려 있고 효과를 잰 독립 평가는 없다 [계산][S-04].

### 핵심 발견

1. **ECC는 공식 확장 표면을 대량으로 묶은 번들이고, 메커니즘은 공식 규약을 따른다.** 에이전트 71개 모두 frontmatter 4키를 쓰고 5개만 color를 더했다 [계산][S-01].
2. **스킬 설명 총량이 목록 예산을 넘어 설명 상당수가 잘릴 수 있다.** 200K 윈도우 12.6~16.8배, 1M 윈도우 2.5~3.4배이고 호출 제어 키를 쓴 스킬은 0개다 [계산][S-05][S-08].
3. **계획-TDD-리뷰 순서를 검사하는 훅은 27개 중 0개다.** `/plan`도 서브에이전트 없이 인라인으로 돈다 [계산][S-03][S-04].
4. **AgentShield는 설정 텍스트를 감점식으로 채점하고 스킬 본문과 라이브 MCP는 거의 보지 않는다.** 스킬 규칙은 2개다 [발표][S-02].
5. **"Anthropic 공식 해커톤 우승"은 근거를 찾지 못했고 부정확하다.** 자기 서술상 수상은 2025-09 Forum Ventures 주최 행사의 zenith.chat이고, ECC 저장소는 2026-01-18에 생겼다 [발표][S-01][S-50][S-48].

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| 번들 구성 | 에이전트 71 · 스킬 311 · 커맨드 97 · 훅 27 | 커밋 90606c8 계수 [계산][S-01][S-03] |
| 상시 스킬 목록 | 100,956자 | 설명 95,503 + 이름 5,453 [계산][S-05] |
| 목록 예산 대비 | 12.6~16.8배(200K) / 2.5~3.4배(1M) | 예산 창의 1%, 3~4자/토큰 가정 [계산][S-08] |
| 순서 검사 훅 | 0 / 27 | hooks.json 전수 [계산][S-03] |
| GateGuard 비용 | 턴 약 45% 증가, 효과 미관측 | 저자 파일럿 72세션 [발표][S-01] |

표 1. ECC 핵심 수치

## 2. 서론: 문제 정의와 이 리포트의 범위

Claude Code를 팀 관행에 맞추는 파일은 세 병목에 걸린다. 상시 로드 항목은 매 턴 컨텍스트를 쓰고 길어지면 준수율이 떨어진다 [발표][S-08][S-12][제3자][S-33]. CLAUDE.md는 "context, not enforced configuration"이라 강제는 훅이 맡는다 [발표][S-12]. 그리고 플러그인은 사용자 권한으로 임의 코드를 실행한다 [발표][S-15].

ECC의 기여는 다섯이다 [발표]. ① 플러그인·설치기 배포와 규칙 분리 [S-01] ② 계획→TDD→리뷰 흐름 문서화 [S-04] ③ 훅 런타임과 GateGuard [S-03] ④ 컨텍스트 프로필 lean@1 제안 [S-05] ⑤ 스캐너 AgentShield [S-02].

계기인 X 게시글(@angeldot_, 2026-10-21)은 68/286/94 규모, 공식 해커톤 우승, OWASP 스캔, 도입 조언을 적었다. 검증 출처가 아니므로 대조 대상으로만 쓴다. 답할 질문은 여섯이다.

1. 구성요소는 언제 컨텍스트에 오르고, 공식 모델과 어디가 다른가.
2. 스킬 수백 개의 시작 비용과 "286개 조언"의 근거는 무엇인가.
3. "Anthropic 공식 해커톤 우승"은 정확한가.
4. 계획·실패 테스트·리뷰는 무엇으로 강제되고 superpowers와 어떻게 다른가.
5. AgentShield는 무엇을 잡고 무엇을 못 잡는가.
6. 설치 경로별 공급망 위험과 검증 방법은 무엇인가.

작성팀은 커밋 90606c8의 파일을 읽고 셌을 뿐 설치·실행은 하지 않았다. 주장 등급은 부록 D에 정의했다.

## 3. 배경과 선행 기술

ECC는 자신을 에이전트·스킬·훅·규칙의 배포 번들로 정의한다 [발표][S-01]. Anthropic 매니페스트는 skills·agents·hooks·mcpServers를 묶는 단위다 [발표][S-13]. Cortex는 하네스 파일을 프로젝트 파일·스킬·규칙으로 보고 반복 측정으로 거른다 [제3자][S-29]. 공통점은 가중치 대신 파일로 동작을 바꾸고 파일마다 적재 시점이 다르다는 점이다. 그래서 설계 변수는 "상시로 오르는가, 호출 때 오르는가, 모델 밖에서 도는가"다 [발표][S-07].

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 상시 지시 | CLAUDE.md 전량, 200줄 이하 권고 | rules/common 10개 19,408바이트 수동 복사 | [발표][S-12][S-01] |
| 스킬 | 이름·설명 상시, 본문 호출 시, 목록 예산 1% | 311개 전부 설명 노출 | [발표][S-08], [계산][S-05] |
| 서브에이전트 | 별도 컨텍스트, 요약 반환 | 71개, 4키(+color 5개) | [발표][S-10], [계산][S-01] |
| 훅 | 이벤트 33종, 결정적 실행, 컨텍스트 비용 0 | 8개 이벤트 27개 엔트리 | [발표][S-11][S-18], [계산][S-03] |
| MCP | 도구 이름만 로드 | chrome-devtools 1개, 자동 활성화 안 됨 | [발표][S-07][S-01] |
| 설치·점검 | 설치=활성화, 수동 검토 절차 | 경로 4종, AgentShield 스캔 | [발표][S-15][S-02] |

표 2. 계층별 공식 Claude Code 방식과 ECC 방식

분류 기준은 "무엇을 상시 주입하고 무엇을 모델 선택에 맡기는가"다.

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 카탈로그형 | 스킬을 대량 배포하고 모델이 고른다 | ECC | [발표][S-01] |
| 방법론형 | 소수 절차를 세션 시작에 주입한다 | obra/superpowers | [발표][S-41] |
| 역할 부여형 | 역할별 도구 23개를 준다 | garrytan/gstack | [발표][S-42] |
| 팀 오케스트레이션형 | 팀 단위 멀티에이전트 | oh-my-claudecode | [발표][S-43] |

표 3. 하네스 접근 유형 (작성팀 분류)

공식 문서는 단순한 해법에서 시작하라고 한다 [발표][S-24][S-20].

## 4. 아키텍처와 작동 원리

### 4.1 구성요소별 적재 시점

세션 시작에 스킬 이름·설명 목록이 오르고, 호출된 본문은 이후 턴에 남는다 [발표][S-08][S-21]. 컴팩션 뒤에는 스킬당 5,000토큰, 합계 25,000토큰까지만 다시 붙는다 [발표][S-08]. 서브에이전트는 CLAUDE.md와 git status만 받고 대화 이력은 받지 않는다. 플러그인 서브에이전트는 permissionMode 등이 무시되므로 ECC의 격리는 `tools`에 달려 있다 [발표][S-10]. 훅은 모델 밖에서 돌고 `additionalContext`만 필드당 10,000자까지 모델에 들어간다 [발표][S-11].

수집 단계 요약의 오류 셋은 공식 문서로 바로잡았다. 서브에이전트는 기본 3계층까지 중첩된다 [발표][S-10]. 설명 한도는 1,536자이고 1,024자는 Platform 문서 값이다 [발표][S-08][S-09]. 고정 8,000자 폴백은 없다 [발표][S-08].

### 4.2 요청 한 건의 흐름

```text
요청 ─▶ /plan(인라인) ─▶ "WAIT for user CONFIRM" ─▶ 사용자 확인
     ─▶ tdd-workflow 스킬(모델이 활성화): RED 증거 ─▶ GREEN 증거
     ─▶ Edit ─▶ PreToolUse: GateGuard 첫 편집 거부 (exit 2)
     ─▶ PostToolUse 디스패처(포맷·타입체크)
     ─▶ [모델이 Agent 호출 시] ecc:code-reviewer 서브에이전트 ─▶ 요약 반환
     ─▶ Stop 훅 8개(format-typecheck 300초 등)
```

그림 1. 요청 한 건의 처리 흐름 (작성팀 작성, 출처 [S-01][S-03][S-04])

1. `/plan`은 "Do not call the Task tool or any subagent by default"에 따라 인라인으로 돈다 [발표][S-04].
2. 확인 뒤 `tdd-workflow`가 실행된 실패만 RED 증거로 인정한다 [발표][S-04].
3. standard 프로필(기본)의 GateGuard가 첫 편집을 거부하고 import 관계·영향 함수를 요구한다 [발표][S-03].
4. 새 컨텍스트 리뷰는 code-reviewer를 Agent로 부를 때만 성립한다. `/code-review` 로컬 모드는 인라인이다 [발표][S-04].

기계적으로 막히는 것은 3뿐이다.

### 4.3 훅 부트스트랩 흐름

모든 훅은 `node -e` 부트스트랩으로 ECC 루트를 찾는다 [발표][S-03].

1. 루트 탐색: `CLAUDE_PLUGIN_ROOT` → `resolve-ecc-root` → `plugins/{ecc, ecc@ecc}` → `plugins/cache/.../<버전>` → 설정 디렉터리.
2. `run-with-flags.js <ID> <스크립트> <프로필>`이 프로필과 `ECC_DISABLED_HOOKS`로 실행 여부를 정한다.
3. 스크립트가 stdin JSON을 받고 exit 2면 차단, 0이면 통과한다 [발표][S-11].

루트 탐색이 플러그인 캐시를 순회하므로 플러그인 업데이트가 곧 훅 코드 변경이다 [추론][S-03][S-15].

### 4.4 공개 범위

| 항목 | 상태 | 근거 |
|---|---|---|
| 구성요소 수, 목록 예산 규칙, 점수식 | 확인함 | [S-01][S-08][S-02] |
| 스킬 공격 성공률, 규칙의 효과 | 제3자만(ECC 대상 아님) | [S-29][S-31] |
| 생산성 향상·감사 비용 대체 같은 효과 주장 | 확인 불가 | 공개 근거 출처 없음 |
| 계획-TDD-리뷰의 품질 효과 | 확인 불가 | [S-04] |
| 설치 후 always-on 실측 토큰 | 확인 불가 | [S-18] |
| AgentShield 정밀도·재현율 | 확인 불가 | [S-02] |
| 훅 구현체 `scripts/hooks/*.js` | 확인 불가 | [S-03] |
| `ecc@ecc` 추적 브랜치·자동 업데이트 | 확인 불가 | [S-16] |

표 4. 공개 범위 (이 항목들은 다른 절에서 반복하지 않는다)

## 5. 핵심 기술과 설계 결정

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| 에이전트 정의 | 4키(+color 5개), sonnet 61·haiku 6·opus 4, 방어 문구 6줄 | 위임별 도구·모델 분리 | 격리는 `tools`뿐 | [계산][S-01] |
| 도구 권한 3층 | 쓰기 28 / Bash만 29 / 없음 14 | planner는 수정 불가 | 리뷰어는 Bash 보유 | [계산][S-01] |
| 순서 = 규칙 텍스트 | 번호 단계, `/plan` 확인 대기 | 매 세션 노출 | 순서 훅 0개 | [발표][S-04] |
| 훅 27개 + node 부트스트랩 | 루트 5단계 탐색 | 경로 무관 실행 | 업데이트=코드 변경 | [발표][S-03] |
| 훅 프로필 3종 | minimal / standard / strict | 마찰 조절 | 환경변수로 해제 | [발표][S-03] |
| GateGuard·config-protection | 첫 편집 거부, 설정 약화 차단, 일부 fail-open | 추측 편집 감소 의도 | 턴 +45%, 효과 미관측 | [발표][S-03][S-01] |
| lean@1 | 상주 3개, 8,000토큰 | 설계상 311 → 3 | Proposed | [발표][S-05] |
| 설치 프로필 | minimal 52 / developer 132 / full 311 | 도메인별 선택 | 모듈 단위 복사 | [계산][S-05] |
| rules 수동 복사 | 플러그인에서 분리 | 상시 비용 통제 | 플러그인만으론 규칙 없음 | [발표][S-01] |
| AgentShield 감점식 | 감점, 5개 평균 | 장식 deny 무효 | 붕괴가 평균에 희석 | [발표][S-02] |

표 5. 설계 결정별 효과와 대가

### 5.1 에이전트 정의: 격리를 도구 목록 한 줄에 둔다

ECC는 frontmatter를 name·description·tools·model 네 키로 두고 5개만 color를 더했다. 플러그인 서브에이전트는 어차피 permissionMode를 무시하므로 배포 제약을 반영한 선택으로 보인다 [추론][S-10]. 그래서 동작은 도구 목록이 정한다. planner는 `Read, Grep, Glob`뿐이고, 리뷰어 2종은 Bash가 있어 읽기 전용이 아니다 [발표][S-01]. "MUST BE USED"(16개) 같은 문구는 위임 힌트일 뿐이다 [계산][S-01][발표][S-10]. 대가로 배분 효과를 잰 수치가 없고, README 예시의 code-reviewer(opus)와 실제 파일(sonnet)이 다르다 [발표][S-01].

### 5.2 계획-TDD-리뷰: 텍스트 강제를 고른 이유와 대가

ECC는 순서를 development-workflow.md에 조사→계획→TDD(80% 이상)→리뷰→커밋으로 적었다 [발표][S-04]. 그러나 이를 검사하는 훅은 없다 [계산][S-03]. 공식 처방은 반드시 지킬 규칙을 훅으로 옮기는 것이다 [발표][S-08]. 텍스트 강제의 이득은 한 줄 수정에 계획을 요구하지 않는다는 점이다. 공식 문서도 그런 작업은 계획을 생략하라고 한다 [추론][S-20]. 대가는 일관성이다. 같은 작업용 스킬 둘을 함께 로드하면 규칙 준수율이 93~99%에서 61~62%로 떨어졌다 [제3자][S-28]. 또 플러그인만 깔면 rules가 없어 순서 규칙도 컨텍스트에 없다 [추론][S-01].

### 5.3 훅 런타임과 GateGuard

설치 경로가 넷이라 훅 스크립트 위치가 다르다. 그래서 ECC는 부트스트랩을 두고, 스키마가 모르는 훅 ID는 사이드카 파일로 뺐다 [발표][S-03]. 이벤트는 PreToolUse 10, Stop 8, 나머지 6종이 9개다 [계산][S-03]. GateGuard는 standard(기본) 이상 프로필에서만 돈다 [발표][S-03].

GateGuard는 첫 편집을 거부하고 사실을 받은 뒤 허용하며, 비밀·인증·CI 파일은 항상 차단한다 [발표][S-03]. 저자 파일럿은 효과를 못 쟀고 턴은 약 45% 늘었다 [발표][S-01]. 보호는 환경변수로 꺼지고, 공식 문서도 "don't count on a stalled hook to act as a gate"라 쓴다 [발표][S-11].

```text
[계산] GateGuard 턴 = N × 1.45   예: 20턴 작업 → 약 29턴
  입력: 턴 약 45% 증가 [S-01] CHANGELOG:17 (6 시나리오 × 4 조건 × 3회 = 72세션)
  가정: 증가율이 작업 길이와 무관하게 일정
```

### 5.4 컨텍스트 비용: 목록 예산과 설치 프로필

공식 문서는 스킬 목록에 컨텍스트 윈도우의 1% 문자 예산을 건다. 넘치면 설명부터 지우고, 설명이 빠진 스킬은 자동 선택 가능성이 낮아진다 [발표][S-08]. ECC는 `disable-model-invocation`을 쓴 스킬이 0개라 311개 설명이 모두 목록에 오른다 [계산][S-05].

```text
[계산] 배수 = 상시 스킬 문자량 ÷ (창 토큰 × 0.01 × 자/토큰)
  입력: 설명 95,503 + 이름 5,453 = 100,956자 [S-05], 비율 0.01 [S-08], 3~4자/토큰(가정)
  200K: 예산 2,000토큰 = 6,000~8,000자 → 12.6~16.8배
  1M:   예산 10,000토큰 = 30,000~40,000자 → 2.5~3.4배
  예산을 "창 토큰 × 1% = 문자 수"로 읽으면 200K 예산 2,000자 → 50.5배
  교차 점검: 스킬당 약 100토큰 [S-09] × 311 = 31,100토큰 ≈ 100,956 ÷ 4~3 = 25,239~33,652토큰
  설치 프로필(200K): minimal 17,592자 2.2~2.9배 · developer 40,662자 5.1~6.8배
```

문서가 단위를 "character budget"으로만 써서 두 해석을 적었다 [발표][S-08]. 어느 쪽이든 예산은 상한이라 넘친 몫은 설명 손실이 된다. 이름만 5,453자라 200K 윈도우에서 설명 몫은 547~2,547자다 [계산]. 즉 "비용 폭증"보다 "설명 대부분이 잘려 자동 선택이 약해지는 상태"가 가능성 높다 [추론]. 에이전트 설명 14,793자는 공식 경고 임계 15,000토큰의 25~33%다 [계산][S-10]. 반면 rules는 상한 없이 전량 로드된다 [발표][S-12].

lean@1은 상주 3개와 8,000토큰 blocking 예산으로 이를 겨냥하며, 8,000토큰은 full 추정치의 24~32%다 [발표][계산][S-05]. 그러나 원문은 "does not activate or modify a harness"라 적고, 트리거 인덱스도 311개 중 33개만 채웠다 [발표][S-05].

### 5.5 AgentShield 점수식

AgentShield는 15개 모듈로 `.claude/` 설정을 훑고 5개 카테고리를 각 100점에서 감점한다. 템플릿 예시 가중치는 0.25이고 방어 구성은 가점이 없다 [발표][S-02].

```text
[계산] cat = max(0, round(100 − Σ 감점×가중치)),  overall = round(5개 cat 평균)
  예 1: hooks에 critical 2 + high 1 → 100 − (50 + 15) = 35
        나머지 4개 100 → round(435 ÷ 5) = 87 → B(B ≥ 75)
  예 2: 한 카테고리 critical 4 → 100 − 100 = 0점
  예 3: 템플릿 finding은 (카테고리, 파일)당 감점 상한 10 → 파일 하나면 최저 90점
  입력: [S-02] score.ts 감점표·가중치·등급 경계(A≥90, B≥75, C≥60, D≥40)
```

예 1이 대가다. 훅 카테고리가 35점이어도 전체는 B라서 등급만 보면 붕괴를 놓친다.

## 6. 기술적 차별점: 선행 기술 대비

| 차별점 | 선행 기술 방식 | 이 기술의 방식 | 효과(수치) | 대가·조건 | 근거 |
|---|---|---|---|---|---|
| (a) 번들 규모 | superpowers 스킬 15개, 설명 2,319자 | 스킬 311개, 설명 95,503자 | 설명량 41.2배 | 200K 예산 12.6~16.8배 | [계산][S-41][S-05] |
| (b) 순서 강제 | SessionStart 훅 전문 주입, Iron Law, 작업별 새 서브에이전트·2단계 리뷰 | 규칙 텍스트, 순서 훅 0/27 | 둘 다 지시문 수준 | 효과 평가 없음 | [계산][S-41][S-03] |
| (c) 편집 게이트 | 사용자가 PreToolUse 훅 직접 정의 | GateGuard 첫 편집 거부 | 효과 미관측 | 턴 +45%, 해제 가능 | [발표][S-11][S-01] |
| (d) 설정 점검 | 검토 4단계 + managed settings | AgentShield 정적 규칙·감점 | 자체 코퍼스 100% 게이트 | 스킬 규칙 2개, 라이브 MCP 미검사 | [발표][S-15][S-02] |
| (e) 컨텍스트 절감 | skillOverrides, disable-model-invocation | lean@1 상주 3개 | 설계상 311 → 3 | Proposed | [발표][S-08][S-05] |

표 6. 선행 기술 대비 차별점 (superpowers 수치는 작성팀이 저장소를 직접 읽어 센 값)

(a) 번들 규모. superpowers 2,319자는 200K 예산의 0.29~0.39배다 [계산][S-41]. 회자되는 것은 "스킬 286개"라는 규모지만, 규모가 크면 목록 예산 때문에 설명이 잘릴 수 있다 [추론]. 판정: 점진적 공개 위에서 카탈로그를 키운 추세 연장이다.

(b) 순서 강제. superpowers는 훅이 절차를 주입하고 ECC는 규칙 파일에 두지만, 따르는 주체는 둘 다 모델이다 [계산][S-41][S-04]. 판정: 공식 Best practices의 계획-구현과 Writer/Reviewer 패턴을 옮긴 조합이다 [발표][S-20].

(c) GateGuard. 메커니즘은 공식 exit 2 규약이고 새 부분은 거부→사실 요구→허용 정책이다 [발표][S-11][S-03]. "No competitor does all three" 주장에는 비교 근거가 없다. 판정: 기존 규약 위의 새 정책 조합이다.

(d) AgentShield. 공식 절차는 "Will install section shows that a hook exists but not what it runs"라는 한계를 인정한다 [발표][S-15]. AgentShield가 그 빈자리를 정적 규칙으로 채운다. 게시글의 "OWASP 스캔"은 7.3절대로 부정확하다. 판정: 정적 린터 기법을 새 대상에 적용한 조합이다.

(e) 컨텍스트 프로필. 공식 `skillOverrides`는 "Plugin skills are not affected"라 ECC 플러그인에 못 쓴다 [발표][S-08]. 판정: 같은 방향의 추세 연장이고 아직 설계 문서다.

대안의 실패 조건: 바닐라 CLAUDE.md는 200줄을 넘으면 준수율이 떨어진다 [발표][S-12]. 훅 주입은 출력 10,000자를 넘으면 잘린다 [발표][S-11]. 측정 가지치기는 Sonnet 5와 실제 오픈소스에서 학습할 것이 거의 없었다 [제3자][S-29].

게시글의 "286개를 한 번에 켜지 말 것"은 방향이 맞다. 스킬마다 매 턴 비용이 들고 [발표][S-08][S-18], ECC README도 "use a selective/manual profile"을 권한다 [발표][S-01]. 다만 선택 단위는 스킬이 아니라 설치 프로필이다.

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 절차만 필요 | 방법론형 또는 CLAUDE.md 200줄 이내 | 2,319자는 예산 안 | [계산][S-41][S-12] |
| ECC 일부 기능 필요 | `--skills` 수동 설치나 minimal | 플러그인 스킬은 skillOverrides 미적용 | [발표][S-01][S-08] |
| 순서를 반드시 지켜야 함 | 직접 정의한 PreToolUse·Stop 훅 | 두 하네스 모두 지시문 수준 | [발표][S-08] |
| 조직이 플러그인 통제 | `strictKnownMarketplaces` 등 managed settings | 설치=활성화, 훅은 샌드박스 밖 | [발표][S-15] |
| 효과를 알고 싶음 | 변경 전후 반복 실행 측정 | 공개 효과 근거 없음 | [제3자][S-29] |

표 7. 상황별 선택 가이드

## 7. 평가와 성능 주장 검증

### 7.1 저자 측정과 제3자 측정

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| GateGuard A/B, 과제 2개 | 품질 점수(높을수록 좋음) | ungated | 과제당 1쌍 | 미기재 | 저자 | [발표][S-01] |
| GateGuard 파일럿, 72세션 | 통과율·턴 수 | off·gate·placebo 등 4조건 | 6 시나리오 × 3회 | 통과 여부 | 저자 | [발표][S-03] |
| AgentShield 코퍼스, 11개(문서 22) | 탐지율(높을수록 좋음) | 자체 기대 finding | 정적 규칙 | ruleId 대조 | 저자 | [발표][S-02] |
| 오탐 감사, 저장소 3개 | finding 수·등급 | 규칙 수정 전후 | 2026-03-14 | 수동 분류 | 저자 | [발표][S-02] |

표 8. 저자 측정의 평가 설계

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| PyCache Trap, 스킬 100개 | 우회율(낮을수록 좋음) | 스캐너 7종, EAV | Python 3.11, 후보 5개 | 플래그 여부 | 제3자 | [제3자][S-31] |
| SkillBloat, 50쌍 | 토큰 증폭비 | 원본 3회 평균 | 에이전트 4구성 | GLM-5 판정 | 제3자 | [제3자][S-30] |
| SkillClash, 16쌍 | 준수율(높을수록 좋음) | 단독 대 병렬 로드 | 동일 작업 스킬 2개 | 원문 기준 | 제3자 | [제3자][S-28] |

표 9. 제3자 측정의 평가 설계 (모두 ECC·AgentShield를 평가하지 않음)

저자 결과는 불리한 쪽이 많다. GateGuard 문서의 +2.25점(9.0 대 6.75)은 과제 2개이고, 후속 파일럿은 "measured the gate's cost (about 45% more turns) and nothing about its effect"였다 [발표][S-01]. AgentShield는 코퍼스 11·22개, 규칙 102·268·271로 갈린다 [계산][S-02]. ECC 자체 스캔의 high 29→7건 감소는 대부분 규칙을 ECC 노이즈에 맞춘 결과다 [발표][S-02].

제3자 결과는 범주 근거다. 스캐너 7종 맞춤 후보의 우회율은 94~100%였고 은닉 본문을 지목한 스캐너는 0개였다 [제3자][S-31]. AgentShield는 이 7종에 없다. SkillBloat에서 출력 상한은 증폭을 1.24~1.39배로 줄였지만 완료율도 48~68%로 떨어졌다 [제3자][S-30].

### 7.2 계획-TDD-리뷰 흐름: 공개 평가 없음

이 흐름의 효과를 잰 공개 평가 없음. ECC의 Success Metrics는 목표 서술이고 [발표][S-04], 공식 Best practices도 정량 근거가 없다 [발표][S-20]. 테스트 재생성 TDD 연구는 key-value 저장소 한 곳의 실험이다 [제3자][S-45]. 그래서 품질 향상 판단은 현재 근거로 내릴 수 없다.

### 7.3 게시글 주장 대 저장소 사실

| 게시글 주장 | 저장소·1차 문서 사실 | 판정 | 근거 |
|---|---|---|---|
| 68 / 286 / 94 | 현재 71/311/97, v2.0.0 문구 67/281/94 | 시점 혼합 | [계산][S-01] |
| 286의 출처 | "The September 8 baseline contains 286 skills" | 9월 스냅샷 | [발표][S-05] |
| 공식 해커톤 우승 | Forum Ventures 행사 공동 수상, 수상작 zenith.chat | 부정확 | [발표][S-01][S-50] |
| OWASP 스캔 | AgentShield README에 OWASP 0건, 일부 규칙에만 LLM Top 10 태그 | 부정확 | [계산][S-02] |
| config 인젝션 스캔 | CLAUDE.md·에이전트 정의는 검사, skill-md 본문은 대부분 우회 | 부분적으로 맞음 | [발표][S-02] |
| 286개를 한 번에 켜지 말 것 | 매 턴 비용·목록 절단은 공식 근거, 단위는 설치 프로필 | 방향은 맞음 | [발표][S-08] |

표 10. 게시글 주장과 저장소·공식 문서 대조

### 7.4 해커톤 판정

| 단계 | 내용 | 근거 |
|---|---|---|
| 확인된 것 | 2025-09-12 뉴욕 1일 행사, 주최 Forum Ventures, Anthropic은 멘토·크레딧 제공 | [제3자][S-50] |
| 확인된 것 | README:2137은 공동 수상자 @DRodriguezFX, 수상작 zenith.chat으로 자기 서술 | [발표][S-01] |
| 확인된 것 | AgentShield 문구 "Built at the Claude Code Hackathon (Cerebral Valley x Anthropic, Feb 2026)"는 수상 문구 아님 | [발표][S-02] |
| 확인된 것 | Anthropic 2026-04-20 입상 5팀(CrossBeam, Elisa, PostVisit.ai, TARA, Conductr)에 ECC 언급 없음 | [발표][S-48] |
| 확인 못 한 것 | Forum 행사 우승자 명단, AgentShield 행사와 "Built with Opus 4.6"의 동일성 | [S-50][S-49] |
| 사실과 다른 것 | "Anthropic 공식 해커톤"이라는 틀, 수상작이 ECC라는 해석(저장소 생성 2026-01-18) | [S-50][S-48][S-01] |
| 근거 제외 | 36Kr 기사는 프로젝트명·개최지가 어긋남 | [S-51] |

표 11. 해커톤 주장 단계별 판정

최종 판정: "Anthropic 공식 해커톤 우승"은 근거를 찾지 못했고 부정확하다. 확인된 최대치는 제3자 주최 행사의 공동 수상이라는 저자 자기 서술(수상작 zenith.chat)이다.

## 8. 구현·재현과 운영 고려사항

### 8.1 설치 경로 4종

ECC는 MIT이고 공식 배포 표면은 저장소, npm 두 패키지, GitHub App, `ecc@ecc`, ecc.tools다 [발표][S-06].

| 경로 | 쓰는 위치·내용 | 훅이 켜지는 조건 | 공급망 관찰 | 근거 |
|---|---|---|---|---|
| 플러그인 `ecc@ecc` | 플러그인 캐시, rules 없음 | 설치=활성화, `hooks_enabled` 기본 true | 자체 마켓플레이스라 제3자 등급 | [발표][S-01][S-15], [추론][S-17] |
| `npx ecc-universal@2.2.3 setup` | `~/.claude`에 모듈 복사 | setup에서 선택, `off` 가능 | install 계열 스크립트 없음, 의존성 4개 고정 | [계산][S-01] |
| `install.sh` | `npm install --ignore-scripts --no-audit --no-fund` 후 설치 | `--enable-hooks`가 없으면 안 씀 | 의존성 스크립트 차단 | [발표][S-01][S-03] |
| GitHub App `ecc-tools` | 저장소 연동 앱 | 로컬 훅과 별개 | 비공개 저장소는 시트당 월 19달러부터 | [발표][S-01] |

표 12. 설치 경로별 쓰기 위치와 훅 활성화 조건

플러그인 경로에만 훅 동의 단계가 없고, MCP는 자동 활성화되지 않는다 [발표][S-01].

### 8.2 공식 신뢰 모델과 공급망

공식 문서는 "A Claude Code plugin you install can execute arbitrary code on your machine with your user privileges"라 쓰고, 훅·MCP는 샌드박스 밖에서 돈다 [발표][S-15]. Anthropic은 플러그인 내용을 통제하지 않고 제3자 마켓플레이스를 검토하지 않으며, 자동 업데이트는 공식만 기본 ON이다 [발표][S-15][S-17][S-16]. 훅 문서도 command 훅이 전체 사용자 권한으로 돈다고 경고한다 [발표][S-11]. 조직은 `strictKnownMarketplaces`(빈 배열이면 공식까지 차단)와 `allowManagedHooksOnly`로 통제한다 [발표][S-15].

ECC README는 "A version pin is not a security audit or an integrity check"라 쓰고, SECURITY.md는 비공식 미러와 유사 패키지를 지목한다 [발표][S-01][S-06]. 그런데 ECC README는 검토된 AgentShield 설치본을 요구하고, AgentShield Quick Start는 버전 없는 `npx ecc-agentshield scan`이다 [발표][S-01][S-02].

생태계 연구도 틈을 보인다. 스킬 복사 2,193,119건에서 별 수로는 원천을 식별할 수 없었다 [제3자][S-44]. Snyk의 36.82%는 ClawHub·skills.sh 대상이라 Claude Code 마켓플레이스에 옮기지 않는다 [제3자][S-47].

### 8.3 재현 절차

직접 재현 미수행. 작성팀은 안전상 npx·설치·훅 등록·스캐너 실행을 하지 않았고, 저장소 파일을 읽고 센 값만 썼다. 도입 전에는 격리 계정에서 ① `claude --plugin-dir <dir> plugin details ecc`의 Always-on 토큰 [S-18] ② `/context`·`/doctor` 목록 비용 [S-08] ③ 훅 off·standard 반복 실행의 통과율·턴 수를 잰다 [S-29].

## 9. 한계와 미해결 문제

근거의 한계: 효과 근거는 저자 측정뿐이고, 제3자 연구는 ECC를 평가하지 않았으며, 비용 계산은 자/토큰 가정에 기댄다 [계산][S-08]. superpowers 수치는 작성팀 계수다 [S-41].

기술 자체의 한계는 넷이다. ① 순서 강제가 텍스트다 [계산][S-03]. ② 훅은 fail-open이 기본이고 GateGuard는 환경변수로 꺼진다 [발표][S-11][S-03]. ③ 컴팩션 뒤 스킬은 25,000토큰 안에서만 남는다 [발표][S-08]. ④ 문서 불일치가 많다. 에이전트 69·71, code-reviewer opus·sonnet이 그 예다 [발표][S-01].

미해결 질문: ① full 설치의 실측 always-on 토큰 ② 커맨드 설명의 목록 예산 공유 여부 [S-18] ③ lean@1 활성화 경로 [S-05] ④ 어려운 과제에서 GateGuard 효과 [S-03] ⑤ AgentShield 공개 벤치마크 결과 [S-02].

## 10. 결론과 시사점

ECC는 공식 확장 모델 위의 대형 카탈로그와 운영 장치 묶음이다. 메커니즘은 공식 규약이고 새 부분은 훅 정책, 설치 프로필, 감점식 스캐너, 제안 단계의 lean@1이다 [발표][S-03][S-05][S-02]. 기여는 관행과 훅 런타임을 한 저장소에 정리한 점이다. 한계는 텍스트 강제, 예산 초과, 저자 측정뿐인 근거다. 저장소가 밝힌 다음 단계는 lean@1 활성화, 트리거 인덱스 재생성, 규칙 수 정리다 [발표][S-05][S-02].

| 시점 | 권고 | 보류 조건 |
|---|---|---|
| 즉시 | `--skills`나 minimal 프로필로 필요한 스킬만 설치 | 1M 창이고 실측이 예산 안 |
| 즉시 | 설치 전 hooks.json·.mcp.json·bin/ 검토, SHA 고정 | 없음 |
| 1개월 | 누락이 관측된 단계만 직접 훅으로 강제 | 작은 diff 위주 |
| 3개월 | 훅 off·standard 반복 측정 | 과제 세트 없음 |
| 보류 | AgentShield 등급을 보안 판정으로 사용 | finding을 직접 읽으면 사용 가능 |

표 13. 도입 권고와 보류 조건

## 출처와 조사 범위

기준일은 2026-10-22다. 검색 범위는 affaan-m/ECC·agentshield 저장소, Claude Code·Claude Platform 공식 문서, Anthropic Engineering 글, arXiv(2025~2026), 비교 하네스 저장소, 해커톤 주최측 페이지다. 펀딩·별 수·가격은 기술 근거에서 제외했다. 검증 출처 51건 중 15건을 정독했다(S-01~S-05, S-08, S-10~S-12, S-15, S-18, S-21, S-30, S-31, S-48). `[계산]` 블록은 3개(GateGuard 턴, 목록 예산 배수와 설치 프로필 문자량, AgentShield 점수)다. 직접 재현은 수행하지 않았다(reproduction.json attempted:false). 개정 이력: v1(2026-10-22).

- S-01. affaan-m/ECC (everything-claude-code) README — Affaan Mustafa (GitHub), 발행일 미표기. [원문](https://github.com/affaan-m/ECC)
- S-02. AgentShield (affaan-m/agentshield) README — Affaan Mustafa (GitHub / npm), 발행일 미표기. [원문](https://github.com/affaan-m/agentshield)
- S-03. ECC hooks/README.md, hooks.json, hooks.metadata.json (commit 90606c8) — Affaan Mustafa (GitHub), 2026-10-20. [원문](https://github.com/affaan-m/ECC/blob/90606c8315ee09cafc303515c5f33024db6b9882/hooks/README.md)
- S-04. ECC rules/common/development-workflow.md (+ agents/planner·tdd-guide·code-reviewer, commands/plan.md) (commit 90606c8) — Affaan Mustafa (GitHub), 2026-10-20. [원문](https://github.com/affaan-m/ECC/blob/90606c8315ee09cafc303515c5f33024db6b9882/rules/common/development-workflow.md)
- S-05. ECC manifests/context-profiles (lean@1, full@1), install-profiles.json, skill-triggers@1.json (commit 90606c8) — Affaan Mustafa (GitHub), 2026-10-20. [원문](https://github.com/affaan-m/ECC/blob/90606c8315ee09cafc303515c5f33024db6b9882/manifests/context-profiles/lean@1.json)
- S-06. ECC SECURITY.md and README 'Official sources only' notice (commit 90606c8) — Affaan Mustafa (GitHub), 2026-10-20. [원문](https://github.com/affaan-m/ECC/blob/90606c8315ee09cafc303515c5f33024db6b9882/SECURITY.md)
- S-07. Extend Claude Code (features overview) — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/features-overview)
- S-08. Extend Claude with skills (Extend Claude Code with skills) — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/skills)
- S-09. Agent Skills overview (Claude Platform docs) — Anthropic (platform.claude.com docs), 발행일 미표기. [원문](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- S-10. Create custom subagents — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/sub-agents)
- S-11. Hooks reference — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/hooks)
- S-12. How Claude remembers your project (memory) — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/memory)
- S-13. Plugin manifest reference (plugins-reference) — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/plugins-reference)
- S-15. Plugin security and trust — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/plugins/security)
- S-16. Install and manage plugins — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/plugins/install)
- S-17. Anthropic's marketplaces — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/plugins/anthropic-marketplaces)
- S-18. Measure plugin cost and usage — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/plugins/measure)
- S-20. Best practices for Claude Code — Anthropic (code.claude.com docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/best-practices)
- S-21. Equipping agents for the real world with Agent Skills — Barry Zhang, Keith Lazuka, Mahesh Murag (Anthropic Engineering), 2025-10-16. [원문](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- S-24. Building effective agents — Erik S., Barry Zhang (Anthropic Engineering), 2024-12-19. [원문](https://www.anthropic.com/engineering/building-effective-agents)
- S-28. One Skill Takes Over: Clashing Agent Skills and a One-File Fix — Parsa Razmara, Seyedarmin Azizi, Ardalan Aryashad (arXiv preprint), 2026-10-18. [원문](https://arxiv.org/abs/2610.25064v1)
- S-29. Cortex: Measurement-Gated Evolution and Pruning of Coding-Agent Skills and Rules — Samuele Giampieri (arXiv preprint), 2026-10-09. [원문](https://arxiv.org/abs/2610.14216v1)
- S-30. SkillBloat: Token Amplification Attacks via Skill Injection in LLM Coding Agents — Yuanjin Zheng, Jingbang Chen (arXiv preprint), 2026-08-22. [원문](https://arxiv.org/abs/2608.21929v2)
- S-31. PyCache Trap: The Inspection-Execution Gap in Agent Skill Scanners — Jie Liao 외 (arXiv preprint), 2026-10-07. [원문](https://arxiv.org/abs/2610.10612v2)
- S-33. Curating Always-Loaded Context for LLM Agents: A Capacitated Assortment Model with Censored Feedback — Zexuan Liu, Yuning Yang, Tiancheng Zhao (arXiv preprint), 2026-10-07. [원문](https://arxiv.org/abs/2610.11007v1)
- S-41. obra/superpowers (GitHub) — Jesse Vincent (GitHub), 발행일 미표기. [원문](https://github.com/obra/superpowers)
- S-42. garrytan/gstack (GitHub) — GitHub, 발행일 미표기. [원문](https://github.com/garrytan/gstack)
- S-43. Yeachan-Heo/oh-my-claudecode (GitHub) — GitHub, 발행일 미표기. [원문](https://github.com/Yeachan-Heo/oh-my-claudecode)
- S-44. Skill Constellations: Tracing the Supply Chain of Agent Skills on GitHub — Fahd Seddik (arXiv preprint), 2026-10-08. [원문](https://arxiv.org/abs/2610.11169v1)
- S-45. GTDD: Generative Test-Driven Development for AI Coding Agents with Adversarial Testing — Masahiro Kato (arXiv preprint), 2026-10-02. [원문](https://arxiv.org/abs/2610.02952v1)
- S-47. Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads in a ToxicSkills Study — Luca Beurer-Kellner 외 (Snyk Blog), 2026-02-05. [원문](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
- S-48. Meet the winners of our Built with Opus 4.6 Claude Code hackathon — Anthropic (claude.com blog), 2026-04-20. [원문](https://claude.com/blog/meet-the-winners-of-our-built-with-opus-4-6-claude-code-hackathon)
- S-49. Join us for Built with Opus 4.6: a Claude Code hackathon (Cerebral Valley) — Cerebral Valley (Cerebral Valley newsletter), 2026-02-06. [원문](https://cerebralvalley.beehiiv.com/p/join-us-for-built-with-opus-4-6-a-claude-code-hackathon)
- S-50. Forum Ventures x Anthropic AI Hackathon — Forum Ventures (forumvc.com), 2025-09-12. [원문](https://www.forumvc.com/forum-ventures-x-anthropic-ai-hackathon)
- S-51. 新智元 via 36Kr: Affaan Mustafa / ECC 프로필 기사 (Claude Code Wins Big at Hackathon: $15K in 8 Hours, 150,000 Stars for Open-Source Gem) — 新智元 (AI Era) (36Kr (republished)), 2026-05-25. [원문](https://eu.36kr.com/en/p/3823966768943239)

## 부록

### A. 시간선

- 2024-12-19: Building effective agents, 단순한 해법부터 시작하라는 원칙 [S-24].
- 2025-09-12: Forum Ventures x Anthropic 해커톤, 뉴욕 1일 행사 [S-50].
- 2025-10-16: Agent Skills 3단계 점진적 공개 구조 발표 [S-21].
- 2026-01-18: ECC 저장소 생성 [S-01].
- 2026-02-10: Cerebral Valley x Anthropic "Built with Opus 4.6" 1주 온라인 해커톤 시작 [S-49]. AgentShield는 2026-02 해커톤에서 만들었다고 적는다 [S-02].
- 2026-03-14: AgentShield 오탐 감사, ECC 저장소 B(75) [S-02].
- 2026-04-05: ECC v1.10.0, 38 agents / 156 skills / 72 commands [S-01].
- 2026-04-20: Anthropic이 Opus 4.6 해커톤 입상 5팀 발표 [S-48].
- 2026-09-08: 스킬 286개 기준선 [S-05].
- 2026-10-01: ECC v2.2.3, 71 / 311 / 97 [S-01].
- 2026-10-20: 조사 기준 커밋 90606c8 [S-03].
- 2026-10-21: X 게시글 @angeldot_.

### B. 용어 풀이

- 하네스: 모델을 감싸 지시·도구·검사를 붙이는 실행 환경 구성.
- progressive disclosure(점진적 공개): 스킬 이름·설명만 상시 싣고 본문과 번들 파일은 필요할 때 싣는 방식.
- 서브에이전트: 별도 컨텍스트에서 위임 작업을 하고 요약만 돌려주는 에이전트.
- 훅: 라이프사이클 이벤트마다 모델 밖에서 실행되는 사용자 정의 명령. exit 2로 동작을 막을 수 있다.
- fail-open: 검사 장치가 실패하거나 시간 초과되면 동작을 허용하는 설계.
- GateGuard: ECC의 PreToolUse 훅. 파일별 첫 편집을 거부하고 사실 제시를 요구한다.
- 컨텍스트 윈도우: 모델이 한 번에 받는 토큰의 최대치.
- 스킬 목록 예산: 스킬 이름·설명 목록에 할당되는 문자 예산. 기본은 창의 1%.
- MCP(Model Context Protocol): 에이전트가 외부 도구 서버를 부르는 프로토콜.
- managed settings: 조직 관리자가 배포해 사용자 설정보다 우선하는 Claude Code 설정.
- 공급망: 패키지·플러그인·스킬이 작성자에서 사용자 환경까지 오는 경로와 그 안의 의존성.
- ASR(attack success rate): 공격이 방어를 통과한 비율. PyCache Trap에서는 스캐너가 플래그하지 않은 비율.
- EAV(execution-aware verification): 소스가 아니라 실제 실행물을 기준으로 스킬을 검증하는 방법.
- TDD: 실패하는 테스트(RED)를 먼저 쓰고 통과(GREEN)시킨 뒤 개선하는 개발 방식.

### C. 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "ECC는 Claude Code 확장 표면을 전부 채웠고 순서 강제는 텍스트에 맡겼다: 서브에이전트·스킬·훅·AgentShield·공급망·컨텍스트 비용 분석". aboutcorelab 기술 리서치, 2026-10-22.
```

### D. 주장 등급 정의

| 등급 | 뜻 | 이 리포트에서 쓰는 조건 |
|---|---|---|
| `[발표]` | 회사·저자의 1차 발표 | ECC 저장소 문서(저자 1차), Anthropic 공식 문서(벤더 1차) |
| `[제3자]` | 저자와 독립된 주체의 관찰·측정 | arXiv 논문, 해커톤 주최측 페이지 |
| `[해석]` | 외부 분석가의 해석 | 해설 기사·리뷰의 판단 |
| `[추론]` | 작성팀 추론 | 출처가 직접 말하지 않는 판단. 근거 사실에는 인용을 붙임 |
| `[계산]` | 작성팀 계산·계수 | 저장소 파일 계수와 산식. 입력값 출처와 가정을 공개 |

<!-- nav-start -->
---

← [이전 2026-10-20](<20261020-AI-기술리서치-moss-image-base>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-10-22](<20261022-AI-기술리서치-musemaxxing-meta-muse-personal-agent>) →
<!-- nav-end -->
