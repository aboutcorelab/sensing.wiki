# Claude Code로 1인이 멀티채널을 자동화하는 법 — 예시 중심 가이드

*📅 2026-06-20 · 🔖 ClaudeCode, 자동화, 멀티채널, 헤드리스, MCP, 훅, 스킬, 1인운영*

---

## 1. Executive Summary

Claude Code는 "헤드리스 실행 + 스케줄 + 채널 연결"을 조합하면 한 사람이 여러 채널을 무인으로 굴리는 운영실이 된다.

- 상황: Claude Code는 대화형 코딩 도구를 넘어, `claude -p` 헤드리스 실행·훅·스킬·MCP·채널 연동으로 **무인 자동화 런타임**으로 쓸 수 있다.
- 판단: 1인 멀티채널 자동화의 핵심은 6개 빌딩블록이다 — ①헤드리스(`claude -p`) ②스케줄(cron/launchd·`/schedule`·`/loop`) ③훅(settings.json) ④스킬·커맨드·서브에이전트 ⑤MCP 서버 ⑥채널(Discord/iMessage). 이들을 조합해 "한 채널로 받고 → 처리 → 여러 채널로 발행"한다.
- 액션: 반복 파이프라인을 스킬/서브에이전트로 패키징하고, launchd/cron으로 헤드리스 실행을 걸고, 채널(MCP)로 입출력을 연결한다. 비가역 작업엔 승인 게이트를 둔다.
- 신뢰도: 높음 — Claude Code 공식 문서 기반 + 실제 운영 사례(본 워크스페이스 aboutcorelab 셋업)로 검증.

### 핵심 빌딩블록 한눈에

| 빌딩블록 | 용도 | 대표 예시 |
|---------|------|----------|
| 헤드리스 `claude -p` | 무인 실행(스크립트·cron) | `claude -p "<프롬프트>" --permission-mode bypassPermissions` |
| 스케줄 | 정기·반복 실행 | macOS launchd / cron / `/schedule`(클라우드) / `/loop`(세션) |
| 훅(settings.json) | 결정적 자동 동작 | PostToolUse로 자동 포맷, Stop으로 완료 알림 |
| 스킬·커맨드·에이전트 | 재사용 파이프라인 패키징 | `.claude/skills/`, `.claude/commands/`, `.claude/agents/` |
| MCP 서버 | 외부 채널·도구 연결 | Discord·Gmail·GitHub·DB를 `.mcp.json`으로 |
| 채널 | 인바운드 수신 → 응답 | Discord/iMessage 메시지 → `reply` 도구로 회신 |

### Top Takeaways

1. `claude -p`(헤드리스)는 cron·launchd에 걸어 사람 없이 전체 파이프라인을 완주시키는 출발점이다.
2. 입력 채널(Discord)로 받아 라우팅하고, 출력은 여러 채널(블로그·SNS·Threads·이메일)로 동시에 발행하는 "1:N 팬아웃"이 멀티채널 자동화의 본질이다.
3. 외부/비가역 작업(게시·발송·삭제)은 무인이라도 승인 게이트를 둬야 사고가 안 난다.

## 2. 빌딩블록 상세 (예시 중심)

### 2.1 헤드리스 실행 — `claude -p`

무인 자동화의 출발점이다. 터미널 없이 스크립트·cron에서 Claude Code를 돌린다.

```bash
# 기본형 — 프롬프트 하나로 전체 작업 완주
claude -p "오늘자 리포트를 생성하고 발행하라" --permission-mode bypassPermissions

# 파이프 입력 → 결과를 파일로
cat error.log | claude -p "이 에러를 한 줄로 설명해줘" > analysis.txt

# 구조화 출력(JSON) — 후속 스크립트가 파싱
claude -p "main.py의 함수 이름을 모두 뽑아줘" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
```

주요 플래그: `--permission-mode`(acceptEdits/bypassPermissions/dontAsk/auto), `--output-format`(text/json/stream-json), `--model`, `--allowedTools "Bash(git *),Read,Edit"`, `--continue`/`--resume <session-id>`(멀티턴), `--append-system-prompt`.

무인 핵심은 **권한 프롬프트 우회**다. cron에서 사람이 "허용"을 누를 수 없으므로 `--permission-mode bypassPermissions`(또는 `--allowedTools`로 화이트리스트)로 돌린다. 프롬프트는 **자기완결형**으로 써야 한다 — 중간에 되묻거나 백그라운드 대기로 빠지면 무인 세션이 미완 종료된다.

### 2.2 스케줄 — 세 가지 선택지

| 방식 | 실행 위치 | 특징 |
|------|----------|------|
| **macOS launchd / cron** | 로컬 Mac | 로컬 의존(파일·비밀값·MCP) 파이프라인에 적합. Mac 켜져 있어야 함 |
| **`/schedule` 클라우드 루틴** | Anthropic 인프라 | 머신 불필요·안정적. 최소 간격 1시간. cron 표현식·GitHub 이벤트·API 트리거 |
| **`/loop` 세션 루프** | 로컬 세션 | 세션 떠 있는 동안 폴링(고정/동적 간격). 7일 후 만료 |

launchd 예시(매일 08:00 헤드리스 실행):

```xml
<key>ProgramArguments</key>
<array>
  <string>/bin/zsh</string>
  <string>/path/to/daily_job.sh</string>
</array>
<key>StartCalendarInterval</key>
<dict><key>Hour</key><integer>8</integer><key>Minute</key><integer>0</integer></dict>
```

클라우드 루틴은 `/schedule daily report at 9am`처럼 자연어로 만들고, 외부 이벤트로도 깨운다:

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/{id}/fire \
  -H "Authorization: Bearer $TOKEN" -d '{"text":"Sentry alert SEN-4521 fired ..."}'
```

선택 기준: **로컬 자원(비밀값·로컬 캐시·미등록 코드)에 의존하면 launchd/cron**, 어디서나 안정적으로 돌려야 하면 `/schedule`, 작업 중 폴링이면 `/loop`.

### 2.3 훅 — 결정적 자동 동작 (settings.json)

훅은 LLM 판단과 무관하게 **항상 실행**되는 셸 동작이다. `~/.claude/settings.json` 또는 `.claude/settings.json`에 둔다.

```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write",
        "hooks": [{ "type": "command",
          "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write" }] }
    ],
    "Stop": [
      { "matcher": "",
        "hooks": [{ "type": "command",
          "command": "osascript -e 'display notification \"작업 완료\" with title \"Claude\"'" }] }
    ]
  }
}
```

주요 이벤트: `SessionStart`(컨텍스트 주입), `PreToolUse`(위험 명령 차단, exit 2), `PostToolUse`(포맷·로깅), `Notification`(알림), `Stop`(완료 후처리), `PermissionRequest`(자동 승인). 자동화에서 훅은 "매번 빠짐없이 해야 하는 일"(포맷·알림·감사로그·차단)을 LLM에 맡기지 않고 보장하는 장치다.

### 2.4 스킬·커맨드·서브에이전트 — 파이프라인 패키징

한 사람이 반복 작업을 **재사용 단위**로 묶는 방법이다.

- **스킬**(`.claude/skills/<name>/SKILL.md`): frontmatter + 지시문. 사용자가 `/name`으로 호출하거나, description이 맞으면 Claude가 자동 호출. `allowed-tools`·`context: fork`(서브에이전트 격리)·`arguments` 지원.
- **커맨드**(`.claude/commands/<name>.md`): `/name` 슬래시 커맨드(스킬로 대체 권장이나 동작).
- **서브에이전트**(`.claude/agents/<name>.md`): 독립 컨텍스트로 특정 역할 위임(리서치·검증 등).

스킬 예시(프롬프트에 동적 컨텍스트 주입):

```yaml
---
description: PR 요약. 배포 전 변경 점검에 사용.
allowed-tools: Bash(gh *)
---
## PR diff
!`gh pr diff`
이 PR을 3줄로 요약하라...
```

`!` 명령은 Claude가 스킬을 보기 전에 실행돼 출력이 자리표시자를 대체한다. 1인 운영에서 스킬은 "내 파이프라인을 슬래시 한 번으로" 만드는 핵심이다.

### 2.5 MCP 서버 — 외부 채널·도구 연결

MCP(Model Context Protocol)로 Discord·Slack·Gmail·GitHub·DB 등을 붙인다. `.mcp.json`에 선언한다.

```json
{
  "mcpServers": {
    "github": { "type": "stdio", "command": "npx", "args": ["@modelcontextprotocol/server-github"] },
    "discord": { "type": "http", "url": "https://discord.example/mcp" }
  }
}
```

CLI로도 추가한다: `claude mcp add --name <n> --url <url> --type http`. 주의 — **로컬 `.mcp.json`의 MCP 서버는 클라우드 루틴에 자동 상속되지 않는다.** 클라우드에서 쓰려면 claude.ai 커넥터로 연결해야 한다.

### 2.6 채널 — 인바운드 수신 → 응답

채널(Discord/iMessage)은 MCP 플러그인으로 외부 메시지를 세션에 밀어 넣는 양방향 통로다. 설정은 `/discord:configure`로 봇 토큰을 넣고 접근 정책을 둔다.

핵심 규칙: **트랜스크립트 출력은 발신자에게 도달하지 않는다.** 모든 응답은 `reply` 도구로 `chat_id`를 되돌려 보내야 한다. 파일은 `reply`의 `files:[절대경로]`로 첨부한다.

## 3. 멀티채널 패턴

### 3.1 인바운드 라우팅 (한 채널로 받아 분배)

```
[Discord 메시지 도착]
  → 채널 플러그인이 세션에 주입
  → (라우터 서브에이전트가) 어떤 파이프라인/커맨드인지 판별
  → 해당 작업 실행
  → reply 도구로 결과 회신(파일이면 첨부)
```

요청이 작업이면 라우팅·실행, 질문이면 직접 답, 비가역 작업이면 먼저 확인을 묻는다.

### 3.2 아웃바운드 팬아웃 (한 산출물 → 여러 채널)

```
[리포트 1건 생성]
  → 블로그(WordPress) 발행
  → 위키(GitHub) 발행
  → 노트(Obsidian) 복사
  → 내부 SNS 포스팅
  → Threads 초안 + 승인 후 발행
  → Discord로 완료 보고
```

1:N 팬아웃이 멀티채널 자동화의 본질이다. 같은 콘텐츠를 채널 성격에 맞게 변형(리포트→블로그→Threads 요약)해 동시에 내보낸다.

## 4. 실전 예시 — aboutcorelab 1인 운영실 (이 워크스페이스)

가장 구체적인 예시는 이 글이 만들어진 환경 자체다. 한 사람이 Claude Code로 AI 센싱·리서치·블로그·Threads·위키를 무인 운영한다.

### 4.1 스케줄(launchd) 잡들

| 잡 | 시각 | 하는 일 |
|----|------|--------|
| daily-sensing | 08:00 | 헤드리스로 센싱 리포트 생성→팩트체크→Wiki/Obsidian/SNS 발행→Threads 초안 제안 |
| daily-wiki-ingest | 03:00 | 어제 수집 URL을 위키에 클립·인제스트 |
| threads-topics-morning/afternoon/evening | 09/13/19시 +랜덤 | 리서치 풀에서 Threads 주제 3~4개 큐레이션 제안 |
| threads-token-refresh | 매주 월 | Threads API 토큰(60일) 자동 갱신 |

각 잡은 `daily_*.sh` 래퍼가 `claude -p "<자기완결 프롬프트>" --permission-mode bypassPermissions`로 헤드리스 실행하고, 끝에 `notify_*.py`가 Discord로 curl 알림을 보낸다.

### 4.2 입력 채널 → 라우팅

Discord로 "리서치 해줘 …" 같은 메시지가 오면, 라우터 서브에이전트가 어느 서브프로젝트의 어떤 커맨드인지 판별(EXECUTION PLAN)하고 메인 세션이 실행한다. 결과는 `reply` 도구로 회신한다. 외부/비가역(게시·발행)은 먼저 확인을 묻는다.

### 4.3 출력 팬아웃

리포트 1건이 나오면 → GitHub Wiki·Obsidian Vault·내부 SNS(`site/`)·Threads(API)·Discord 보고로 동시에 퍼진다. Threads는 외부/비가역이라 **초안 생성+추천까지만 자동, 발행은 사용자 승인 후**(`publish-api`).

### 4.4 채널 연동(MCP·API)

- Discord: MCP 플러그인(인바운드 + `reply`)
- Threads: Meta Graph API를 표준 라이브러리로 직접 호출(`publish.py` — 컨테이너 생성→발행, 답글, 삭제, 토큰 갱신)
- WordPress/Gmail/Gemini: REST·SDK로 발행·수집

### 4.5 승인 게이트(무인에서도)

게시·발송·삭제 같은 외부/비가역 작업은 무인 파이프라인이라도 **사람 승인**을 끼운다. 예: Threads는 초안을 Discord로 보여주고 "올려"를 받아야 발행. 이게 무인 자동화의 안전벨트다.

## 5. 도구 선택 가이드

| 하고 싶은 것 | 최적 도구 |
|-------------|----------|
| 1회성 스크립트 실행 | `claude -p` |
| 머신 없이 안정적 정기 실행 | `/schedule` 클라우드 루틴 |
| 로컬 자원 의존 정기 실행 | launchd / cron |
| 작업 중 폴링 | `/loop` |
| 매번 빠짐없는 동작(포맷·알림·차단) | 훅(settings.json) |
| 반복 파이프라인 재사용 | 스킬(`.claude/skills/`) |
| 외부 시스템 연결 | MCP 서버(`.mcp.json`) |
| 역할 위임·컨텍스트 격리 | 서브에이전트(`.claude/agents/`) |
| 채널 입출력(Discord 등) | 채널 플러그인 + `reply` 도구 |

## 6. 한계·주의

- **로컬 의존**: launchd/cron은 Mac이 켜져 있을 때만 돈다. 어디서나 돌리려면 클라우드 루틴.
- **무인 한계**: 헤드리스가 외부 신호 대기·되묻기로 빠지면 세션이 미완 종료된다. 프롬프트를 자기완결형으로, "백그라운드 대기 금지" 가드를 넣는다.
- **토큰·사용량 한도**: 무인 헤드리스도 사용량 한도에 걸리면 즉시 종료한다(센싱·인제스트가 한도 리셋 직전 시각에 실패한 사례). 모델 다운그레이드·스케줄 시각 조정으로 회피.
- **비가역 작업**: 게시·발송·삭제·force-push는 무인이라도 승인 게이트·화이트리스트로 막는다.
- **클라우드 루틴의 MCP 상속 안 됨**: 로컬 `.mcp.json`은 루틴에 안 따라간다. claude.ai 커넥터로 별도 연결.
- **버전 의존**: 플래그·기능은 버전에 따라 다를 수 있다(2026-06 기준).

## 7. 출처

- Claude Code 공식 문서 — 헤드리스/SDK/훅/스킬/MCP/루틴 (platform.claude.com/docs) — https://platform.claude.com/docs/en/claude-code
- Claude Code Headless Mode 가이드(MindStudio) — https://www.mindstudio.ai/blog/claude-code-headless-mode-autonomous-agents
- Claude Code as an Autonomous Agent: Advanced Workflows 2026(SitePoint) — https://www.sitepoint.com/claude-code-as-an-autonomous-agent-advanced-workflows-2026/
- Claude Code in CI/CD and Headless Automation(Konishi) — https://hidekazu-konishi.com/entry/claude_code_cicd_and_headless_automation.html
- 실운영 사례: 본 워크스페이스 aboutcorelab 자동화 셋업(launchd·헤드리스·Discord 채널·Threads API·블로그·SNS)

<!-- nav-start -->
---

← [이전 2026-06-19](<20260619-AI-기술리서치-openrouter-technical-architecture>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-21](<20260621-AI-기술리서치-ai-agent-security-defense-in-depth>) →
<!-- nav-end -->
