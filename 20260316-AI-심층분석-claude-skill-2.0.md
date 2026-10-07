# Claude Skills 2.0: 프롬프트 주입에서 프로그래밍 가능한 에이전트 프레임워크로

**작성일**: 2026-03-16
**작성**: 어바웃코어랩(@aboutcorelab) AI 마케팅 콘텐츠 준비 팀
**분류**: 마케팅 심층 분석 리포트

---

## Executive Summary

**결론**: Claude Skills 2.0은 "프롬프트 인젝션 시스템"에서 "프로그래밍 가능한 에이전트 프레임워크"로의 근본적 전환이다. Skills 1.0이 대화 컨텍스트에 지침을 주입하는 수동적 역할에 머물렀다면, 2.0은 서브에이전트 격리 실행, 동적 데이터 주입, 병렬 워크트리 실행, 체계적 품질 관리까지 갖춘 능동적 실행 단위로 진화했다.

**핵심 변화 3가지:**

1. **커스텀 명령어와 스킬의 통합** — `.claude/commands/`와 `.claude/skills/`가 별개 시스템이었던 것이 단일 확장 체계로 통합되어, 동일한 파일이 `/slash-command`로도 작동하고 Skills의 고급 기능(서브에이전트, 동적 컨텍스트, 프론트매터 제어)도 활용 가능하다
2. **서브에이전트 실행(`context: fork`)** — 스킬이 독립된 컨텍스트에서 격리 실행되어, 메인 대화의 컨텍스트 오염 없이 복잡한 작업을 위임할 수 있다
3. **체계적 품질 관리(Skill Creator + evals)** — 스킬을 코드처럼 테스트하고 A/B 비교하며 반복 개선할 수 있는 체계가 도입됐다

**전략적 제언**: 반복적 고가치 워크플로우를 Skills로 패키징하되, 1.0 시절의 "마크다운 지침서" 수준에 머무르지 말고 서브에이전트 실행과 동적 컨텍스트를 적극 활용하여 완전 자율 실행 에이전트로 설계해야 한다.

---

## 1. Skills 1.0은 어떤 시스템이었는가

### 1.1 Skills 1.0의 구조와 동작 원리

2025년 10월 출시된 Skills 1.0은 Claude의 도구 배열 안에 `Skill`이라는 메타 도구가 존재하고, 그 안에 `<available_skills>` 목록이 포함되는 **프롬프트 인젝션 방식**으로 동작했다. (출처: [mikhail.io/2025/10/claude-code-skills](https://mikhail.io/2025/10/claude-code-skills/))

**1.0의 동작 흐름:**

```
1. 세션 시작 → 모든 스킬의 이름+설명이 시스템 프롬프트에 로드
2. 사용자 메시지 수신 → Claude가 LLM 추론으로 적절한 스킬 선택
3. 스킬 호출 → 2개 메시지가 인젝션 (메타데이터 + 전체 프롬프트)
4. Claude가 주입된 지침을 따라 작업 수행
```

**1.0의 한계:**

| 한계 | 설명 |
|------|------|
| **별도의 이원화 시스템** | `.claude/commands/`(커스텀 명령어)와 `.claude/skills/`(스킬)이 각각 독립적으로 존재 |
| **정적 컨텍스트만 지원** | 런타임 데이터를 스킬에 주입할 방법이 없음 |
| **인라인 실행만 가능** | 스킬이 메인 대화 컨텍스트 안에서만 실행되어, 긴 작업 시 컨텍스트 오염 |
| **동시 실행 불가** | 여러 스킬을 병렬로 실행할 수 없음 |
| **품질 관리 부재** | 스킬의 효과를 테스트하거나 비교할 체계 없음 |
| **도구 제한 미지원** | 스킬이 어떤 도구를 사용할 수 있는지 제한 불가 |
| **설명 토큰 예산 15,000자 고정** | 스킬 수가 많아지면 설명이 잘리거나 인식 실패 |

### 1.2 커스텀 명령어와의 관계

커스텀 명령어는 단일 마크다운 파일로 구성된 슬래시 커맨드였다. 사용자가 `/command-name`으로 호출하면 해당 파일 내용이 프롬프트에 주입되는 단순한 구조다. 프론트매터, 서브에이전트, 동적 컨텍스트 같은 고급 기능은 전혀 지원되지 않았다.

Skills와 커스텀 명령어가 이원화되어 있어, 같은 기능을 두 곳에서 관리해야 하거나 어느 쪽에 만들어야 할지 혼란이 있었다.

---

## 2. Skills 2.0에서 무엇이 달라졌는가

### 2.1 핵심 변경점 한눈에 보기

| 항목 | Skills 1.0 (2025년 10월) | Skills 2.0 (2026년) |
|------|--------------------------|---------------------|
| **명령어/스킬 관계** | 별도 시스템 | **통합**: 동일 파일이 `/slash-command`로도, 자동 호출로도 동작 |
| **핵심 패러다임** | 마크다운 지침 주입 | 프로그래밍 가능한 에이전트 플랫폼 |
| **실행 방식** | 인라인 실행만 | `context: fork`로 서브에이전트 격리 실행 + 인라인 |
| **컨텍스트 주입** | 정적 (파일 내용만) | 동적 (`` !`command` `` 구문으로 런타임 데이터 주입) |
| **호출 제어** | Claude 자동 인식만 | 사용자 직접 호출 + 자동 호출 + `disable-model-invocation`으로 세밀 제어 |
| **도구 접근** | 제한 불가 | `allowed-tools`로 사전 승인 + 사용 범위 제한 |
| **모델 선택** | 불가 | `model` 프론트매터로 스킬별 모델 오버라이드 |
| **컨텍스트 예산** | 15,000자 고정 | 컨텍스트 윈도우의 2% 동적 계산 (폴백 16,000자) |
| **평가 체계** | 없음 | Skill Creator + evals + A/B 테스팅 + 벤치마크 |
| **번들 스킬** | 없음 | `/batch`, `/simplify`, `/loop`, `/debug`, `/claude-api` 기본 탑재 |
| **배포 범위** | 프로젝트 단위 | Enterprise(조직) → Personal(개인) → Project(프로젝트) → Plugin 4단계 |
| **모노레포** | 제한적 | 중첩 디렉토리 자동 발견 (`packages/frontend/.claude/skills/`) |
| **네임스페이스** | 없음 | `plugin-name:skill-name`으로 충돌 방지 |

(출처: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills), [medium.com/@richardhightower](https://medium.com/@richardhightower/claude-code-agent-skills-2-0-from-custom-instructions-to-programmable-agents-ab6e4563c176))

### 2.2 커스텀 명령어와 스킬의 통합

2.0에서 가장 체감이 큰 변화다. `.claude/commands/deploy.md` 파일 하나가 곧 `/deploy` 슬래시 커맨드이자 Skills의 모든 기능(프론트매터 제어, 서브에이전트, 동적 컨텍스트)을 활용할 수 있는 스킬이 된다. `.claude/skills/deploy/SKILL.md`로 만들어도 동일하게 `/deploy`가 생성된다.

**통합 전:**
```
.claude/commands/deploy.md    → /deploy (단순 프롬프트 주입)
.claude/skills/deploy/SKILL.md → Claude 자동 인식만 (사용자 호출 불가)
```

**통합 후:**
```
.claude/commands/deploy.md    → /deploy (프론트매터, 서브에이전트, 동적 컨텍스트 모두 지원)
.claude/skills/deploy/SKILL.md → /deploy (동일한 기능, 추가로 지원 파일 폴더 활용 가능)
```

둘 다 존재하면 `skills/` 쪽이 우선한다. 하위 호환성이 완벽하여 기존 커스텀 명령어 파일을 수정 없이 그대로 사용할 수 있다. (출처: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills))

---

## 3. 핵심 개선 사항 심층 분석

### 3.1 서브에이전트 실행 (`context: fork`)

**이전**: 모든 스킬이 메인 대화 컨텍스트 안에서 실행됐다. 긴 리서치 작업이나 복잡한 분석을 수행하면 컨텍스트 윈도우가 빠르게 소진되고, 이전 대화 내용과 섞여 정확도가 저하됐다.

**이후**: `context: fork` 설정 시 스킬이 독립된 서브에이전트에서 실행된다. 대화 히스토리에 접근하지 않으며, SKILL.md 내용이 서브에이전트의 프롬프트가 된다.

```yaml
---
name: deep-research
description: 특정 주제를 심층 리서치
context: fork
agent: Explore
---

$ARGUMENTS 주제를 심층 리서치:
1. Glob과 Grep으로 관련 파일 탐색
2. 코드 읽기 및 분석
3. 구체적인 파일 참조와 함께 발견 요약
```

**에이전트 타입 선택지:**
| 타입 | 용도 | 특징 |
|------|------|------|
| `Explore` | 읽기 전용 코드베이스 탐색 | Edit/Write 도구 없음, 안전한 리서치 |
| `Plan` | 구현 계획 수립 | 아키텍처 설계, 트레이드오프 분석 |
| `general-purpose` | 범용 작업 | 모든 도구 접근 가능 |
| `.claude/agents/` 커스텀 | 조직 전용 에이전트 | 자체 정의한 에이전트 파일 사용 |

**핵심 이점**: 메인 대화의 컨텍스트를 보존하면서 무거운 작업을 위임할 수 있다. 서브에이전트가 완료되면 결과만 메인 대화에 반환된다.

### 3.2 동적 컨텍스트 주입 (`` !`command` ``)

**이전**: 스킬 내용은 파일에 적힌 정적 텍스트만 Claude에게 전달됐다. 현재 브랜치, PR 상태, 환경 변수 같은 런타임 정보를 포함하려면 스킬 안에서 Claude가 직접 명령을 실행해야 했고, 이는 추가 토큰 소비와 지연을 유발했다.

**이후**: `` !`command` `` 구문은 스킬이 Claude에게 전달되기 **전에** 셸 명령이 실행되어 결과가 대체된다. Claude는 명령어 자체를 보지 못하고 결과만 받는다.

```yaml
---
name: pr-summary
description: 현재 PR을 요약
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## Pull Request 컨텍스트
- PR diff: !`gh pr diff`
- PR 댓글: !`gh pr view --comments`
- 변경 파일: !`gh pr diff --name-only`

## 작업
이 Pull Request를 요약하고, 리뷰 포인트를 제안한다.
```

Claude가 받는 실제 프롬프트에는 `!`gh pr diff``가 아닌 diff 결과물이 들어있다. **전처리 단계**이므로 Claude의 도구 호출 비용이 절감되고, 필요한 컨텍스트가 즉시 제공된다.

### 3.3 세밀한 호출 및 도구 제어

**프론트매터 제어의 진화:**

| 프론트매터 | 기능 | 1.0 지원 | 2.0 지원 |
|-----------|------|---------|---------|
| `name` | 스킬 이름 / 슬래시 명령어 | 부분적 | 완전 |
| `description` | Claude 자동 호출 판단 기준 | 부분적 | 완전 |
| `argument-hint` | 자동완성 시 인자 힌트 표시 | 없음 | 신규 |
| `disable-model-invocation` | Claude 자동 호출 차단 | 없음 | 신규 |
| `user-invocable` | `/` 메뉴에서 숨김 | 없음 | 신규 |
| `allowed-tools` | 도구 사전 승인 + 범위 제한 | 사전 승인만 | 완전 |
| `model` | 스킬별 모델 오버라이드 | 없음 | 신규 |
| `context` | 서브에이전트 실행 | 없음 | 신규 |
| `agent` | 서브에이전트 타입 지정 | 없음 | 신규 |
| `hooks` | 스킬 스코프 라이프사이클 훅 | 없음 | 신규 |

**호출 모드 3가지:**

| 설정 | 사용자 `/` 호출 | Claude 자동 호출 | 적합한 용도 |
|------|---------------|----------------|-----------|
| 기본값 | 가능 | 가능 | 일반 도우미 스킬 |
| `disable-model-invocation: true` | 가능 | **불가** | 배포, 삭제 등 부작용 있는 작업 |
| `user-invocable: false` | **불가** | 가능 | 배경 지식, 코딩 컨벤션 |

**`allowed-tools` 활용 예시:**
```yaml
allowed-tools: Read, Grep, Glob, Bash(git diff *), Bash(gh pr *)
```
위 설정은 파일 읽기/검색 + git diff + gh pr 명령만 허용하고, 다른 모든 도구 사용을 차단한다. 1.0에서는 승인 여부만 제어 가능했지만, 2.0에서는 **사용 가능한 도구의 범위까지 제한**할 수 있다.

### 3.4 Skill Creator: 테스트, 측정, 개선 체계

**이전**: 스킬의 효과를 확인하려면 수동으로 여러 번 시도해보는 수밖에 없었다. "이 스킬이 정말 잘 동작하는가?"에 대한 객관적 답이 없었다.

**이후**: Skill Creator가 소프트웨어 테스트와 동일한 패러다임의 평가 체계를 제공한다. (출처: [claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills))

| 기능 | 설명 |
|------|------|
| **Evals** | 테스트 프롬프트 + 기대 결과를 정의하면 pass/fail 반환. 스킬 변경 시 회귀 테스트로 활용 |
| **벤치마크** | 통과율, 실행 시간, 토큰 소비량 추적. CI 시스템과 연동 가능 |
| **A/B 비교** | 두 스킬 버전(또는 스킬 vs 스킬 없음)을 블라인드 비교. 판정 에이전트가 어느 버전인지 모르는 상태에서 평가 |
| **멀티 에이전트 evals** | 독립 에이전트가 evals를 병렬 실행. 각각 격리된 컨텍스트와 별도 메트릭 보유 |
| **설명 최적화** | 샘플 프롬프트 대비 스킬 설명을 분석하여 false positive/negative 감소 제안 |

### 3.5 Progressive Disclosure 아키텍처 정교화

**이전**: 스킬 설명이 15,000자 고정 예산 안에서 로드됐다. 스킬 수가 많으면 설명이 잘리거나 Claude가 인식하지 못하는 문제가 있었다.

**이후**: 3단계 계층적 정보 공개로 정교화됐다.

| 레벨 | 로드 시점 | 토큰 비용 | 내용 |
|------|----------|----------|------|
| **Level 1: 메타데이터** | 항상 (세션 시작 시) | 스킬당 ~100 토큰 | YAML 프론트매터의 name + description |
| **Level 2: 지침** | 스킬 트리거 시 | 5,000 토큰 미만 | SKILL.md 본문 |
| **Level 3: 리소스/코드** | 필요 시에만 | 사실상 무제한 | 번들 파일들 (Bash 실행, 컨텍스트 미소비) |

**컨텍스트 예산**: 컨텍스트 윈도우의 **2%**로 동적 계산된다. 예산 초과 시 `/context` 명령으로 확인 가능하며, `SLASH_COMMAND_TOOL_CHAR_BUDGET` 환경 변수로 오버라이드할 수 있다.

**Level 3의 핵심 통찰**: 스크립트 코드가 컨텍스트에 로드되지 않는다. Claude가 `validate.py`를 실행하면, 코드 자체는 컨텍스트에 진입하지 않고 실행 결과("Validation passed")만 토큰을 소비한다. 이로 인해 대규모 참조 자료를 컨텍스트 패널티 없이 번들에 포함할 수 있다. (출처: [platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview))

### 3.6 번들 스킬 5종 (기본 탑재)

Skills 2.0과 함께 Claude Code에 기본 탑재된 고급 워크플로우 스킬이다.

| 스킬 | 기능 | 활용 시나리오 |
|------|------|-------------|
| `/batch <instruction>` | 대규모 변경을 5~30개로 분해, 각각 독립 git worktree에서 병렬 실행 | "모든 API를 REST에서 GraphQL로 마이그레이션" |
| `/simplify [focus]` | 3개 리뷰 에이전트가 병렬로 코드 품질 분석 후 통합 수정 | 리팩토링 후 품질 검증 |
| `/loop [interval] <prompt>` | 세션 동안 프롬프트를 주기적 반복 실행 | 배포 모니터링, PR 상태 감시 |
| `/debug [description]` | 현재 세션의 디버그 로그 분석 | Claude가 예상대로 동작하지 않을 때 |
| `/claude-api` | 프로젝트 언어에 맞는 Claude API 레퍼런스 로드 | SDK 사용법 참조 |

---

## 4. 실전 활용 가이드

### 4.1 처음 시작하기: 스킬 생성 3단계

**1단계: 가장 단순한 스킬**

`.claude/commands/greet.md` 파일 하나면 충분하다.

```markdown
---
name: greet
description: 팀 인사말 생성
---

오늘 날짜와 함께 팀에게 보낼 아침 인사를 작성한다.
$ARGUMENTS가 있으면 해당 내용을 포함한다.
```

이것만으로 `/greet`이 작동한다. 기존 커스텀 명령어와 완전히 동일한 방식이다.

**2단계: 서브에이전트 + 동적 컨텍스트 추가**

```yaml
---
name: daily-standup
description: 일일 스탠드업 요약 생성
context: fork
agent: general-purpose
allowed-tools: Read, Grep, Glob, Bash(git *)
---

## 오늘의 변경 사항
!`git log --oneline --since="1 day ago"`

## 현재 브랜치 상태
!`git status --short`

## 작업
위 데이터를 기반으로 스탠드업 요약을 작성한다:
- 어제 완료한 작업
- 오늘 계획
- 블로커
```

`context: fork`로 메인 대화를 오염시키지 않고, `!`command``로 최신 git 상태를 자동 수집한다.

**3단계: 지원 파일이 포함된 완전한 스킬**

```
.claude/skills/code-review/
├── SKILL.md           # 메인 지침
├── checklist.md       # 리뷰 체크리스트
├── examples/
│   ├── good-review.md # 좋은 리뷰 예시
│   └── bad-review.md  # 나쁜 리뷰 예시
└── scripts/
    └── lint-check.sh  # 린트 검사 스크립트
```

```yaml
---
name: code-review
description: PR 코드 리뷰 수행. 변경사항 분석, 보안/성능 이슈 식별, 개선 제안.
context: fork
agent: Explore
allowed-tools: Read, Grep, Glob, Bash(git diff *), Bash(gh pr *)
---

## 리뷰 체크리스트
이 디렉토리의 checklist.md를 참조한다.

## PR 컨텍스트
- 변경 파일: !`gh pr diff --name-only`
- PR 설명: !`gh pr view`

## 작업
1. 변경된 파일을 Read로 확인
2. checklist.md 기준으로 각 항목 검토
3. examples/ 디렉토리의 예시를 참조하여 리뷰 작성
4. scripts/lint-check.sh 실행하여 린트 결과 포함
```

지원 파일(`checklist.md`, 예시, 스크립트)은 Claude가 필요할 때만 접근하므로 Level 3 Progressive Disclosure가 적용된다.

### 4.2 용도별 설계 패턴

#### 패턴 1: 안전한 자동 호출 스킬 (배경 지식)

```yaml
---
name: coding-standards
description: 팀 코딩 표준. TypeScript 작성 시 자동 참조.
user-invocable: false
---

## TypeScript 코딩 표준
- 함수형 컴포넌트만 사용 (class 컴포넌트 금지)
- 모든 props에 interface 정의 필수
- 에러 처리는 Result 타입 패턴 사용
...
```

`user-invocable: false`로 `/` 메뉴에서 숨기고, Claude가 TypeScript 코드 작성 시 자동으로 참조한다.

#### 패턴 2: 수동 전용 위험 작업 스킬

```yaml
---
name: deploy
description: 프로덕션 배포 실행
disable-model-invocation: true
allowed-tools: Bash(git push *), Bash(gh pr merge *)
---

## 배포 전 확인 사항
!`git status`
!`npm test -- --ci 2>&1 | tail -5`

## 배포 절차
1. 테스트 결과 확인
2. main 브랜치로 PR 머지
3. 배포 상태 모니터링
```

`disable-model-invocation: true`로 Claude가 절대 자동 실행하지 않는다. 반드시 사용자가 `/deploy`를 입력해야 한다.

#### 패턴 3: 병렬 서브에이전트 워크플로우

```yaml
---
name: full-review
description: 코드, 보안, 성능 3가지 관점의 종합 리뷰
context: fork
agent: general-purpose
---

다음 3가지 관점에서 병렬로 리뷰를 수행한다:

1. **코드 품질**: 가독성, 재사용성, SOLID 원칙
2. **보안**: OWASP Top 10, 인젝션 취약점, 인증/인가
3. **성능**: N+1 쿼리, 불필요한 연산, 메모리 누수

각 관점의 발견 사항을 통합하여 우선순위별로 정리한다.
```

### 4.3 팀/조직 단위 활용 전략

**스킬 저장 위치와 적용 범위:**

| 위치 | 경로 | 적용 범위 | 우선순위 |
|------|------|----------|---------|
| Enterprise | managed settings | 조직 전체 | 최우선 |
| Personal | `~/.claude/skills/<name>/SKILL.md` | 모든 개인 프로젝트 | 높음 |
| Project | `.claude/skills/<name>/SKILL.md` | 해당 프로젝트만 | 보통 |
| Plugin | `<plugin>/skills/<name>/SKILL.md` | 플러그인 활성화 시 | 낮음 |

동명 스킬은 상위 위치가 우선한다. Enterprise 설정이 있으면 Project 설정을 덮어쓴다.

**역할 기반 번들 전략:**

동시 로드 스킬 수가 증가할수록 Claude의 리콜 정확도가 저하된다. 역할별로 8개 이하로 집중화하는 것이 핵심이다.

| 역할 | 번들 구성 예시 |
|------|-------------|
| 프론트엔드 개발 | 코딩 표준 + 컴포넌트 리뷰 + 접근성 체크 + Storybook 생성 |
| 백엔드 개발 | API 설계 + DB 마이그레이션 + 성능 프로파일링 + 보안 감사 |
| 데이터 분석 | SQL 생성 + 대시보드 리포트 + 이상 탐지 + ETL 파이프라인 |
| PM | PRD 작성 + 사용자 스토리 + 스프린트 계획 + 릴리스 노트 |

### 4.4 번들 스킬 실전 활용 예시

**`/batch` — 대규모 코드 변경:**
```
/batch 모든 React 컴포넌트에서 PropTypes를 TypeScript interface로 마이그레이션
```
Claude가 변경 대상을 5~30개 단위로 자동 분해하고, 각각 독립된 git worktree에서 병렬 에이전트가 작업한다.

**`/simplify` — 코드 품질 자동 리뷰:**
```
/simplify authentication
```
인증 관련 코드에 대해 3개 에이전트(재사용성, 품질, 효율성)가 병렬로 분석 후 개선 사항을 통합 적용한다.

**`/loop` — 지속 모니터링:**
```
/loop 5m 배포 파이프라인 상태를 확인하고 실패 시 알려줘
```
5분마다 자동으로 확인을 반복한다.

---

## 5. 주의사항과 베스트 프랙티스

### 5.1 스킬 작성 베스트 프랙티스

(출처: [platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

| 원칙 | 설명 |
|------|------|
| **SKILL.md 500줄 이하** | 상세 레퍼런스는 별도 파일로 분리, 필요 시에만 로드 |
| **설명은 구체적으로** | "코드 리뷰" → "PR의 TypeScript 코드를 보안/성능 관점에서 리뷰" |
| **부작용 있는 스킬은 수동 전용** | 배포, 삭제, 외부 API 호출 → `disable-model-invocation: true` |
| **`allowed-tools`로 최소 권한** | 스킬에 필요한 도구만 명시적으로 허용 |
| **evals로 검증** | 스킬 변경 시 회귀 테스트, A/B 비교로 개선 확인 |

### 5.2 보안 고려사항

엔터프라이즈 환경에서 Skills를 소프트웨어 설치와 동일한 수준으로 관리해야 한다. (출처: [platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise))

**고위험 검토 항목:**
- 코드 실행: `*.py`, `*.sh`, `*.js` 스크립트 → 전체 환경 접근 가능
- 네트워크 접근: URL, API 엔드포인트, fetch, curl → 데이터 유출 위험
- 하드코딩된 자격증명: API 키, 토큰 → Git 기록 노출
- MCP 서버 참조: Skills 범위 이외 접근 확장

**대응**: Anthropic이 권고하는 7항목 위험 등급 평가 체계와 라이프사이클 관리 절차를 조직의 AI 거버넌스 정책에 포함시켜야 한다.

---

## 결론 및 Call to Action

Claude Skills 2.0의 핵심 전환은 세 가지다:

**첫째, 이원화 → 통합.** 커스텀 명령어와 스킬이 하나의 시스템으로 합쳐져 개발자 경험이 단순해졌다. 기존 `.claude/commands/` 파일은 수정 없이 그대로 작동하면서, 프론트매터만 추가하면 서브에이전트나 동적 컨텍스트를 즉시 활용할 수 있다.

**둘째, 수동적 지침 → 능동적 에이전트.** `context: fork`와 `` !`command` ``는 스킬을 "참고 문서"에서 "자율 실행 에이전트"로 격상시켰다. 메인 대화를 오염시키지 않고 복잡한 작업을 위임할 수 있으며, 런타임 데이터를 사전에 주입하여 Claude의 도구 호출 비용까지 절감한다.

**셋째, 감에 의존 → 데이터 기반 개선.** Skill Creator의 evals와 A/B 테스팅은 스킬을 코드처럼 테스트하고 측정할 수 있게 한다. "이 스킬이 잘 동작하는가?"에 대한 객관적 답을 얻을 수 있다.

**즉각 실행 권고사항:**
- [ ] 기존 `.claude/commands/` 파일에 프론트매터 추가하여 Skills 2.0 기능 활성화
- [ ] 팀에서 가장 반복적인 워크플로우 3개를 선정, `context: fork` + `` !`command` `` 패턴으로 스킬 프로토타입 개발
- [ ] `disable-model-invocation: true`로 배포/삭제 등 위험 작업 스킬의 자동 실행 차단
- [ ] Skill Creator evals를 CI에 연동하여 스킬 변경 시 자동 회귀 테스트 실행
- [ ] 역할별 스킬 번들을 8개 이하로 설계하여 Claude 리콜 정확도 유지

---

## 참고 자료

| 분류 | 출처 | URL |
|------|------|-----|
| Tier 0 - 공식 문서 | Extend Claude with skills - Claude Code Docs | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) |
| Tier 0 - 공식 블로그 | Introducing Agent Skills | [claude.com/blog/skills](https://claude.com/blog/skills) |
| Tier 0 - 공식 블로그 | Improving skill-creator: Test, measure, and refine | [claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills) |
| Tier 0 - API 문서 | Agent Skills Overview | [platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |
| Tier 0 - API 문서 | Skills for enterprise | [platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise) |
| Tier 0 - API 문서 | Skill authoring best practices | [platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) |
| Tier 0 - 공식 블로그 | Equipping agents for the real world | [claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills) |
| Tier 0 - GitHub | anthropics/skills 저장소 | [github.com/anthropics/skills](https://github.com/anthropics/skills) |
| Tier 2 - 기술 분석 | Inside Claude Code Skills (Mikhail Shilkov) | [mikhail.io/2025/10/claude-code-skills](https://mikhail.io/2025/10/claude-code-skills/) |
| Tier 2 - 기술 분석 | Agent Skills 2.0: From Custom Instructions to Programmable Agents | [medium.com/@richardhightower](https://medium.com/@richardhightower/claude-code-agent-skills-2-0-from-custom-instructions-to-programmable-agents-ab6e4563c176) |
| Tier 2 - 기술 분석 | Agent Skills: A First Principles Deep Dive | [leehanchung.github.io](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/) |

---

*본 리포트는 어바웃코어랩(@aboutcorelab) AI 마케팅 콘텐츠 준비 팀이 2026년 3월 16일 작성했다. Anthropic 공식 문서 및 기술 분석 소스 기반.*

<!-- nav-start -->
---

← [이전 2026-03-14](<20260314-AI-심층분석-openclaw>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-03-17](<20260317-AI-심층분석-on-device-agentic-ai>) →
<!-- nav-end -->
