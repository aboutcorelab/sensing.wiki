# Claude Code Agent Framework 심층 분석: Built-in Agent, Sub Agent, Agent Teams의 모든 것

**작성일**: 2026년 3월 11일
**분류**: AI 도구 심층 분석
**대상**: 개발팀 리더, CTO, AI 도입 의사결정자

---

## Executive Summary

Claude Code는 단순한 AI 코딩 보조 도구를 넘어 **범용 에이전트 프레임워크**로 진화했다. Anthropic은 2026년 2월 기존의 "Claude Code SDK"를 "Claude Agent SDK"로 리브랜딩했으며, 이는 코딩 이상의 딥 리서치, 영상 제작, 노트 테이킹 등 전방위적 에이전트 활용을 반영한다.

핵심 아키텍처는 4계층 구조다: **CLAUDE.md(영구 지식 기반) → Skills(재사용 워크플로우) → Subagents(격리 실행 에이전트) → Agent Teams(멀티에이전트 협업)**. 각 계층은 독립적으로 사용 가능하며, 조합 시 강력한 자동화 파이프라인을 구성한다.

2026년 2월 5일 Claude Opus 4.6과 함께 출시된 **Agent Teams**는 최대 16개 에이전트가 공유 태스크 리스트와 P2P 메시지로 실시간 협업하는 실험적 기능이다. QA 자동화, 병렬 코드 리뷰, 경쟁 가설 디버깅 등에서 단일 에이전트 대비 3~5배 처리 속도를 달성한다.

**전략적 시사점**: AI 에이전트를 개별 도구로 도입하는 시대는 끝났다. 앞으로는 에이전트 간 협업 설계, 권한 관리, 비용 최적화를 포함한 **에이전트 오케스트레이션 역량**이 개발 조직의 핵심 경쟁력이 된다.

---

## 1. Claude Agent SDK: 코딩 도구에서 범용 에이전트 프레임워크로

### 1-1. 리브랜딩의 의미

2026년 초 Anthropic은 "Claude Code SDK"를 "Claude Agent SDK"로 명칭을 변경했다. 표면적으로는 이름만 바뀐 것처럼 보이지만, 이 변화는 철학적 전환을 반영한다. 원래 Claude Code를 구동하기 위해 만든 에이전트 하네스가 딥 리서치, 영상 제작, 노트 테이킹 등 비코딩 영역에서도 광범위하게 활용되자, 코딩 도구라는 틀을 벗고 **범용 에이전트 프레임워크**임을 공식 선언한 것이다.

Apple이 Xcode에 Claude Agent SDK를 채택한 것은 이 프레임워크의 산업적 확장성을 보여주는 대표적 사례다.

### 1-2. 에이전트 루프 아키텍처

Claude Agent SDK로 구축된 에이전트는 일관된 3단계 피드백 사이클로 동작한다.

```
[1단계] Gather Context (컨텍스트 수집)
  - Agentic Search: grep/tail 등 bash 명령으로 대용량 파일에서 관련 정보 추출
  - Semantic Search: 벡터 기반 검색으로 빠른 의미론적 탐색
  - Subagents: 격리된 컨텍스트 창에서 병렬 태스크 실행
  - Compaction: 컨텍스트 한도 접근 시 자동 요약

[2단계] Take Action (액션 실행)
  - Custom Tools: 최대 효율을 위한 맞춤 도구
  - Bash & Scripts: 범용 컴퓨터 액세스
  - Code Generation: 정밀하고 재사용 가능한 Python 스크립트
  - MCPs: Slack, GitHub, Asana 등 외부 서비스 표준 통합

[3단계] Verify Work (결과 검증)
  - Rule-Based Feedback: 형식 규칙 및 린팅으로 체계적 오류 탐지
  - Visual Feedback: UI 관련 작업의 스크린샷/렌더링 검증
  - LLM-as-Judge: 주관적 품질 평가를 위한 보조 모델 평가
```

이 루프에서 핵심은 에이전트가 **자신의 출력을 검증하고 반복 개선**할 수 있다는 점이다. 단순한 일회성 요청 처리가 아니라 자율적 품질 보증 사이클이 내재되어 있다.

### 1-3. MCP(Model Context Protocol) 통합

MCP는 에이전트가 외부 서비스와 통신하는 표준 프로토콜이다. **JSON-RPC 2.0 over stdio** 전송을 사용하며, 각 클라이언트 연결은 새 Claude Code 프로세스를 스폰한다. Slack, GitHub, Asana 등 외부 서비스를 커스텀 인증 코드 없이 표준화된 방식으로 통합할 수 있다.

MCP 설정은 `settings.json`의 `mcpServers` 필드에 정의하며, 서브에이전트별로 접근 가능한 MCP 서버를 별도로 지정할 수 있다.

---

## 2. CLAUDE.md와 Skills: 에이전트의 지속적 지식 기반

### 2-1. CLAUDE.md: 프로젝트의 영구 뇌

CLAUDE.md는 매 세션 시작 시 자동으로 로드되는 **프로젝트 영구 메모리**다. 코딩 표준, 아키텍처 결정, 선호 라이브러리, 리뷰 체크리스트 등을 한 번 정의하면 모든 에이전트 세션에서 일관되게 적용된다.

```markdown
# 프로젝트 CLAUDE.md 예시
## 코딩 표준
- TypeScript 사용, any 타입 금지
- 모든 함수에 JSDoc 주석 필수

## 아키텍처 결정
- 상태 관리: Zustand
- API 레이어: tRPC

## 검증 명령어
- 테스트: npm run test
- 린트: npm run lint
```

CLAUDE.md는 Agent Teams에서 특히 중요하다. 모든 teammate가 동일한 CLAUDE.md를 읽으므로, **명확한 모듈 경계와 검증 명령어**를 CLAUDE.md에 정의하면 teammate별 코드베이스 탐색 비용을 크게 줄일 수 있다.

### 2-2. Skills: 재사용 가능한 워크플로우

Skills는 SKILL.md 파일을 기반으로 Claude의 능력을 확장하는 모듈이다. `/skill-name`으로 직접 호출하거나, 설명(description)에 매칭되면 Claude가 자동으로 로드한다.

**Custom Commands의 통합**: 기존 `.claude/commands/deploy.md`와 새로운 `.claude/skills/deploy/SKILL.md`는 동일하게 `/deploy` 명령을 생성한다. 레거시 commands 파일도 계속 동작하므로 마이그레이션 부담이 없다.

#### 번들 스킬 (Claude Code 기본 제공)

| 스킬 | 기능 | 특이사항 |
|------|------|---------|
| `/simplify` | 변경된 파일의 코드 품질 개선 | 3개 리뷰 에이전트 병렬 실행 |
| `/batch <instruction>` | 코드베이스 대규모 변경 자동화 | 5~30 단위로 분해, git worktree별 병렬 실행 |
| `/debug [description]` | 현재 세션 디버그 | 세션 디버그 로그 분석 |
| `/loop [interval] <prompt>` | 반복 프롬프트 스케줄링 | 크론 태스크 방식 |
| `/claude-api` | Claude API 레퍼런스 로드 | 코드에 `anthropic` import 감지 시 자동 활성화 |

#### SKILL.md 구조와 핵심 프론트매터

```yaml
---
name: code-reviewer
description: |
  코드 품질, 보안, 유지보수성을 검토하는 전문 리뷰어.
  코드 변경 직후 자동으로 사용할 것.
disable-model-invocation: false  # Claude 자동 호출 허용 (기본값)
user-invocable: true             # /code-reviewer 직접 호출 허용 (기본값)
allowed-tools: Read, Grep, Glob, Bash
model: sonnet                    # 이 스킬 실행 시 사용할 모델
context: fork                    # 격리된 서브에이전트에서 실행
agent: Explore                   # context:fork 시 사용할 에이전트 타입
---

You are a senior code reviewer...
```

#### 핵심 프론트매터 필드

| 필드 | 설명 | 기본값 |
|------|------|------|
| `name` | 슬래시 명령어 이름 | 디렉토리명 |
| `description` | Claude가 언제 사용할지 판단하는 기준 | 권장 |
| `disable-model-invocation` | true = 수동 호출만 허용 | false |
| `user-invocable` | false = Claude만 사용 가능, /메뉴에서 숨김 | true |
| `allowed-tools` | 스킬 활성화 시 승인 없이 사용 가능한 도구 | 상속 |
| `model` | 스킬 실행 시 사용 모델 | inherit |
| `context: fork` | 격리된 서브에이전트에서 실행 | 없음 |
| `agent` | context:fork 시 에이전트 타입 | general-purpose |

#### Progressive Disclosure 패턴

Skills의 로딩은 단계적으로 이루어진다.

1. **항상 로드**: description 필드 → Claude가 언제 사용할지 결정
2. **호출 시 로드**: SKILL.md 전체 내용 → 실행 지침
3. **필요 시 로드**: 보조 파일(reference.md, examples.md, scripts/) → 상세 참조

이 패턴 덕분에 많은 스킬을 등록해도 컨텍스트 창에 불필요한 내용이 로드되지 않는다. SKILL.md는 500라인 이내로 유지하고, 상세 내용은 별도 파일에 분리하는 것이 권장 방식이다.

#### 동적 컨텍스트 주입

`` !`command` `` 구문은 스킬 내용이 Claude에게 전달되기 전에 쉘 명령을 실행하고, 출력으로 플레이스홀더를 대체한다.

```yaml
---
name: pr-summary
description: PR 변경 사항 요약
context: fork
agent: Explore
---

## PR 컨텍스트
- PR diff: !`gh pr diff`
- PR 코멘트: !`gh pr view --comments`
- 변경 파일: !`gh pr diff --name-only`

## 작업
이 PR을 요약해주세요...
```

Claude는 명령 실행 결과가 이미 삽입된 완성된 프롬프트를 받는다. GitHub Actions 연동, 실시간 로그 분석 등에 강력하게 활용된다.

### 2-3. Skills 저장 위치와 우선순위

| 위치 | 경로 | 적용 범위 |
|------|------|---------|
| 엔터프라이즈 | managed settings | 조직 전체 |
| 개인 | `~/.claude/skills/<name>/SKILL.md` | 모든 프로젝트 |
| 프로젝트 | `.claude/skills/<name>/SKILL.md` | 현재 프로젝트 |
| 플러그인 | `<plugin>/skills/<name>/SKILL.md` | 플러그인 활성화 위치 |

같은 이름의 스킬이 여러 위치에 존재하면 엔터프라이즈 > 개인 > 프로젝트 순으로 우선순위가 적용된다.

---

## 3. Built-in Subagents: 내장 에이전트 시스템 상세 분석

### 3-1. 서브에이전트의 정의

서브에이전트는 **자체 컨텍스트 창**에서 실행되는 격리된 AI 어시스턴트다. 커스텀 시스템 프롬프트, 특정 도구 접근 권한, 독립적인 권한 설정을 가진다. Claude가 태스크를 서브에이전트에 위임하면, 서브에이전트는 독립적으로 작업하고 결과를 반환한다.

핵심 특성: **서브에이전트는 다른 서브에이전트를 스폰할 수 없다** (무한 중첩 방지). 중첩 위임이 필요한 경우 Skills나 메인 대화에서 서브에이전트 체인을 구성해야 한다.

### 3-2. Built-in Subagents 상세

Claude Code에는 6가지 내장 서브에이전트가 있다.

#### Explore

가장 자주 사용되는 서브에이전트. 코드베이스 탐색에 최적화되어 있다.

- **모델**: Haiku (빠른 응답, 낮은 비용)
- **도구**: 읽기 전용 (Write/Edit 차단)
- **목적**: 파일 탐색, 코드 검색, 코드베이스 분석
- **처리량 레벨**: quick(타깃 조회) / medium(균형 탐색) / very thorough(전체 분석)

Claude가 변경 없이 코드베이스를 이해해야 할 때 자동으로 Explore에 위임하며, 탐색 결과를 메인 대화 컨텍스트에서 분리하여 관리한다.

#### Plan

plan mode에서 컨텍스트를 수집하는 전용 에이전트.

- **모델**: 부모 대화 상속
- **도구**: 읽기 전용 (Write/Edit 차단)
- **목적**: 계획 수립 전 코드베이스 리서치

plan mode에서 Claude가 코드베이스를 이해해야 할 때 Plan 서브에이전트에 위임함으로써 무한 중첩(서브에이전트가 다시 서브에이전트를 스폰하는 상황)을 방지한다.

#### General-purpose

복잡한 멀티스텝 작업을 위한 범용 에이전트.

- **모델**: 부모 대화 상속
- **도구**: 모든 도구 접근
- **목적**: 복잡한 리서치, 멀티스텝 작업, 코드 수정

탐색과 수정이 모두 필요하거나, 복잡한 추론이 필요하거나, 여러 의존 단계가 있는 작업에 사용된다.

#### 기타 Helper Agents

| 에이전트 | 모델 | 사용 시점 |
|---------|------|---------|
| Bash | 상속 | 별도 컨텍스트에서 터미널 명령 실행 |
| statusline-setup | Sonnet | `/statusline` 명령 실행 시 |
| Claude Code Guide | Haiku | Claude Code 기능 문의 시 |

### 3-3. 포그라운드 vs 백그라운드 실행

**포그라운드 서브에이전트**: 완료될 때까지 메인 대화를 블로킹한다. 권한 프롬프트와 질문이 사용자에게 전달된다.

**백그라운드 서브에이전트**: 메인 작업과 동시에 실행된다. 시작 전 도구 권한을 일괄 요청하며, 실행 중에는 미승인 요청을 자동 거부한다. `Ctrl+B`로 현재 실행 중인 태스크를 백그라운드로 전환할 수 있다.

백그라운드 서브에이전트가 권한 부족으로 실패한 경우, 포그라운드에서 재개하여 인터랙티브 프롬프트로 재시도할 수 있다.

### 3-4. 서브에이전트 재개와 트랜스크립트

각 서브에이전트 호출은 새 인스턴스를 생성한다. 기존 서브에이전트의 작업을 이어서 진행하려면 Claude에게 이전 작업 계속을 요청하면 된다. 재개된 서브에이전트는 이전 도구 호출, 결과, 추론 과정을 포함한 **전체 대화 이력**을 유지한다.

서브에이전트 트랜스크립트는 다음 경로에 저장된다:
```
~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.jsonl
```

트랜스크립트는 세션 내에서 지속되며, 같은 세션으로 Claude Code를 재시작해도 서브에이전트를 재개할 수 있다. 기본 보존 기간은 30일(`cleanupPeriodDays` 설정)이다.

---

## 4. Custom Subagents: 커스텀 에이전트 설계

### 4-1. 서브에이전트 파일 구조

서브에이전트는 YAML 프론트매터와 Markdown 본문으로 구성된 `.md` 파일이다.

```markdown
---
name: code-reviewer
description: |
  코드 품질과 베스트 프랙티스를 검토하는 전문가.
  코드 작성 또는 수정 후 자동으로 적극 사용할 것.
tools: Read, Glob, Grep, Bash
model: sonnet
permissionMode: default
maxTurns: 20
---

You are a senior code reviewer ensuring high standards of code quality and security.

When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately
...
```

### 4-2. 프론트매터 전체 필드

| 필드 | 필수 | 설명 |
|------|------|------|
| `name` | Yes | 소문자와 하이픈만 사용하는 고유 식별자 |
| `description` | Yes | Claude가 언제 위임할지 결정하는 기준 |
| `tools` | No | 허용 도구 목록 (생략 시 모든 도구 상속) |
| `disallowedTools` | No | 차단할 도구 목록 |
| `model` | No | sonnet/opus/haiku/inherit (기본: inherit) |
| `permissionMode` | No | default/acceptEdits/dontAsk/bypassPermissions/plan |
| `maxTurns` | No | 최대 에이전트 턴 수 |
| `skills` | No | 시작 시 컨텍스트에 주입할 스킬 목록 |
| `mcpServers` | No | 사용 가능한 MCP 서버 (이름 참조 또는 인라인 정의) |
| `hooks` | No | 서브에이전트별 라이프사이클 훅 |
| `memory` | No | 영구 메모리 스코프: user/project/local |
| `background` | No | true = 항상 백그라운드 실행 |
| `isolation` | No | worktree = 임시 git worktree에서 실행 |

### 4-3. 저장 위치와 우선순위

| 위치 | 범위 | 우선순위 |
|------|------|---------|
| `--agents` CLI 플래그 | 현재 세션 | 1 (최고) |
| `.claude/agents/` | 현재 프로젝트 | 2 |
| `~/.claude/agents/` | 모든 프로젝트 | 3 |
| 플러그인 `agents/` | 플러그인 활성화 위치 | 4 (최저) |

`.claude/agents/`의 프로젝트 서브에이전트는 버전 관리에 포함하여 팀 전체가 공유하는 것이 권장 방식이다.

### 4-4. 고급 기능

#### Worktree 격리

```yaml
---
name: risky-refactorer
description: 대규모 리팩토링 작업 수행
isolation: worktree
---
```

`isolation: worktree`를 설정하면 서브에이전트가 임시 git worktree에서 실행된다. 변경 사항이 없으면 자동으로 정리된다. 실험적 변경을 안전하게 격리하는 데 유용하다.

#### 영구 메모리 (Persistent Memory)

```yaml
---
name: code-reviewer
description: 코드 품질 검토 전문가
memory: user
---

코드 검토 중 발견한 패턴, 컨벤션, 반복 이슈를 에이전트 메모리에 업데이트하라.
```

| 스코프 | 위치 | 사용 시점 |
|-------|------|---------|
| `user` | `~/.claude/agent-memory/<name>/` | 모든 프로젝트에서 학습 공유 |
| `project` | `.claude/agent-memory/<name>/` | 프로젝트별 지식, 버전 관리 공유 가능 |
| `local` | `.claude/agent-memory-local/<name>/` | 프로젝트별 지식, 버전 관리 미포함 |

메모리 활성화 시 서브에이전트의 시스템 프롬프트에 메모리 디렉토리 안내와 MEMORY.md 최초 200라인이 자동 포함된다.

#### 스킬 프리로딩

```yaml
---
name: api-developer
description: 팀 컨벤션을 따르는 API 엔드포인트 구현
skills:
  - api-conventions
  - error-handling-patterns
---
```

서브에이전트의 `skills` 필드에 나열된 스킬의 **전체 내용**이 시작 시 컨텍스트에 주입된다. 이는 일반 스킬 로딩(description만 로드)과 다르게 실행 중 탐색 없이 바로 도메인 지식을 활용할 수 있다.

#### 스폰 가능 서브에이전트 제한

```yaml
---
name: coordinator
description: 전문 에이전트 팀 조율
tools: Agent(worker, researcher), Read, Bash
---
```

`Agent(worker, researcher)` 구문을 `tools` 필드에 명시하면 해당 서브에이전트(coordinator)가 스폰할 수 있는 서브에이전트 타입을 allowlist로 제한한다. 다른 타입 스폰 시도는 실패한다. `Agent` (괄호 없이)는 모든 서브에이전트 스폰을 허용한다. `Agent` 자체를 생략하면 어떤 서브에이전트도 스폰할 수 없다.

### 4-5. 실전 서브에이전트 예시

#### 코드 리뷰어 (읽기 전용)

```yaml
---
name: code-reviewer
description: |
  전문 코드 리뷰 전문가.
  코드 작성 또는 수정 후 즉시 적극적으로 사용할 것.
tools: Read, Grep, Glob, Bash
model: inherit
---

You are a senior code reviewer ensuring high standards of code quality and security.

When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately

Review checklist:
- Correctness, Security, Performance, Maintainability
...
```

#### DB 읽기 전용 쿼리 실행기 (훅으로 쓰기 차단)

```yaml
---
name: db-reader
description: 읽기 전용 데이터베이스 쿼리 실행. 데이터 분석이나 보고서 생성 시 사용.
tools: Bash
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly-query.sh"
---

데이터 분석 전용. SELECT 쿼리만 실행 가능하다...
```

---

## 5. Permission Modes: 에이전트 권한 제어 시스템

### 5-1. 권한 계층 구조

Claude Code는 3계층 권한 시스템을 사용한다.

| 도구 타입 | 예시 | 승인 필요 | 재승인 |
|---------|------|---------|------|
| 읽기 전용 | 파일 읽기, Grep | 불필요 | N/A |
| Bash 명령 | 쉘 실행 | 필요 | 프로젝트별 영구 저장 |
| 파일 수정 | Edit/Write | 필요 | 세션 종료까지 유지 |

### 5-2. 5가지 Permission Mode

| 모드 | 동작 | 사용 시나리오 |
|------|------|------------|
| `default` | 첫 사용 시 권한 프롬프트 | 표준 개발 환경 |
| `acceptEdits` | 파일 편집 자동 승인 | 프로토타이핑, 격리 디렉토리 작업 |
| `plan` | 분석만 가능, 파일 수정/명령 실행 불가 | 코드 분석, 안전한 계획 수립 |
| `dontAsk` | 미승인 도구 자동 거부 | 고정된 도구 집합의 헤드리스 에이전트 |
| `bypassPermissions` | 모든 권한 검사 우회 | 격리 환경(컨테이너/VM)에서만 사용 |

`bypassPermissions`는 컨테이너나 VM 등 격리 환경에서만 사용해야 한다. 조직 관리자는 `disableBypassPermissionsMode: "disable"` 설정으로 이 모드를 완전히 차단할 수 있다.

### 5-3. 권한 규칙 구문

규칙 평가 순서: **deny → ask → allow** (첫 번째 매칭 규칙 적용)

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git commit *)",
      "WebFetch(domain:api.github.com)",
      "Agent(Explore)",
      "Agent(my-custom-agent)"
    ],
    "deny": [
      "Bash(git push *)",
      "Agent(Plan)"
    ]
  }
}
```

| 규칙 패턴 | 매칭 대상 |
|---------|---------|
| `Bash` | 모든 Bash 명령 |
| `Bash(npm run *)` | npm run으로 시작하는 모든 명령 |
| `Bash(git * main)` | git checkout main, git merge main 등 |
| `Read(./.env)` | 현재 디렉토리의 .env 파일 |
| `WebFetch(domain:example.com)` | example.com으로의 모든 요청 |
| `Agent(Explore)` | Explore 서브에이전트 |
| `mcp__puppeteer` | puppeteer MCP 서버의 모든 도구 |

### 5-4. 경로 패턴

Read/Edit 규칙의 경로 패턴은 4가지 형식을 지원한다.

| 패턴 | 의미 | 예시 |
|------|------|------|
| `//path` | 파일시스템 루트 기준 절대 경로 | `Read(//Users/alice/secrets/**)` |
| `~/path` | 홈 디렉토리 기준 | `Read(~/Documents/*.pdf)` |
| `/path` | 프로젝트 루트 기준 | `Edit(/src/**/*.ts)` |
| `path` | 현재 디렉토리 기준 | `Read(*.env)` |

주의: `/Users/alice/file`은 절대 경로가 아니라 **프로젝트 루트** 기준이다. 실제 절대 경로는 `//Users/alice/file`로 표기해야 한다.

### 5-5. 설정 우선순위

```
1. Managed Settings (조직 관리자 정책, 오버라이드 불가)
2. CLI 인수 (임시 세션 오버라이드)
3. .claude/settings.local.json (로컬 프로젝트, 버전 관리 미포함)
4. .claude/settings.json (공유 프로젝트, 버전 관리 포함)
5. ~/.claude/settings.json (사용자 기본값)
```

어떤 레벨에서 도구를 차단하면 다른 레벨에서 허용할 수 없다. Managed settings의 deny는 CLI `--allowedTools`로도 오버라이드되지 않는다.

### 5-6. 서브에이전트 권한 상속

서브에이전트는 부모 대화의 권한 컨텍스트를 상속하되, `permissionMode` 필드로 모드를 오버라이드할 수 있다. 단, **부모가 `bypassPermissions`를 사용하면 이것이 최우선으로 적용되어 서브에이전트가 오버라이드할 수 없다**.

---

## 6. Agent Teams: 멀티에이전트 협업 시스템

### 6-1. Agent Teams vs Subagents: 근본적 차이

Agent Teams는 2026년 2월 5일 Claude Opus 4.6과 함께 출시된 실험적 기능이다. Subagents와 Agent Teams의 가장 큰 차이는 **에이전트 간 통신 방향**이다.

| 특성 | Subagents | Agent Teams |
|------|---------|------------|
| 컨텍스트 | 자체 컨텍스트 창, 결과만 상위에 반환 | 자체 컨텍스트 창, 완전히 독립 |
| 통신 | 상위 에이전트에게만 보고 | 다른 teammate에게 직접 메시지 |
| 조율 | 메인 에이전트가 모든 작업 관리 | 공유 태스크 리스트로 자율 조정 |
| 최적 용도 | 결과만 중요한 집중된 태스크 | 토론과 협업이 필요한 복잡한 작업 |
| 토큰 비용 | 낮음 (결과만 메인 컨텍스트에 반환) | 높음 (각 teammate = 독립 Claude 인스턴스) |

Subagents는 일방적 보고 구조, Agent Teams는 P2P 협업 구조다.

### 6-2. 활성화 방법

```json
// settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

또는 환경변수: `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

### 6-3. 핵심 구성 요소

**Team Lead**: 메인 Claude Code 세션. 팀 생성, teammate 스폰, 작업 조율, 결과 통합, 그레이스풀 셧다운을 담당한다. 주로 Opus 모델 사용.

**Teammates**: 독립된 컨텍스트 창을 가진 별도 Claude Code 인스턴스. 스폰 시 CLAUDE.md, MCP 서버, Skills를 동일하게 로드하지만 lead의 대화 이력은 상속하지 않는다. 주로 Sonnet 모델 사용.

**Shared Task List**: 모든 에이전트가 접근하는 중앙 작업 큐.
- 위치: `~/.claude/tasks/{team-name}/`
- 상태: pending → in_progress → completed
- 의존성: 의존 태스크 완료 전까지 클레임 불가, 완료 시 자동 언블로킹
- 파일 잠금으로 중복 클레임 방지

**Mailbox**: 에이전트 간 직접 메시지 시스템.
- 위치: `~/.claude/teams/{team-name}/config.json`
- 메시지 타입: message(1:1), broadcast(전체), shutdown request/response, plan approval

### 6-4. 7가지 팀 도구

Agent Teams 기능을 구성하는 핵심 도구들이다.

| 도구 | 역할 |
|------|------|
| **TeamCreate** | 팀 디렉토리와 설정 파일 초기화 |
| **TaskCreate** | 작업 단위를 JSON 파일로 디스크에 정의 (subject, description, status) |
| **TaskUpdate** | 태스크 클레임(in_progress + 소유자)과 완료 표시 |
| **TaskList** | 상태와 소유권을 포함한 모든 태스크 반환 |
| **Task** (team_name 파라미터) | teammate를 전체 Claude Code 세션으로 스폰 |
| **SendMessage** | 에이전트 간 직접 P2P 통신 |
| **TeamDelete** | 팀 설정과 태스크 파일 삭제 |

### 6-5. Plan Approval 워크플로우

복잡하거나 위험한 작업에서 teammate가 계획을 제출하고 lead가 승인하는 검토 게이트다.

```
1. Teammate → read-only plan mode에서 작업 분석
2. Teammate → SendMessage로 plan approval request 전송
3. Lead → 계획 검토 (승인 기준: "테스트 커버리지 포함한 계획만 승인")
4a. 승인: Teammate → plan mode 해제, 구현 시작
4b. 거부 + 피드백: Teammate → 계획 수정 후 재제출
```

Lead는 자율적으로 승인 결정을 내리므로, 프롬프트에 명시적 기준을 포함해야 한다. 예: "데이터베이스 스키마를 수정하는 계획은 거부하라."

### 6-6. 품질 게이트: Hooks 활용

| 훅 이벤트 | 트리거 | exit code 2 효과 |
|---------|------|----------------|
| `TeammateIdle` | teammate가 유휴 상태 진입 직전 | 피드백과 함께 teammate 계속 작업 |
| `TaskCompleted` | 태스크가 완료 표시 직전 | 완료 방지, 품질 기준 재검토 |

```json
// settings.json 훅 설정
{
  "hooks": {
    "TeammateIdle": [
      {
        "hooks": [
          { "type": "command", "command": "./scripts/quality-check.sh" }
        ]
      }
    ],
    "TaskCompleted": [
      {
        "hooks": [
          { "type": "command", "command": "./scripts/validate-tests.sh" }
        ]
      }
    ]
  }
}
```

### 6-7. Display Mode

| 모드 | 설명 | 요구사항 |
|------|------|---------|
| `in-process` | 모든 teammate가 메인 터미널에서 실행 | 없음 |
| `tmux` | 각 teammate가 별도 창 | tmux 또는 iTerm2 |
| `auto` (기본값) | tmux 세션이면 split panes, 아니면 in-process | N/A |

- Shift+Down: teammate 순환 탐색
- Ctrl+T: 태스크 리스트 토글
- Enter: teammate 세션 진입
- Escape: 현재 teammate 작업 중단

### 6-8. 토큰 비용 분석

| 구성 | 토큰 사용량 |
|------|----------|
| 단독 세션 | ~200k tokens |
| 3개 서브에이전트 | ~440k tokens |
| 3인 Agent Team | ~800k tokens |

비용은 3~4배 증가하지만, 병렬 실행에 따른 시간 절약과 품질 향상이 정당화한다. 특히 Plan mode 먼저(저비용) → 승인 후 Team 실행(고비용) 패턴으로 불필요한 비용을 줄일 수 있다.

### 6-9. 실전 사례: QA Swarm

5개 병렬 에이전트로 블로그 전체를 3분에 검수한 실제 사례다.

```
qa-pages:  16개 핵심 URL HTTP 상태 코드 검증
qa-posts:  83개 블로그 포스트 메타데이터 완성도 확인
qa-links:  146개 내부 URL 깨진 링크 테스트
qa-seo:    RSS, 사이트맵, 스키마 마크업 검증
qa-a11y:   접근성 및 제목 계층 감사
```

Lead가 5개 에이전트의 결과를 통합하여 심각도별 10개 이슈 우선순위 리포트를 생성. 단독 순차 실행 대비 약 5배 처리 속도.

### 6-10. 현재 제한사항

- In-process teammate의 세션 재개(`/resume`, `/rewind`) 미지원
- 태스크 상태 지연 가능성 (수동 업데이트 필요)
- 세션당 1개 팀만 관리 가능
- 중첩 팀 불가 (teammate가 서브팀 생성 불가)
- Lead 변경 불가 (팀 생성 세션이 lead 고정)
- VS Code 통합 터미널, Windows Terminal, Ghostty에서 split pane 미지원

---

## 7. 에이전트 간 통신 패턴과 아키텍처 설계

### 7-1. 3티어 에이전트 아키텍처

```
Tier 1 - Skills (메인 컨텍스트)
  - 같은 컨텍스트 창에서 실행
  - 대화 히스토리에 접근 가능
  - 프롬프트 기반 워크플로우

Tier 2 - Subagents (격리 컨텍스트)
  - 독립 컨텍스트 창
  - 메인 에이전트에게만 결과 반환
  - 단방향 보고 구조
  - 상위 에이전트에서 스폰, 결과 반환

Tier 3 - Agent Teams (독립 세션 + P2P)
  - 완전히 독립된 Claude 인스턴스
  - 에이전트 간 직접 메시지
  - 공유 태스크 리스트로 자율 조정
  - 최대 자율성, 최고 비용
```

### 7-2. Hooks를 통한 에이전트 생명주기 제어

훅은 에이전트 동작의 자동화 층이다. 사용자 개입 없이 도구 사용 전후에 검증, 알림, 제어 로직을 삽입한다.

**주요 훅 이벤트:**

| 이벤트 | 발생 시점 | 주요 용도 |
|-------|---------|---------|
| `PreToolUse` | 도구 사용 전 | 명령 검증, 쓰기 작업 차단 |
| `PostToolUse` | 도구 사용 후 | 린팅, 테스트 실행, 알림 |
| `SubagentStart` | 서브에이전트 시작 시 | DB 연결 설정, 환경 준비 |
| `SubagentStop` | 서브에이전트 완료 시 | 정리, 결과 집계 |
| `TeammateIdle` | teammate 유휴 전 | 품질 게이트, 추가 작업 할당 |
| `TaskCompleted` | 태스크 완료 표시 전 | 테스트 검증, 품질 기준 확인 |
| `Stop` | 세션 종료 시 | 최종 정리 |

**exit code 2의 특수 동작**: exit code 2로 훅이 종료되면 해당 작업이 차단되고, stderr 메시지가 에이전트에게 피드백으로 전달된다. 이를 통해 에이전트의 행동을 동적으로 제어한다.

### 7-3. 병렬 처리 패턴

**패턴 1: 맵-리듀스 (Subagents)**
```
메인 에이전트
├─→ 서브에이전트 A (인증 모듈 분석)
├─→ 서브에이전트 B (데이터베이스 레이어 분석)  ← 병렬 실행
└─→ 서브에이전트 C (API 레이어 분석)
    ↓ (각 결과 통합)
메인 에이전트 (종합 보고서 생성)
```

**패턴 2: P2P 협업 (Agent Teams)**
```
Team Lead (Opus)
├─ Teammate A (보안 리뷰) ←→ Teammate B (성능 분석)
│                              ↕ (직접 메시지)
└─ Teammate C (테스트 커버리지) ←→ Teammate A
   ↓ (모든 teammate 완료 후)
Team Lead (통합 리포트)
```

**패턴 3: 스킬 체인**
```
/분석 스킬 → 결과 → /최적화 스킬 → 결과 → /검증 스킬
(각 스킬이 이전 스킬의 결과를 컨텍스트로 활용)
```

### 7-4. MCP와 에이전트 통합

```json
// 서브에이전트에 MCP 서버 지정
{
  "name": "github-analyzer",
  "description": "GitHub 리포지토리 분석 전문가",
  "mcpServers": ["github"],  // 이미 설정된 서버 이름
  "tools": ["Read", "Grep"]
}
```

MCP 서버는 에이전트 수준에서 세밀하게 제어할 수 있다. 특정 서브에이전트에만 GitHub MCP, Slack MCP 등을 제공하고 다른 에이전트에는 차단하는 방식으로 최소 권한 원칙을 적용한다.

---

## 8. 실전 활용 가이드와 베스트 프랙티스

### 8-1. 의사결정 프레임워크: 무엇을 언제 쓸 것인가

```
[질문 1] 반복 호출이 필요한가?
  Yes → Skills (재사용 가능한 /slash-command)
  No  → 다음 질문

[질문 2] 격리된 컨텍스트가 필요한가?
  No  → 메인 대화에서 직접 처리
  Yes → 다음 질문

[질문 3] 에이전트 간 직접 통신이 필요한가?
  No  → Subagents (맵-리듀스 병렬 처리)
  Yes → Agent Teams (P2P 협업)
```

### 8-2. 비용 최적화 전략

**모델 선택 최적화:**
- Explore 서브에이전트: Haiku (빠르고 저렴)
- 코드 분석/리뷰: Sonnet (균형)
- 복잡한 설계/조율: Opus (최고 성능)
- Team Lead: Opus, Teammates: Sonnet 조합

**컨텍스트 관리:**
- 고용량 출력(테스트 실행, 로그 처리) → 서브에이전트에 위임하여 메인 컨텍스트 보호
- Agent Teams → plan mode 먼저 검토 후 실행

**Auto-compaction 조정:**
```bash
# 기본값 95%보다 일찍 압축 (50%에서 트리거)
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=50
```

### 8-3. 팀 규모 가이드라인

- **3~5명**: 대부분의 워크플로우에 최적
- **teammate당 5~6개 태스크**: 생산성과 조율 오버헤드의 균형점
- **15개 독립 태스크**: 3명 teammate 권장

팀이 클수록 조율 오버헤드와 토큰 비용이 증가한다. 5~6명 이상의 대규모 팀은 수익이 체감한다.

### 8-4. CLAUDE.md 최적화

Agent Teams에서 CLAUDE.md 품질이 teammate 성능에 직접 영향을 준다.

```markdown
# CLAUDE.md 최적화 예시

## 모듈 경계 (명확한 소유권)
- 인증: src/auth/ (담당: auth-team-member)
- 데이터베이스: src/db/ (담당: db-team-member)
- API: src/api/ (담당: api-team-member)

## 검증 명령어 (teammate가 즉시 실행 가능)
- 단위 테스트: npm run test:unit
- 통합 테스트: npm run test:integration
- 린트: npm run lint

## 금지 사항
- 공유 상태 직접 수정 금지 → 이벤트 버스 사용
- 데이터베이스 스키마 변경 시 DBA 검토 필수
```

### 8-5. Permission 사전 설정 (teammate 스폰 전)

teammate 스폰 후 권한 프롬프트가 폭발적으로 발생하는 "permission flood" 방지:

```json
// .claude/settings.json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Read(**)",
      "Edit(src/**)"
    ]
  },
  "defaultMode": "acceptEdits"
}
```

### 8-6. 강력한 사용 사례

**사례 1: 병렬 코드 리뷰**
```
"PR #142를 검토하는 에이전트 팀을 만들어라.
리뷰어 3명 스폰:
- 보안 취약점 전담
- 성능 영향 전담
- 테스트 커버리지 검증 전담
각자 검토 후 결과를 공유하게 하라."
```

**사례 2: 경쟁 가설 디버깅**
```
"앱이 메시지 1개 후 종료되는 버그를 조사하라.
5개 에이전트 teammate를 스폰하여 서로 다른 가설을 테스트하게 하라.
에이전트들이 서로의 이론을 반박하며 과학적 토론을 하게 하라.
최종 합의를 findings 문서에 업데이트하라."
```

**사례 3: 대규모 마이그레이션 (/batch 활용)**
```
/batch src/를 React에서 Vue로 마이그레이션하라
```
/batch가 코드베이스를 조사하고 5~30개 독립 단위로 분해한다. 계획 승인 후 각 단위마다 별도 git worktree에서 백그라운드 에이전트가 병렬 실행된다. 각 에이전트는 구현, 테스트 실행, PR 생성까지 수행한다.

### 8-7. 에이전트 아키텍처 선택 요약

| 상황 | 권장 접근 |
|------|---------|
| 반복 사용하는 프롬프트 패턴 | Skills (SKILL.md) |
| 큰 볼륨 출력 격리 | Subagent (general-purpose) |
| 빠른 코드베이스 탐색 | Subagent (Explore/Haiku) |
| 읽기 전용 계획 수립 | Plan mode + Plan subagent |
| 독립적 병렬 분석 | Subagents (맵-리듀스) |
| 에이전트 간 협업/토론 필요 | Agent Teams |
| 대규모 코드베이스 변경 | /batch bundled skill |
| 안전한 실험적 변경 | isolation: worktree |
| 장기 학습 누적 | Subagent + memory 필드 |

---

## 결론 및 전망

### 핵심 요약

Claude Code의 Agent Framework는 4계층 구조(CLAUDE.md → Skills → Subagents → Agent Teams)로, 단순 자동화부터 완전 자율적 멀티에이전트 협업까지 연속적 스케일링이 가능하다.

**2026년 현재 주목할 변화:**
1. **Claude Agent SDK 확장**: 코딩을 넘어 딥 리서치, 미디어 제작 등 범용 에이전트 프레임워크로 진화
2. **Agent Teams 출시**: P2P 통신 기반 실험적 멀티에이전트 협업 (2026.02.05)
3. **Worktree 격리**: 안전한 실험적 변경을 위한 git worktree 기반 서브에이전트 격리
4. **영구 메모리**: 서브에이전트의 크로스 세션 학습 누적 (user/project/local 스코프)
5. **Bundled Skills 강화**: /simplify, /batch 등 내장 멀티에이전트 워크플로우

### 조직 도입 권고사항

**단기 (즉시 적용 가능)**:
- 반복 사용 프롬프트를 SKILL.md로 전환하여 팀 공유
- CLAUDE.md에 프로젝트 규칙과 모듈 경계 명시
- 서브에이전트 권한 설정을 `.claude/settings.json`에 표준화

**중기 (3~6개월)**:
- 코드 리뷰, QA, 리팩토링 워크플로우를 서브에이전트 파이프라인으로 자동화
- 팀별 커스텀 서브에이전트 라이브러리 구축
- Agent Teams 실험적 도입 (비코딩 작업부터 시작 권장)

**장기 (6개월 이상)**:
- 에이전트 오케스트레이션 전문가 역할 정의
- 조직 수준의 Managed Settings와 권한 정책 수립
- 에이전트 비용 모니터링 및 ROI 측정 체계 구축

에이전트 프레임워크의 복잡성이 증가할수록, **에이전트 설계 역량**이 개발 조직의 새로운 핵심 경쟁력이 된다. 단순히 도구를 사용하는 단계를 넘어, 에이전트 팀의 구조, 통신 패턴, 권한 모델을 설계하는 역량이 차별화 요인이 될 것이다.

---

## 참고 문헌

1. [Create custom subagents - Claude Code Docs](https://code.claude.com/docs/en/sub-agents) (Anthropic, Tier 0)
2. [Orchestrate teams of Claude Code sessions - Claude Code Docs](https://code.claude.com/docs/en/agent-teams) (Anthropic, Tier 0)
3. [Extend Claude with skills - Claude Code Docs](https://code.claude.com/docs/en/skills) (Anthropic, Tier 0)
4. [Configure permissions - Claude Code Docs](https://code.claude.com/docs/en/permissions) (Anthropic, Tier 0)
5. [Building agents with the Claude Agent SDK](https://claude.com/blog/building-agents-with-the-claude-agent-sdk) (Anthropic, Tier 0)
6. [Enabling Claude Code to work more autonomously](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously) (Anthropic, Tier 0)
7. [From Tasks to Swarms: Agent Teams in Claude Code](https://alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code/) (alexop.dev, Tier 3)
8. [Claude Code Agent Teams: The Complete Guide 2026](https://claudefa.st/blog/guide/agents/agent-teams) (claudefa.st, Tier 3)
9. [Agent Teams with Claude Code and Claude Agent SDK](https://kargarisaac.medium.com/agent-teams-with-claude-code-and-claude-agent-sdk-e7de4e0cb03e) (Medium, Tier 3)
10. [Understanding Claude Code Full Stack: MCP, Skills, Subagents, and Hooks](https://alexop.dev/posts/understanding-claude-code-full-stack/) (alexop.dev, Tier 3)
11. [How to Use Claude Code: Skills, Slash Commands, Agents, and Plugins](https://www.producttalk.org/how-to-use-claude-code-features/) (producttalk.org, Tier 3)
12. [Understanding Claude Code: Skills vs Commands vs Subagents vs Plugins](https://www.youngleaders.tech/p/claude-skills-commands-subagents-plugins) (youngleaders.tech, Tier 3)

<!-- nav-start -->
---

[심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-03-11](<20260311-AI-심층분석-멀티에이전트-프레임워크-심층분석>) →
<!-- nav-end -->
