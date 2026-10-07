# Claude Code iMessage 플러그인 셀프챗 중복 메시지 이슈와 해결 방법

**리포트 유형**: AI 심층분석 (Marketing)
**발행일**: 2026-04-18
**작성**: 어바웃코어랩 AI 마케팅 준비 팀
**대상**: 어바웃코어랩 CEO

---

## Executive Summary

**목적 선언**: 본 리포트는 Anthropic의 Claude Code iMessage 플러그인이 **연구 프리뷰 기간(2026년 3월 27일경 출시)** 중 셀프챗(자기 자신에게 메시지 전송) 시나리오에서 반복적으로 보고되는 **중복 메시지·에코 루프·권한 누출 이슈**를 기술·비즈니스·보안 관점에서 분석하고, 어바웃코어랩 조직 내 도입 여부에 대한 의사결정 근거를 제시하는 것이다.

### SCR (Situation-Complication-Resolution)

- **Situation**: Claude Code Channels는 2026년 3월 20일 연구 프리뷰로 공개된 뒤 1주일 만에 iMessage가 추가되어 macOS 환경에서 외부 서버 없이 **로컬 chat.db 직접 폴링 + AppleScript 전송** 방식으로 동작하는 공식 채널로 자리 잡았으며, 현재까지 **4,946건의 설치**가 기록되었다([claude.com](https://claude.com/plugins/imessage)).
- **Complication**: 그러나 공식 Anthropic 리포지토리와 관련 커뮤니티 프로젝트(OpenClaw)에서 **v2026.1.10~v2026.1.86에 이르는 다수 버전에 걸쳐 셀프챗 중복 메시지 및 에코 루프** 문제가 반복적으로 재보고되고 있다. 특정 사례에서는 약 53분간 야간에 자동 API 호출이 폭주하거나, SELF 세트 오염 버그로 인해 **148개의 무관한 연락처로 권한 승인 코드와 내부 도구 이름이 유출**되는 보안 사고가 발생했다([Issue #1010](https://github.com/anthropics/claude-plugins-official/issues/1010), [Issue #40221](https://github.com/anthropics/claude-code/issues/40221)).
- **Resolution**: 단기적으로는 (1) 셀프챗 금지·allowlist 강제화, (2) 타임스탬프 기반 watermark 보강, (3) `IMESSAGE_ACCESS_MODE=static` 설정으로 런타임 페어링 차단 같은 운영 가드레일을 적용하고, 중장기적으로는 **공식 GA 전환 전까지 프로덕션 도입을 보류**하되 샌드박스 환경에서 하이브리드 에이전트 아키텍처(로컬 파일 작업=Claude Code, 고위험 작업=클라우드 에이전트)로 평가를 지속할 것을 권고한다.

![Bug Summary The iMessage channel plugin sent permission relay prompts to an unrelated contact (my wife) who was not in any allowlist and had not se...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260418/20260418_item_03.webp)
*Bug Summary The iMessage channel plugin sent permission relay prompts to an unrelated contact (my wife) who was not in any allowlist and had not se...*
*출처: [iMessage channel sends permission relay prompts to unrelated contact · Issue #40221 · anthropics/claude-code](https://github.com/anthropics/claude-code/issues/40221)*


![I was just setting this up and trying to self message but then I kept hearing the message sent sound from Mac OS a bunch of times and one of those ...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260418/20260418_item_02.webp)
*I was just setting this up and trying to self message but then I kept hearing the message sent sound from Mac OS a bunch of times and one of those ...*
*출처: [iMessage - Permission prompts sent to unrelated contacts via polluted SELF set · Issue #1010 · anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/issues/1010)*


![iMessage messaging bridge with built-in access control. Reads chat.db directly, sends via AppleScript. Manage pairing.... Install this plugin to ex...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260418/20260418_item_01.webp)
*iMessage messaging bridge with built-in access control. Reads chat.db directly, sends via AppleScript. Manage pairing.... Install this plugin to ex...*
*출처: [iMessage – Claude Plugin | Anthropic](https://claude.com/plugins/imessage)*


### 핵심 CTA (Call to Action)

1. **연구 개발팀**: 어바웃코어랩 내부 사용은 **self-chat-only 모드 + 전용 비밀번호 공유 없는 Apple ID**로 제한하며, `allowFrom`에 본인 번호를 절대 추가하지 않는다.
2. **보안·거버넌스**: Team/Enterprise 플랜의 `channelsEnabled`, `allowedChannelPlugins` 관리 설정으로 플러그인 범위를 통제한다([code.claude.com](https://code.claude.com/docs/en/channels)).
3. **제품/콘텐츠팀**: 본 이슈를 소재로 **개발자 대상 실전 가이드·트러블슈팅 콘텐츠**를 월내 1편 제작하여 어바웃코어랩의 AI Coding/Agentic 전문성을 브랜딩한다.

---

## 1. 주요 관심 이슈

### 1.1 프리뷰 단계 제품의 구조적 리스크

Anthropic 공식 문서는 iMessage 플러그인이 **연구 프리뷰** 상태이며, Claude Code v2.1.80 이상을 요구하고 `--channels` 플래그 문법·프로토콜이 피드백에 따라 변경될 수 있음을 명시하고 있다([code.claude.com](https://code.claude.com/docs/en/channels)). 즉 현재 관찰되는 셀프챗·중복·권한 누출 이슈는 단순 버그가 아니라 **프리뷰 단계 제품을 프로덕션 경로에 배치한 구조적 리스크**가 표면화된 결과다.

### 1.2 유사 사례의 공통 패턴

아래 표는 보고된 네 개 대표 이슈의 공통 패턴을 정리한 것이다. 근본 원인은 다르지만 모두 **셀프챗/SELF 세트 식별 로직**을 중심으로 수렴한다.

| Issue 번호 | 버전 | 증상 | 핵심 원인 | 영향 |
|-----------|------|-----|---------|------|
| [openclaw #1649](https://github.com/openclaw/openclaw/issues/1649) | v2026.1.22 | 무한 에코 루프 | `allowFrom`에 본인 번호 추가 시 송수신 구분 실패 | 약 53분간 야간 API 폭주 |
| [openclaw #32166](https://github.com/openclaw/openclaw/issues/32166) | 다수 버전 | 동일 텍스트가 2초 간격 중복 삽입 | `is_from_me:true/false` 복제본이 chat.db에 생성 | `is_from_me=false` 복제본이 필터 우회 |
| [anthropics/claude-plugins-official #1010](https://github.com/anthropics/claude-plugins-official/issues/1010) | 2.1.84 | 148개 무관 연락처로 권한 코드 유출 | `last_addressed_handle` 쿼리가 SMS 단축코드/타 연락처를 SELF로 포함 | 도구명·Bash 명령·승인 코드 대량 노출 |
| [anthropics/claude-code #40221](https://github.com/anthropics/claude-code/issues/40221) | 2.1.86 | 허가 없는 연락처(배우자)로 권한 프롬프트 송신 | 채널 시작 시 13시간 전 메시지를 신규로 오인 | mcp__plugin_imessage_imessage__reply 노출 |

---

## 2. 배경 및 현황

### 2.1 Claude Code Channels 제품 개요

Claude Code Channels는 **실행 중인 로컬 Claude Code 세션**에 외부 메시징 플랫폼에서 이벤트를 푸시하는 MCP 서버 기반 기능이다. 2026년 3월 20일 Telegram·Discord로 공개된 후 약 1주일 뒤(3월 27일경) iMessage가 추가되었다([claudefa.st](https://claudefa.st/blog/guide/development/claude-code-channels)). 기술적으로는 다음 3가지 구성요소를 결합한다.

1. **SQLite 폴링**: `~/Library/Messages/chat.db`를 1초마다 폴링하고 `ROWID > watermark` 조건으로 신규 메시지를 감지한다.
2. **AppleScript 전송**: `osascript`로 `tell application "Messages" to send <text> to <chat_guid>`를 실행하며, text와 chat GUID는 argv로 전달되어 escape 안전성을 확보한다.
3. **MCP 도구 인터페이스**: `reply`와 `chat_messages` 두 도구를 Assistant에 노출한다([Anthropic 공식 README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).

### 2.2 셀프챗이 특권적으로 취급되는 이유

공식 README는 "**self-chat bypasses access control with no setup**"이라고 명시한다. 설계 의도는 소유자 본인의 편의성 극대화(allowlist 조작 없이 즉시 사용 가능)다. 그러나 이 특권적 취급이 역설적으로 중복·에코·권한 누출의 공격 표면이 되는 이유는 다음 두 가지다.

- **(A) 셀프챗은 자동 우회**: allowlist 확인을 생략하므로, SELF 세트 식별이 오염되면 안전 장치가 사실상 무력화된다.
- **(B) chat.db의 이중 기록**: iMessage 자체가 셀프챗 시 `is_from_me:true`와 `is_from_me:false` 두 레코드를 서로 다른 GUID로 기록하는 특성이 있어, `is_from_me=false` 필터만으로는 중복을 방지할 수 없다([openclaw #32166](https://github.com/openclaw/openclaw/issues/32166)).

### 2.3 운영 환경 요구사항

공식 문서와 커뮤니티 가이드가 공통적으로 요구하는 환경은 다음과 같다([code.claude.com](https://code.claude.com/docs/en/channels), [daveswift.com](https://daveswift.com/imessage-claude-code-channel/)).

- Claude Code **v2.1.80 이상** 및 **Bun 런타임**
- **claude.ai 로그인 (Pro/Max)** 필수. Console/API Key 인증 불가
- **macOS Full Disk Access** (터미널 앱 대상)
- **상시 실행 가능한 Mac** (Mac Mini/Studio 권장, MacBook 부적합)
- 24시간 운영 시 **launchd + tmux** 조합 필수

---

## 3. 심층 분석

### 3.1 기술적 분석 — 왜 셀프챗에서 중복이 발생하는가

#### 3.1.1 watermark 메커니즘의 한계

플러그인은 부팅 시 `MAX(ROWID)`를 watermark로 저장하고 이후 `ROWID > watermark` 조건으로 신규 메시지를 수집한다. 이 설계는 (1) 재시작 시 과거 메시지 재생 방지, (2) 서버 다운 중 메시지 누락 방지 두 가지 목적을 달성하지만, **셀프챗 시 chat.db가 동일 텍스트를 두 번(2초 간격) 서로 다른 GUID로 삽입**하는 iMessage 고유 동작에 대해서는 watermark만으로 대응이 불가능하다([openclaw #32166](https://github.com/openclaw/openclaw/issues/32166)). 두 레코드 모두 `ROWID > watermark` 조건을 만족하기 때문이다.

#### 3.1.2 `is_from_me` 필터링 우회

현재 구현은 아웃바운드로 직접 송신한 메시지(`is_from_me:true`)는 `reply` 핸들러에서 제거한다. 그러나 iMessage가 셀프챗 때 자동 생성하는 **반사 레코드(reflected record, `is_from_me:false`)**는 필터를 통과해 새로운 인바운드로 처리된다. Claude가 이에 응답하면 다시 두 개 레코드가 생성되고, 이 중 `is_from_me:false`가 또다시 신규 인바운드로 처리되며 **기하급수적 에코 루프**가 시작된다([openclaw #1649](https://github.com/openclaw/openclaw/issues/1649)).

#### 3.1.3 SELF 세트 오염 — 보안 영향의 핵심 원인

`server.ts:158-168`은 SELF 세트(소유자 주소 집합)를 두 쿼리로 구성한다([Issue #1010](https://github.com/anthropics/claude-plugins-official/issues/1010)).

```sql
-- 쿼리 1 (정확): 소유자의 실제 송신 주소
SELECT DISTINCT account FROM message
WHERE is_from_me = 1 AND account IS NOT NULL AND account != ''
LIMIT 50

-- 쿼리 2 (버그): SMS 단축코드/사업 핸들/타 연락처까지 포함
SELECT DISTINCT last_addressed_handle FROM chat
WHERE last_addressed_handle IS NOT NULL AND last_addressed_handle != ''
LIMIT 50
```

쿼리 2의 `last_addressed_handle`은 원래 "이 연락처에 도달하는 내 주소"를 의미하는 **per-chat 필드**이지만, Anthropic 공식 이슈 보고자의 사례에서는 SMS 단축코드, 'WHATSAPP', 'GoDaddy' 같은 사업 핸들, 심지어 **타인 전화번호**까지 포함해 148개 오염된 주소가 SELF 세트에 주입되었다. 그 결과 권한 요청 메시지가 148개 무관 연락처로 브로드캐스트되었고, 수신자가 `"yes [코드]"`로 회신하면 소유자 머신에서 임의 도구가 실행될 수 있는 **원격 권한 탈취 경로**가 열렸다.

#### 3.1.4 macOS 15 특이 버그

daveswift.com 가이드는 macOS 15에서 두 가지 추가 버그가 관찰됨을 기록한다([daveswift.com](https://daveswift.com/imessage-claude-code-channel/)).

1. **자체 채팅 메시지 누락**: 플러그인이 자체 메시지를 발신 영수증으로 오인해 무시. `server.ts`의 `handleInbound` 함수 패치 필요.
2. **"Can't get chat id" 오류**: 전화번호로 셀프챗 회신 시 발생. **iCloud 이메일로 메시지를 보내거나 폴백 메커니즘**을 추가해야 한다.

### 3.2 시장·비즈니스 분석

#### 3.2.1 설치 규모와 시장 신호

Anthropic 공식 페이지는 **4,946건 설치**를 기록한다([claude.com](https://claude.com/plugins/imessage)). 이는 프리뷰 단계 기능 치고는 견조한 수요이며, "코드 편집기를 떠나지 않고 모바일에서 에이전트를 제어하려는" 개발자 니즈가 실재함을 시사한다. MindStudio 분석은 이 수요를 4가지 유스케이스로 요약한다([mindstudio.ai](https://www.mindstudio.ai/blog/what-is-claude-code-imessage-channel)).

| 유스케이스 | 설명 | 시장 매력도 |
|---------|------|----------|
| 장시간 작업 위임 | 5~30분 소요 테스트·리팩토링·문서 생성 원격 시작 | 높음 |
| 비동기 작업 큐잉 | 외출 중 아이디어를 즉시 에이전트에 전송 | 높음 |
| 모바일 기반 쿼리 | "인증 모듈 현황은?" 같은 빠른 읽기 작업 | 중간 |
| 사전 작업 시작 | 출근길 명령, 도착 시 완료 | 중간 |

#### 3.2.2 경쟁 비교 — 3대 채널 포지셔닝

Channels 프리뷰가 제공하는 Telegram/Discord/iMessage 3개 채널은 서로 다른 트레이드오프를 가진다.

| 항목 | Telegram | Discord | iMessage |
|-----|---------|---------|----------|
| 인증 | Bot Token (BotFather) | Bot Token + OAuth2 | 없음 (로컬 전용) |
| 플랫폼 요구 | 없음 | 없음 | macOS 전용 |
| 멀티사용자 | 쉬움 | 쉬움 (길드) | 복잡 (allowlist 수동) |
| 보안 표면 | 외부 서버 (Telegram) | 외부 서버 (Discord) | 없음 (로컬) |
| 중복 이슈 보고 | 제한적 | 제한적 | **다수 보고** |
| 메시지 히스토리 | 없음 | 100개 | 전체 (chat.db) |

iMessage는 **로컬 전용**이라는 독보적 강점(외부 서버·토큰 불필요)을 가지나, macOS 종속성과 셀프챗 관련 중복·권한 누출 이슈로 인해 **"완성도 대비 리스크 곡선"**이 가장 가파르다.

#### 3.2.3 비즈니스 시사점 — 하이브리드 에이전트 아키텍처

MindStudio는 iMessage 채널을 클라우드 에이전트의 보완재로 제시한다([mindstudio.ai](https://www.mindstudio.ai/blog/what-is-claude-code-imessage-channel)). 어바웃코어랩이 고객 대상 컨설팅·자체 제품화에 활용할 수 있는 **하이브리드 아키텍처 원칙**은 다음과 같다.

- **로컬 파일 작업(코드 수정, git, MCP)**: Claude Code iMessage 채널
- **고신뢰도·민감·본인확인 필요 작업**: 클라우드 기반 에이전트(Claude.ai Remote Control, Slack 통합 등)
- **장기 실행·반복 작업**: 웹 세션(Claude Code on the web)

### 3.3 활용 사례 및 실전 적용

#### 3.3.1 셀프챗 중복 이슈 예방 설정(권장)

공식 문서와 이슈 분석을 종합한 예방 설정은 다음과 같다.

1. **`allowFrom`에 본인 번호를 절대 추가하지 않는다.** 셀프챗은 플러그인이 자동 우회하므로 번호 추가 자체가 무한 루프의 트리거다([openclaw #1649](https://github.com/openclaw/openclaw/issues/1649)).
2. **`IMESSAGE_ACCESS_MODE=static`**으로 설정해 런타임 페어링을 비활성화하고 사전에 정의된 `access.json`만 읽도록 한다([Anthropic README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).
3. **`IMESSAGE_ALLOW_SMS=false`** 유지. SMS 스푸핑 공격 차단.
4. **`IMESSAGE_APPEND_SIGNATURE=true`** 유지. "Sent by Claude" 서명으로 사용자 메시지와 에이전트 메시지 구분.
5. **Claude Code 최신 버전 사용**. Issue #40221은 v2.1.86에서도 재현되므로 공식 패치 릴리즈 노트를 매주 확인.

#### 3.3.2 권한 누출 대응 체크리스트

Issue #1010 사례를 기준으로 조직 내부 체크리스트를 제안한다.

- [ ] `allowFrom`에 본인 외 번호 추가 시 승인 프로세스 구축
- [ ] 권한 승인 코드는 **터미널 UI에서만 확인**, 메시지 회신으로 승인 금지
- [ ] 민감 명령(`rm`, `git push --force`, 자격증명 조회)은 `--dangerously-skip-permissions` 사용 절대 금지
- [ ] SMS 히스토리가 많은 계정은 사용 금지(쿼리 2의 오염 범위와 비례)
- [ ] 실사용 전 테스트 계정으로 24시간 모니터링 후 프로덕션 적용

#### 3.3.3 24시간 운영 구성

daveswift.com은 `launchd + tmux` 조합을 권장한다([daveswift.com](https://daveswift.com/imessage-claude-code-channel/)).

```bash
# 1. 실행 스크립트: ~/.claude/run-imessage-channel.sh
# 2. launchd plist: ~/Library/LaunchAgents/com.anthropic.claude-imessage.plist
# 3. 활성화
launchctl load ~/Library/LaunchAgents/com.anthropic.claude-imessage.plist
```

**주의**: 플러그인 업데이트 시 `server.ts` 수정분은 재적용이 필요하므로, 패치 파일을 별도 버전 관리하고 업데이트 후 자동 적용되는 스크립트를 구성하는 것이 좋다.

---

## 4. 전략적 인사이트

### 4.1 어바웃코어랩 내부 도입 기준

| 단계 | 대상 | 허용 범위 | 책임자 |
|----|-----|---------|-------|
| 1단계 (현재~GA 전) | 개인 개발자 | self-chat-only, 낮은 위험 작업, 비파괴 명령 | 개인 |
| 2단계 (GA 후 3개월) | 팀 샌드박스 | allowlist 기반, 코드 읽기/빌드 트리거 | 팀 리드 |
| 3단계 (GA 후 6개월) | 전사 도입 검토 | 보안팀 감사 완료 후 결정 | CISO 역할 |

### 4.2 콘텐츠 마케팅 관점에서의 기회

본 이슈는 어바웃코어랩이 "AI 에이전트 실전 운영" 영역에서 브랜드를 강화할 수 있는 **시의적 콘텐츠 소재**다. 제안 콘텐츠 3선은 다음과 같다.

1. **실전 블로그**: "Claude Code iMessage 플러그인, 셀프챗 루프 53분의 교훈 — 안전한 설정 5단계"
2. **영상 튜토리얼**: macOS 15 환경에서 `server.ts` 패치·launchd 구성·권한 검증을 실시간 시연
3. **기업 대상 가이드**: "연구 프리뷰 AI 플러그인, 프로덕션 도입 전 반드시 검증할 5가지" (Enterprise `channelsEnabled`·`allowedChannelPlugins` 활용법 포함)

### 4.3 확장 아이디어 — 자체 채널 개발

Anthropic은 `--dangerously-load-development-channels` 플래그와 Channels Reference를 통해 **자체 채널 구축**을 허용한다([code.claude.com](https://code.claude.com/docs/en/channels)). 어바웃코어랩은 다음 두 방향에서 진입 기회를 모색할 수 있다.

- **사내 Webhook 수신기 채널**: CI/CD·에러 트래커 이벤트를 Claude Code 세션으로 직접 푸시
- **KakaoTalk Work·Slack 전용 채널**: 국내 기업 고객 대상 로컬라이즈드 채널 공급

---

## 5. 리스크 및 대응 방안

| 리스크 | 발생 가능성 | 영향도 | 대응 방안 |
|-------|----------|-------|---------|
| 셀프챗 에코 루프로 API 비용 폭증 | 높음 | 중간 | `allowFrom`에 본인 번호 금지, 사용량 알림 설정 |
| SELF 세트 오염으로 권한 코드 외부 유출 | 중간 | **매우 높음** | `IMESSAGE_ACCESS_MODE=static`, SMS 많은 계정 사용 금지 |
| 프롬프트 인젝션으로 도구 실행 탈취 | 중간 | **매우 높음** | allowlist 엄격 운영, 수신 메시지 통한 access 변경 차단 확인 |
| macOS 업데이트 시 `server.ts` 패치 무효화 | 높음 | 낮음 | 패치 관리 스크립트화 |
| Claude Code GA 전 API/문법 변경 | 높음 | 중간 | 프로덕션 도입 보류, 샌드박스 평가만 진행 |
| 24시간 Mac 상시 가동으로 인한 전력·유지비 | 낮음 | 낮음 | Mac Mini(저전력) 전용 머신 분리 |

**핵심 원칙**: "텍스트 메시지가 컴퓨터에서 명령을 실행할 권한"이라는 MindStudio의 경고를 반복한다([mindstudio.ai](https://www.mindstudio.ai/blog/what-is-claude-code-imessage-channel)). **공유 환경·민감 데이터·본인 확인 필요 작업에는 iMessage 채널을 사용하지 않는다.**

---

## 6. 결론 및 CTA

### 결론

Claude Code iMessage 플러그인은 로컬 전용·외부 서버 불필요라는 독보적 가치를 제공하지만, **셀프챗 시나리오에 내재한 iMessage 이중 기록·SELF 세트 식별·watermark 한계**가 복합적으로 작용하며 중복 메시지·에코 루프·권한 누출 이슈가 연구 프리뷰 전 기간에 걸쳐 반복 보고되고 있다. 4,946건 설치라는 시장 수요 신호에도 불구하고, 현재는 **샌드박스 환경의 개인 개발자 실험 단계**에 머물러야 한다.

어바웃코어랩 관점에서 본 이슈는 세 가지 기회를 내포한다.

1. **내부 도입 가이드라인**을 선제적으로 수립해 향후 GA 단계에서 빠르게 확장.
2. **콘텐츠 마케팅 소재**로 활용하여 AI 에이전트 실전 운영 권위 확보.
3. **자체 채널 개발**을 통해 국내 시장·사내 시스템 통합 기회 선점.

### CTA — 즉시 실행 항목 (Next 2 Weeks)

1. **[연구개발팀]** 샌드박스 Mac Mini에서 self-chat-only 모드로 72시간 실사용 테스트 후 로그·API 사용량 리포트 제출.
2. **[보안팀]** `channelsEnabled`/`allowedChannelPlugins` 거버넌스 문서 초안 작성.
3. **[콘텐츠팀]** "Claude Code iMessage 셀프챗 루프 분석" 블로그 초안 4월 말까지 완성.
4. **[경영진]** 5월 경영회의에서 Claude Code 전사 도입 로드맵 검토(본 리포트 기반).

---

## 부록: Q&A

### Q1. 셀프챗을 **절대** 쓰면 안 되는가?

아니다. 공식 README는 셀프챗이 "즉시 작동, 지연 없음"의 강점이라고 명시한다([Anthropic README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)). 다만 **(1) `allowFrom`에 본인 번호를 추가하지 않기, (2) 최신 버전 사용, (3) `IMESSAGE_APPEND_SIGNATURE=true` 유지** 세 가지를 지키면 단순 읽기·가벼운 명령 수준에서는 안전하게 활용 가능하다.

### Q2. Anthropic은 언제 GA로 전환하는가?

공식 문서는 GA 일정을 공개하지 않았다. 다만 "프리뷰 기간 중 `--channels` 문법과 프로토콜이 변경될 수 있다"는 경고와 함께, Team/Enterprise 관리 설정(`channelsEnabled`, `allowedChannelPlugins`)이 이미 준비되어 있어 **2026년 하반기 이전 GA 가능성**이 낮다고 판단된다([code.claude.com](https://code.claude.com/docs/en/channels)).

### Q3. Issue #1010 같은 권한 누출이 어바웃코어랩에도 발생할 수 있는가?

사용 환경에 따라 다르다. 보고자 환경(macOS 26.3.1, Claude Code 2.1.84)에서는 **811개 DM 채팅 중 710개가 SMS**인 조건에서 버그가 발현했다. SMS 히스토리가 적은 업무용 Apple ID는 노출 표면이 상대적으로 작지만, 본 이슈가 근본 수정되기 전까지는 **동일 구조 결함이 재현될 가능성**을 배제할 수 없다.

### Q4. Telegram/Discord 채널 대신 iMessage를 선택할 이유는?

**외부 서버·토큰 불필요**라는 단 하나의 이유다. 사내 보안 정책상 외부 봇 토큰 발급이 제한적이거나, 클라우드 기반 메시징 플랫폼 사용이 금지된 조직에서는 iMessage가 유일한 선택지일 수 있다. 그러나 현재 보고된 이슈들을 고려하면, Telegram/Discord의 상대적 안정성이 보안 정책 조정 비용을 상회할 가능성이 높다.

### Q5. 우리 회사도 자체 채널을 개발해야 하는가?

**전략적 판단 사항**이다. 단기적으로는 공식 채널을 활용한 PoC·콘텐츠 제작이 우선이며, 중장기적으로 (1) 국내 메시징 플랫폼(KakaoTalk Work) 통합 수요, (2) 사내 에러 트래커·CI 이벤트 푸시 수요가 확인될 경우 `--dangerously-load-development-channels`를 활용한 자체 채널 개발을 검토할 수 있다.

---

## 참고 자료

### Tier 0 — Anthropic 공식 및 GitHub 공식 리포지토리

1. [iMessage Plugin README — claude-plugins-official](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)
2. [Push events into a running session with channels — Claude Code Docs](https://code.claude.com/docs/en/channels)
3. [iMessage Plugin — Anthropic](https://claude.com/plugins/imessage)
4. [Issue #1010: Permission prompts sent to unrelated contacts via polluted SELF set](https://github.com/anthropics/claude-plugins-official/issues/1010)
5. [Issue #40221: iMessage channel sends permission relay prompts to unrelated contact](https://github.com/anthropics/claude-code/issues/40221)
6. [Issue #46551: iMessage plugin notifications/claude/channel not delivered](https://github.com/anthropics/claude-code/issues/46551)
7. [Issue #1649 (openclaw): iMessage self-chat creates echo loop despite v2026.1.22 fixes](https://github.com/openclaw/openclaw/issues/1649)
8. [Issue #32166 (openclaw): iMessage self-chat echo reflected duplicate messages](https://github.com/openclaw/openclaw/issues/32166)

### Tier 3 — AI 전문 미디어 및 실무 가이드

9. [Claude Code Channels: Telegram, Discord & iMessage (2026) — claudefa.st](https://claudefa.st/blog/guide/development/claude-code-channels)
10. [How to Text Claude Code From Your iPhone via iMessage — daveswift.com](https://daveswift.com/imessage-claude-code-channel/)
11. [What Is Claude Code iMessage Channel? — MindStudio](https://www.mindstudio.ai/blog/what-is-claude-code-imessage-channel)

---

**작성**: 어바웃코어랩 AI 마케팅 준비 팀 | **발행일**: 2026-04-18 | **버전**: v1.0

<!-- nav-start -->
---

← [이전 2026-04-16](<20260416-AI-심층분석-claude-code를-활용한-업무개발-routine-구축>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-04-18](<20260418-AI-심층분석-claude-design>) →
<!-- nav-end -->
