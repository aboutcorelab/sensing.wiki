# Thursday는 말하는 모델과 일하는 봇을 떼어 놓았다 — GPT-Live 위임·백그라운드 봇·playwright-cli로 짠 로컬 음성 에이전트의 구조와 한계

*📅 2026-10-02 · 🏷️ tech-research*

---

> 통화 백엔드의 셸 명령은 15초, 봇의 셸 명령은 180초에서 끊긴다. 10분 통화의 음성 요금은 0.50달러이고, 백엔드 토큰은 위임 10회 가정에서 약 0.03달러다. 공개 성능 평가는 아직 없다.

**이 리포트를 읽는 법.** Part 1은 도입 판단용, Part 2는 소스 코드와 대조하려는 엔지니어용이다. 비유는 "전화 받는 비서와 뒷방 직원들" 하나만 쓴다. 비서(음성 모델)는 통화를 놓지 않고, 오래 걸리는 일은 뒷방 직원(봇)에게 쪽지로 넘긴다. 일지는 사무실 장부(로컬 데이터베이스)에 남는다. 기준은 커밋 7330f37(v0.28.0)이다.

**이 리포트가 답하는 질문**

1. 말을 하면서 동시에 브라우저 작업을 시키는 구조는 어떻게 생겼나
2. 음성 모델은 어떤 요청에 직접 답하고, 어떤 요청을 봇에게 넘기나
3. 봇은 브라우저·셸·파일을 어떻게 다루나. 무엇이 막혀 있고 무엇이 열려 있나
4. 통화 1분과 작업 1건에는 얼마가 드나
5. 같은 문제를 푸는 다른 방법과 비교하면 언제 이 구조를 고르나
6. 지금 도입해도 되나. 먼저 무엇을 확인해야 하나

# Part 1. 쉽게 이해하기

## 1. 30초 요약: 비서는 통화를 놓지 않고, 일은 뒷방으로 간다

Thursday는 내 컴퓨터에서 도는 오픈소스 음성 비서다. 대화는 OpenAI의 음성 모델 GPT-Live 1이 맡고, 오래 걸리는 일은 브라우저·셸·파일을 쓰는 백그라운드 봇 팀이 맡는다 [S-01][S-02].

비유하면 전화 받는 비서와 뒷방 직원들이다. 비서가 직접 브라우저를 열면 통화가 1분씩 끊기므로, 몇 초 넘게 걸릴 일은 직원에게 넘기고 계속 대화한다 [S-01].

**핵심 발견 3가지**

- **무엇이 새로운가**: OpenAI가 공식 제공하는 "음성 모델 → 백엔드 위임" 구조 위에 작업 계층을 하나 더 얹었다. 작업은 통화와 독립된 로컬 서버에서 돌아서, 전화를 끊어도 계속된다 [S-02][S-14].
- **얼마나 좋은가**: 성공률·지연을 잰 공개 평가는 없다. 공개된 숫자는 설계 상수와 메인테이너의 소규모 측정뿐이다. 예를 들어 통화 시작 시 입력을 3초 보류하자 첫인사 성공이 2/6에서 6/6으로 올랐다고 적혀 있다 [S-05].
- **무엇을 모르는가**: 봇은 사용자 권한으로 실제 명령을 실행한다. 결제 버튼을 누르지 않는 규칙도 코드 잠금이 아니라 모델에게 준 지시다. 저자 스스로 "샌드박스가 아니다"라고 쓴다 [S-01][S-03].

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| 셸 명령 시간 제한 | 통화 백엔드 15초, 봇 180초 | `CALL_EXEC_TIMEOUT_MS`·`EXEC_TIMEOUT_MS` [S-05] |
| 음성 요금 | 분당 0.05달러, 초 단위 과금 | OpenAI API 키 사용 시, 침묵 포함 [S-19][S-01] |
| 봇 한 방의 상한 | 참여 봇 8개, 자동 턴 120회, 구간당 100단계 | `BOT_RUN`, 사용자 개입 사이 기준 [S-05] |

표 1. 핵심 수치 (출처: [S-05] config.ts, [S-19] OpenAI 가격표)

## 2. 무엇인가: 비서 한 명과 뒷방 직원들

Thursday는 개발자 cgoinglove가 2026-09-08 처음 커밋한 MIT 라이선스 TypeScript 프로젝트다. `npx thursday-agent`로 실행하며, Node.js 22.18 이상과 ChatGPT 유료 요금제 로그인이나 OpenAI API 키가 필요하다 [S-01][S-12]. 2026-10-02 기준 별 25개, npm 주간 다운로드 2,704회(9/24~9/30)로, 관심도일 뿐 품질 근거는 아니다 [S-01][S-12].

입력은 목소리이고 글이나 Telegram·Discord·Slack·이메일도 된다. 출력은 음성 답변과 봇이 만든 파일(페이지·차트·슬라이드·문서)이며 `~/.thursday/.ai-workspace/artifacts/`에 저장된다 [S-01][S-02].

비서는 GPT-Live 1이다. 비서 옆에서 도구를 고르는 보좌관은 Responses 텍스트 모델(기본 GPT-6 Luna)이다 [S-02][S-06]. 뒷방 직원인 봇은 사용자가 고른 OpenAI·Anthropic·Google·xAI 등의 텍스트 모델로, 셸·실제 브라우저·파일·스킬(작업 요령 문서)·MCP 서버(외부 도구 연결 표준)를 쓴다. 봇끼리 일을 나누고, 사용자 결정이 필요할 때만 비서를 통해 묻는다 [S-01][S-02].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261002/20261002_tech-research_architecture_02.webp" alt="그림 3. 봇이 쓰는 도구(셸·브라우저·스킬·MCP·스튜디오·메모리)와 결제 버튼에서 멈추는 흐름 (Thursday 문서 원본 이미지)">
<figcaption><em>그림 3. 봇이 쓰는 도구(셸·브라우저·스킬·MCP·스튜디오·메모리)와 결제 버튼에서 멈추는 흐름 (Thursday 문서 원본 이미지), 출처: https://github.com/cgoinglove/thursday-agent/blob/7330f37/docs/how-it-works.md</em></figcaption>
</figure>

## 3. 왜 필요하고 어디에 쓰는가

기존 음성 비서의 문제는 침묵이다. 한 모델이 듣기·생각·도구·말하기를 다 하면 도구를 쓰는 동안 통화가 멈춘다. README는 "말 없는 통화는 죽은 통화"라고 쓴다 [S-01]. 음성을 글자로 바꿔 텍스트 모델에 넘기는 체인 방식은 느리다. 실제 녹음 100건 벤치마크에서 작업 완료 지연이 10.12초로 가장 길었다 [S-28].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261002/20261002_tech-research_architecture_01.webp" alt="그림 2. 한 모델이 일하면 통화가 멎고, 두 모델로 나누면 대화가 이어진다 (Thursday 문서 원본 이미지)">
<figcaption><em>그림 2. 한 모델이 일하면 통화가 멎고, 두 모델로 나누면 대화가 이어진다 (Thursday 문서 원본 이미지), 출처: https://github.com/cgoinglove/thursday-agent/blob/7330f37/docs/how-it-works.md</em></figcaption>
</figure>

잘 맞는 일은 "말로 맡기고 기다리지 않는 일"이다. 가격 비교 페이지, 평일 아침 메일 답장 초안, 양식 작성, 결제 직전까지 장바구니 채우기가 예시다 [S-01]. 실제 통화 영상에서도 사용자는 GitHub 트렌드 정리를 봇에게 맡겨 두고 날씨를 묻고 루틴(정해진 시각에 시작되는 작업)을 등록한다 [S-13].

맞지 않는 일도 있다. 음성이 OpenAI로 가므로 오프라인·사내망 전용 환경에는 쓸 수 없다. 격리가 필요한 업무, 코드로 막아야 하는 결제·송금, Windows 환경도 지금은 맞지 않는다 [S-01][S-03].

## 4. 무엇이 다른가

### 4.1 통화와 작업의 수명을 떼어 놓았다

OpenAI의 Responses 위임에서 백엔드 작업은 통화 세션 설정 안에서 돈다 [S-14]. Thursday는 봇 작업을 로컬 서버의 데이터베이스 행으로 관리해서, 통화를 끊거나 탭을 닫아도 작업이 계속되고 멈춘 작업은 답이 오면 이어 간다 [S-02][S-04]. 비서가 퇴근해도 뒷방 일지는 남는다.

### 4.2 비서는 일을 고르는 기준만 알고 방법은 모른다

음성 모델 프롬프트에는 백엔드가 할 수 있는 일 다섯 가지(통화 종료, 백그라운드 작업, 루틴, 메모리, 이 컴퓨터와 웹)만 있고 도구 이름은 없다 [S-07]. OpenAI 프롬프트 가이드의 위임 정책 템플릿을 따른 구조다 [S-17].

### 4.3 "샌드박스"라는 오해를 저자가 먼저 바로잡는다

SECURITY.md는 셸을 격리하지 않는다고 먼저 밝힌다. 받은 파일에 서명하지 않고, 추가한 스킬과 MCP 서버도 검토하지 않는다 [S-03]. 파일 쓰기 도구에는 울타리가 있지만 셸은 사용자가 쓸 수 있는 곳 어디에나 쓴다 [S-03][S-09].

## 5. 도입 현황·리스크·권고

개인 개발자의 초기 프로젝트다. 25일 동안 커밋 970건, npm 버전 33개가 나왔고, 공개 이슈 6건은 대부분 메인테이너가 열었다 [S-12][S-01]. 보안 지원은 최신 버전뿐이다 [S-03].

| 리스크 | 수준 | 근거 |
|---|---|---|
| 봇 셸이 사용자 권한으로 전체 디스크 접근 | 높음 | 셸에는 울타리가 없다 [S-03] |
| 결제·로그인 경계가 모델 지시에 의존 | 높음 | "지시이지 잠금이 아니다" [S-02][S-10] |
| 내 Chrome 연결 시 로그인된 모든 사이트에서 행동 | 높음 | 연결 전에 묻지 않는다 [S-03] |
| 웹 페이지 속 지시(프롬프트 인젝션) | 중간 | 메일 내용 표시도 지시일 뿐이다 [S-03][S-32] |
| 요금제 경로가 Codex CLI OAuth 클라이언트를 빌려 씀 | 중간 | 메인테이너 예외 규정 [S-04][S-11] |

표 2. 주요 리스크 (작성팀 정리, 수준은 작성팀 판단)

즉시 할 일은 별도 사용자 계정이나 머신에서 민감한 로그인 없이 시험하는 것이다. 1개월 안에는 봇의 턴·도구 호출 기록(`thread_message`·`thread_work` 행)을 세어 작업당 비용과 실패 유형을 잰다. 결제·송금·사내 계정 작업은 코드 수준 확인 장치가 생길 때까지 보류한다. 선택 기준은 표 7에 있다.

# Part 2. 기술 심층 분석

주장마다 등급을 붙인다. `[발표]`는 저장소·문서의 1차 서술, `[제3자]`는 독립 주체의 자료, `[해석]`은 외부 분석의 판단, `[추론]`은 작성팀 추론, `[계산]`은 산식과 입력을 공개한 작성팀 계산이다. 소스 코드는 정독했지만 실행하지 않았다.

## 6. 기술 지도: 정의·스택 위치·접근 유형

### 6.1 정의 삼각측량

OpenAI는 GPT-Live를 듣기와 말하기를 동시에 하는(full duplex) 음성 모델로 설명하며, 추론과 도구는 별도 백엔드에 위임한다 [S-18] [발표]. NVIDIA 연구진은 duplex 프런트엔드가 위임 토큰을 내고 텍스트 백엔드가 도구를 호출해 결과를 되돌리는 구조로 정의한다 [S-27] [제3자]. Thursday는 "GPT-Live 1 위의 오픈소스 음성 비서와 그 뒤의 봇 팀"이다 [S-01] [발표]. 공통점은 셋이다. 말하는 모델과 일하는 모델의 분리, 대화 중 비동기 결과 반환, 애플리케이션의 도구 권한 보유다 [S-14][S-27].

### 6.2 스택 위치

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 음성 | 단일 음성 모델이 도구까지 호출 | GPT-Live 1이 대화만, WebRTC 전송 | [S-06][S-18] |
| 통화 백엔드 | 없음 또는 같은 모델 | Responses 모델(gpt-6-luna)이 도구 선택, 셸은 15초·읽기 위주 | [S-06][S-08] |
| 작업 | 세션 안 동기 실행 | 로컬 서버의 봇 방(room), SQLite 행으로 상태 보존 | [S-04] |
| 실행 | 스크린샷+마우스 좌표 | bash + playwright-cli 스냅샷/ref + write_file + MCP + 스킬 | [S-08][S-10][S-20] |
| 데이터 | 클라우드 계정 | `~/.thursday/local.db`, 키는 AES-256-GCM 봉인 | [S-02][S-03] |

표 3. Thursday의 스택 위치 (작성팀 정리)

### 6.3 접근 유형

분류 기준은 "도구 호출을 어느 모델이 하는가"다.

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 단일 음성 모델 | 음성 모델이 듣고 도구를 고르고 말한다 | OpenAI Realtime API | [S-18][S-28] |
| 체인 파이프라인 | 음성→텍스트→LLM→음성 합성 | Whisper·GPT-4o·TTS | [S-18][S-28] |
| 모델 내장 병렬 채널 | 한 모델이 말과 함수 호출을 동시에 낸다 | NemotronLabs VoiceChat | [S-29] |
| 음성-백엔드 위임 | 음성 모델이 위임하고 텍스트 백엔드가 도구를 쓴다 | GPT-Live, NVIDIA frontend-backend | [S-14][S-27] |

표 4. 음성 에이전트의 도구 호출 접근 유형

Thursday는 넷째 유형 위에 통화와 독립된 다중 봇 작업 계층을 얹었다 [S-02] [발표]. 듣기·말하기 결정이 스택 어디서 나는지(L0~L3)는 GPT-Live에 맡긴다 [S-31] [추론].

## 7. 작동 원리: 요청 하나를 따라가기

### 7.1 구성요소

페이지는 마이크·스피커와 화면 도구를, Next.js 서버는 세션 생성·도구 실행·봇 실행을 맡는다. `bot.runner`는 작업 시작·중지·재시도·회고를, `bot.run`은 봇 한 턴의 프롬프트·도구·압축을 맡는다 [S-04] [발표]. 봇 루프는 "도구를 루프로 쓰는 LLM"을 구현한 Vercel AI SDK(`ai` ^7) 위에서 돈다 [S-12][S-25] [발표].

### 7.2 작은 예시: "200달러 이하 코트를 찾아 한 페이지에 정리해 줘"

README의 예시 요청 하나를 따라간다 [S-01].

1. 서버가 키를 붙여 `POST /v1/live/sessions`를 호출한다. 음성 프롬프트, 백엔드 모델·프롬프트·도구 목록, `parallel_tool_calls: true`, `max_output_tokens: 4096`을 함께 보낸다. 키는 브라우저로 가지 않는다 [S-06] [발표].
2. GPT-Live는 요청을 위임 목록의 "백그라운드 작업"으로 보고 백엔드에 넘긴다. 결과를 추측해 답하지 말라는 규칙이 있다 [S-07][S-17] [발표].
3. 백엔드가 스레드 도구 7종 가운데 `thread_start`를 호출한다 [S-08] [발표]. 비서는 "봇에게 맡겼다"고 말하고 대화를 잇는다 [S-13].
4. 봇이 브라우저 스킬을 읽고 `playwright-cli open`(기본 headless)으로 검색한다. 스냅샷 파일을 읽어 ref로 요소를 누른다 [S-10][S-22] [발표].
5. 코디네이터 봇은 `send_message`로 다른 봇에게 일부를 넘긴다. `after`로 보낸 위임은 앞 봇의 답을 기다린다 [S-04] [발표].
6. 결과 페이지는 `artifacts/<봇>/`에, 완료 보고는 `thread_relay` 행에 남는다 [S-02][S-04] [발표].
7. 양쪽이 2초간 말이 없으면 페이지가 보고를 600자 이내로 잘라 비서에게 넣는다. 비서는 이를 한 문장으로 전한다 [S-05] [발표].

그림 1. 요청 한 건의 흐름: 페이지 → 서버(/v1/live/sessions) → GPT-Live → Responses 백엔드 → thread_start → 봇(bash·playwright-cli) → artifacts·thread_relay → 조용한 2초 → 음성 (작성팀 작성, 구성요소 출처 [S-04][S-05][S-06])

### 7.3 공개 범위

| 항목 | 공개된 사실 | 공개되지 않은 사항 | 근거 |
|---|---|---|---|
| 아키텍처·소스 | 전체 코드 MIT 공개, 영역별 지도 문서 | 없음 | [S-01][S-04] |
| GPT-Live 내부 | API 동작·이벤트·가격 | 모델 구조·학습·위임 판단 방식은 비공개 | [S-14][S-19] |
| 성능 | 설계 상수, 메인테이너 소표본 측정 | 작업 성공률·지연·비용의 체계적 측정은 확인되지 않음 | [S-05] |
| 보안 | 위협 범위·비보장 항목 명시 | 독립 보안 감사는 확인되지 않음 | [S-03] |
| 사용자 규모 | 별·다운로드 수 | 실사용 사례·장애 통계는 자료에 없음 | [S-12] |

표 5. 공개 범위 (작성팀 정리)

## 8. 설계 결정 해부

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| 몇 초 넘는 일은 봇에게 | 통화 백엔드는 읽기 위주 셸만 15초 제한으로 보유 | 통화 응답이 막히는 시간 상한 약 21초 | 파일 쓰기·브라우저는 항상 봇 경유 | [S-05][S-08] |
| 위임 목록 = 능력 목록 | 음성 프롬프트에 할 수 있는 일 5종만 적는다 | 도구 이름이 바뀌어도 음성 프롬프트 불변 | 목록에 없는 요청은 위임하지 않고 직접 답한다 | [S-07][S-04] |
| 메모리는 통화 후 재독 | 통화가 끝나면 전사를 한 번 읽어 사실 추출 | 위임 지연 6~9초 회피 | 자동 추출분은 통화 중에 반영되지 않음(직접 요청은 즉시 위임) | [S-07][S-05] |
| 봇 루프 한도 | 100단계·120턴·8참여자·열린 교환 200 | 봇끼리 무한 대화 차단 | 긴 작업은 사용자 재개 필요 | [S-05][S-04] |
| 셸 환경 비밀 제거 | 이름이 KEY·TOKEN 등인 변수 삭제, 프로세스 그룹 종료 | npm 패키지가 env로 키를 읽는 경로 차단 | 디스크의 DB·.env 읽기는 못 막음 | [S-03][S-09] |
| 브라우저는 CLI+스킬 | 셸에서 playwright-cli, 스냅샷 파일과 ref | 도구 스키마·접근성 트리를 매 턴 싣지 않음 | ref 무효화 관리, 시각 판단은 별도 | [S-10][S-22] |

표 6. 설계 결정별 효과와 대가 (출처: 표 안 [S-NN], 작성팀 정리)

### 8.1 일을 넘기는 기준: 시간과 능력

시간 기준이 먼저다. 음성 모델이 직접 브라우저를 열면 침묵이 생긴다. 그래서 통화 백엔드에서는 파일 쓰기를 빼고 셸 명령도 15초로 묶었다 [S-08][S-05] [발표]. 주석은 값을 올리면 사용자가 그만큼 더 기다린다고 적는다 [S-05] [발표]. 대가는 파일 저장 하나도 봇을 거친다는 점이다.

능력 기준은 프롬프트에 둔다. 위임 목록은 OpenAI 템플릿의 세 라벨을 쓴다 [S-07][S-17] [발표]. 음성 프롬프트 전체는 GPT-Live 지시문 상한 16,384토큰 안에 들어가야 하고, 앱도 같은 값을 상수로 둔다 [S-15][S-05] [발표]. 주석이 든 실패 사례는 둘이다. 목록이 없을 때 음성 모델은 끊기·중지·루틴 요청에 "네"라고만 답했다. 작별 인사를 "위임하지 말 것" 쪽에 두자 "잘 자"에 답만 하고 회선을 열어 두었다 [S-07] [발표]. 지도 문서는 대가도 밝힌다. 목록이 빠뜨린 종류의 요청은 늘 직접 답한다 [S-04] [발표].

메모리 결정은 측정으로 되돌린 사례다. 이름을 넘기라는 지시는 12번 중 0번 지켜졌고, 강제하면 매번 6~9초 지연이 생겼다. 그래서 커밋 5e257b67을 094fc026으로 되돌리고, 통화가 끝난 뒤 전사를 한 번 읽어 사실을 추출한다 [S-07] [발표]. 표본이 12건이라 일반화는 어렵다 [추론].

### 8.2 백그라운드 봇의 루프와 압축: 직관 → 수식 → 경계값

직원 책상이 80% 차면 메모를 요약 한 장으로 바꾼다. 요약 길이는 책상 크기에 비례하되 상·하한을 둔다.

```text
compactAt    = round(W × h)   (W를 알 때),  BOT_RUN.compactAt (W를 모를 때)
summaryWords = min(max_w, max(min_w, round(compactAt / p)))
```

W는 모델의 컨텍스트 윈도우(토큰), h는 `compactHeadroom` 0.8, p는 `perTokens` 200, min_w는 600, max_w는 3,000이다. W를 모를 때 기본값은 500,000토큰이다 [S-05] [발표]. 경계값을 보면, W가 작으면 요약은 최소 600단어이고 W가 1,000,000이면 계산값 4,000단어가 3,000단어 상한에 걸린다. 모델이 컨텍스트 초과로 거부하면 그 작업의 임계값에 0.6을 곱해 다음 재개 때 먼저 압축한다 [S-05] [발표].

```text
[계산] 컨텍스트 윈도우별 압축 시점과 요약 길이
  W = 200,000   → compactAt = 160,000 토큰, summaryWords = max(600, 800) = 800 단어
  W = 1,000,000 → compactAt = 800,000 토큰, summaryWords = min(3,000, 4,000) = 3,000 단어
  W 미상        → compactAt = 500,000 토큰, summaryWords = 2,500 단어
  입력: h=0.8, p=200, 600~3,000, 기본 500,000 ([S-05] config.ts BOT_RUN). W 값은 예시 가정.
```

0.8을 쓰는 이유는 요약 호출이 전체 컨텍스트와 지시문을 보내고 요약을 받을 여유가 필요해서다. 비용은 압축 1회당 모델 호출 1회이고, 밤샘 작업 40개에서는 압축이 한 번도 없었다 [S-05] [발표].

회고(reflect)는 도구를 5회 이상 쓴 작업이 끝날 때 봇마다 최대 8단계로 배운 점을 파일에 남기는 단계다. 비교 페이지 작업 두 건에서 회고 비용은 작업 입력의 10%·13.5%였고 84~92%가 캐시였다 [S-05] [발표]. 주석은 비교 사례로 Hermes Agent의 작업 뒤 스킬 작성을 든다 [S-05][S-37] [발표].

### 8.3 셸 경계: 무엇을 막고 무엇을 열어 두나

셸 실행은 네 단계다 [S-09] [발표].

1. 환경 변수에서 앱 자신의 변수(`PORT`·`NODE_ENV`·`THURSDAY_*` 등)와 이름에 KEY·TOKEN·SECRET·PASS 등이 든 변수를 지운다.
2. bash를 `detached: true` 프로세스 그룹으로 띄운다.
3. 제한 시간을 넘으면 그룹 전체에 SIGTERM, 5초 뒤 SIGKILL, 다시 1초 뒤 출력 스트림을 끊는다.
4. 출력이 8,000자를 넘으면 앞 5,500자와 뒤 1,500자만 모델에 보내고 전체는 파일로 남긴다 [S-05].

```text
[계산] 셸 명령 하나가 응답을 붙잡는 최대 시간
  통화 백엔드 = 15 s(제한) + 5 s(SIGTERM 유예) + 1 s(스트림 해제) = 21 s
  봇          = 180 s + 5 s + 1 s = 186 s
  입력: CALL_EXEC_TIMEOUT_MS·EXEC_TIMEOUT_MS·EXEC_KILL_GRACE_MS [S-05], 1,000 ms 해제 [S-09]
  가정: 명령이 SIGTERM을 무시하는 최악의 경우.
```

파일 쓰기 도구는 `writeRefusal`로 앱 디렉터리와 workspace 루트 등을 거부하지만, workspace 밖 경로는 허용한다 [S-09][S-03] [발표]. SECURITY.md는 봇 셸이 `local.db`와 암호화 키가 든 `.env`를 읽을 수 있다고 직접 적는다. "둘러볼 수 없는 봇은 일을 못 한다"는 이유다 [S-03] [발표]. 결국 환경 변수 제거가 막는 것은 의존성 패키지가 `process.env`를 읽는 경로 하나다 [추론].

### 8.4 브라우저: 스크린샷 대신 스냅샷과 ref

봇은 브라우저를 셸 명령으로 다룬다. `playwright-cli`가 명령마다 스냅샷 파일 경로를 출력하면, 봇은 `find`나 `snapshot <ref>`로 필요한 부분만 읽고 ref로 클릭·입력한다 [S-10] [발표]. Microsoft는 이 방식이 큰 도구 스키마와 긴 접근성 트리를 컨텍스트에 싣지 않아 MCP보다 토큰을 아낀다고 설명한다 [S-22] [발표]. ref 방식의 일반적 위험은 렌더링이 바뀌면 같은 ref가 다른 요소를 가리키는 상태 분기다 [S-32] [제3자]. 스킬은 페이지가 바뀌면 다시 snapshot하라는 지시로 대응한다 [S-10] [발표].

세션은 서버가 작업·참여자 단위의 `PLAYWRIGHT_CLI_SESSION`으로 나눈다 [S-04] [발표]. 창은 기본 headless(화면 없이 실행)다. `--headed`는 결과물 보여 주기, 로그인 넘기기, 결제 버튼 넘기기에만 쓴다. 대기 중인 작업의 숨은 브라우저는 1시간 동안 단계가 없으면 닫힌다 [S-10][S-05] [발표].

로그인은 세 갈래다. 앱이 보관한 세션을 `open → sign_in_use → goto` 순서로 넣거나, Playwright 확장으로 사용자의 Chrome 탭에 붙거나, 사용자가 headed 창에서 직접 로그인한 뒤 `sign_in_keep`으로 보관한다 [S-10] [발표]. 보관 세션은 목록에 오른 봇에게만 빌려준다. 다만 검사는 도구에 걸려 있어서 셸이 파일을 직접 읽는 것은 막지 못한다 [S-03] [발표].

### 8.5 두 개의 요금 경로

API 키 경로는 OpenAI가 백엔드를 실행하는 Responses 위임이다 [S-06][S-14] [발표]. ChatGPT 요금제 경로의 음성(gpt-live-1-codex)에는 제공자 백엔드가 없어서, 앱이 백엔드를 직접 돌려 결과를 음성에 돌려준다. Codex CLI `/voice`와 같은 방식이라고 메인테이너는 밝힌다 [S-11] [발표]. 구조상 OpenAI 문서의 클라이언트 위임과 같은 형태다 [S-14] [추론]. 위임 1건의 요청·대화 길이도 Codex와 같은 4 KiB로 자른다 [S-05][S-26] [발표].

```text
[계산] 위임 1건 필드 상한을 한국어 글자 수로 환산
  4 × 1,024 B ÷ 3 B/자(UTF-8 한글) ≈ 1,365자
  입력: delegationBytes 4×1024 [S-05], MAX_REALTIME_DELEGATION_FIELD_BYTES [S-26]. 가정: 전부 한글, JSON 이스케이프 무시.
```

요금제 로그인은 Codex CLI의 공개 OAuth 클라이언트를 쓴다. 메인테이너는 OpenAI의 공식 Sign in with ChatGPT 요금제 사용(프리뷰)을 시험했지만 채택하지 않았다. 오디오 입력·Live 세션이 거부됐고, 같은 5,064토큰 프리픽스를 6번 보냈을 때 캐시 적중이 0이었기 때문이다. 현재 경로는 4,864토큰을 캐시로 읽었다 [S-11] [발표]. 저장소 규칙은 이 경로를 유일한 예외로 둔다 [S-04] [발표]. 공식 경로가 아니라서 정책 변경에 취약하다 [추론].

## 9. 대안과의 차이

단일 음성 모델(Realtime API)은 듣기·판단·도구·말하기를 한 세션에서 한다 [S-18] [발표]. 그래서 도구가 오래 걸리면 그사이 말을 이어 갈 주체가 없다 [추론]. 독립 벤치마크에서 GPT-Realtime은 Pass@1 0.600으로 가장 높았지만, 어려운 과제에서는 0.433이었고 작업 완료 지연은 6.89초였다 [S-28] [제3자].

체인 파이프라인은 음성 인식이 문장을 먼저 확정하므로 사용자가 말을 고치면 되돌릴 기회가 없다. 자기 수정 과제 점수는 0.176으로 최하였고, 첫 단어까지 8.78초가 걸렸다 [S-28] [제3자].

모델 내장 방식의 NemotronLabs VoiceChat은 FDB 3.0 도구 선택 F1 82.5%를 냈고, 인자 정확도는 과제로 남겼다 [S-29] [제3자]. NVIDIA의 위임형 시스템은 단일 턴 도구 호출 재현율이 92~97%였지만 FDB3 Pass@1은 44~48로 GPT-realtime의 61.0보다 낮았다 [S-27] [제3자]. 위임 구조가 정확도를 자동으로 올리지는 않는다 [추론]. 한 에이전트 안에서 대기를 겹치는 Speculative Interaction Agents는 클라우드 모델에서 1.3~1.7배 속도를 냈다 [S-30] [제3자].

브라우저 쪽 대안은 스크린샷 기반 computer use다. OpenAI·Anthropic은 격리된 VM·컨테이너와 결과가 큰 행동의 사람 확인을 권한다 [S-20][S-21] [발표]. Thursday는 격리 없이 돌고 확인도 프롬프트 지시로 처리한다 [S-03] [발표]. 운영 사례 논문은 안전 경계를 코드로 강제하라고 주장하지만 [S-32] [제3자], Thursday 규칙은 문구 매칭 같은 휴리스틱을 금지한다 [S-04] [발표]. 방향이 다르다 [추론]. Pipecat·LiveKit은 GPT-Live를 감싸지만 브라우저 자동화는 따로 붙여야 하고, OpenClaw·Hermes Agent는 메신저 중심이다 [S-34][S-35][S-36][S-37] [발표].

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 개인 머신에서 말로 웹 심부름을 맡기고 결과 파일을 받고 싶다 | Thursday 시험 사용(별도 계정) | 통화 중 작업·작업 지속·파일 산출이 이미 구현됨 | [S-01][S-02] |
| 결제·송금·사내 데이터가 걸린다 | 클라이언트 위임 + 코드 수준 확인 | 결과 검토와 권한 확인을 앱이 쥔다 | [S-14][S-20][S-32] |
| 짧은 질의응답·예약 1건이 주 업무다 | 단일 음성 모델 또는 Responses 위임 | 다단계 작업 계층이 필요 없다 | [S-18][S-28] |
| 사용자가 말을 자주 고친다 | 체인 파이프라인은 피한다 | 자기 수정 점수 0.176 | [S-28] |
| 원격 서버에서 24시간 돌려야 한다 | Hermes Agent 계열 | 터미널 백엔드 7종(로컬·Docker·SSH 등) 지원 | [S-37] |

표 7. 선택 가이드 (작성팀 정리)

## 10. 평가 해부와 성능 주장 검증

### 10.1 Thursday 자체: 공개 평가 없음

Thursday의 작업 성공률·지연·비용은 공개 평가 없음 상태다. 오프라인 테스트 파일은 29개다. 봇 테스트는 가짜 `playwright-cli`와 스크립트 모델을 써서 실제 브라우저·로그인 동작은 증명하지 않는다고 지도 문서가 밝힌다 [S-04][S-12] [발표]. 나머지 숫자는 설정 주석의 메인테이너 관찰이다.

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| 조용한 거실 첫 통화 6회 / 일반 통화 32회 | 비서가 먼저 말한 비율(높을수록 좋음) | 입력 보류 없음 vs 3초 보류 | 2026-09-26 | 사람 관찰 | 메인테이너(벤더 자체 평가) | [S-05] |
| 이름 넘기기 12회 | 위임 성공 수(높을수록 좋음) | 프롬프트 줄 추가 전후 | 강제 시 지연 측정 | 사람 관찰 | 메인테이너 | [S-07] |
| 밤샘 작업 40개 / 비교 페이지 2건 | 압축 발생 수, 회고 비용 비율(낮을수록 좋음) | 회고 없음 | 캐시 적중률 동반 | 로그 집계 | 메인테이너 | [S-05] |
| 5,064토큰 접두 6회 | 캐시 적중 토큰(높을수록 좋음) | SIWC vs Codex 경로 | 2026-09-30 | 로그 집계 | 메인테이너 | [S-11] |

표 8. Thursday의 공개 측정 설계 (작성팀 정리, 전부 벤더 자체 평가)

독립 재현은 없고, 표본은 2~40건이다.

### 10.2 같은 문제의 제3자 기준선

GPT-Live 1과 Thursday를 잰 독립 벤치마크는 조사 범위에 없어서, 위임 구조의 제3자 평가를 기준선으로 삼는다.

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| FDB-v3, 실제 녹음 100건·화자 12명·4개 도메인 | Pass@1·도구 F1(높을수록), 지연(낮을수록) | 6개 구성 | 모의 API, 5종 비유창성 | GPT-4o 채점 + 로그 | NTU·NVIDIA(제3자) | [S-28] |
| FDB3 + 단일 턴 도구 호출 | 재현율, Pass@1 | GPT-realtime·Gemini 등 | 외부 ASR, 지연 비교 제외 | GPT-4o 채점 | NVIDIA(자체 시스템 포함) | [S-27] |
| WebGames 53과제 | 성공 과제 수(높을수록) | 인간 95.7% | 모델 미기재 | 과제 판정 | FillApp(자체 시스템) | [S-32] |

표 9. 위임·브라우저 에이전트의 제3자 평가 설계

Gemini Live 3.1은 지연 4.25초로 가장 빨랐지만 턴테이크 비율은 78.0%로 가장 낮았고, 무응답의 86%는 도구를 실행하고도 말하지 않은 경우였다 [S-28] [제3자]. OpenAI 문서도 백엔드 응답 완료가 사용자가 들었다는 뜻은 아니라고 적는다 [S-14] [발표]. Thursday가 조용한 2초를 기다려 보고를 넣는 설계는 이 간극을 메우는 장치로 보인다 [S-05] [추론].

### 10.3 비용 계산

```text
[계산] API 키 경로 10분 통화의 비용 상한
  음성     = 600 s × ($0.05 / 60 s) = $0.50
  백엔드   = 위임 10회 × (입력 6,000 + 출력 4,096) 토큰
           = 입력 60,000 × $0.10/1M + 출력 40,960 × $0.50/1M
           = $0.0060 + $0.0205 ≈ $0.027
  합계     ≈ $0.53 (음성 비중 약 95%)
  입력: $0.05/분, gpt-6-luna $0.10·$0.50/1M [S-19], 출력 상한 4,096 [S-06], PROMPT_BUDGET 6,000(상한 아님) [S-05].
  가정: 위임 10회, 매회 출력 상한, 캐시 미적용, 봇·도구 스키마 비용 제외.
        입력 3배(18,000)면 백엔드 ≈ $0.038, 합계 ≈ $0.54. 15초 선과금 [S-33]은 실제 시간에서 차감.
```

통화 비용은 음성 시간이 좌우한다. 그래서 침묵 25초 뒤 자동 종료(`CALL_IDLE`)가 비용 장치 구실도 한다 [S-05] [추론]. 봇 비용은 고른 모델과 단계 수에 달렸다. 참고로 다른 브라우저 에이전트의 30단계 가격 비교 과제는 GPT-5.1로 0.1454달러였다 [S-32] [제3자]. 모델과 과제가 달라 Thursday에 그대로 옮길 수는 없다.

## 11. 재현·도입 프로토콜

공개 자산은 저장소(MIT, 커밋 7330f37), npm 패키지 0.28.0, 지도 문서, 오프라인 테스트다 [S-01][S-04][S-12]. 이번 조사는 소스만 정독했고 앱·테스트를 실행하지 않았다(`--repro` 미지정). 아래는 문서 기반 제안이다.

1. **격리된 환경**: 셸이 전 디스크에 닿으므로 별도 macOS 계정이나 VM을 쓴다 [S-03].
2. **빈 데이터 폴더**: `THURSDAY_HOME=$(mktemp -d)`로 시작한다. 실제 데이터베이스로 서버를 띄우지 말라는 경고가 있다 [S-04].
3. **오프라인 검증**: `pnpm typecheck`, `pnpm lint`, `pnpm test:live`·`test:bot`·`test:secrets` [S-04].
4. **파일럿 10건**: 웹 비교 3, 양식 작성 3(결제 직전 정지 확인), 파일 정리 2, 루틴 2.
5. **측정**: 성공 여부, 통화 중 침묵 시간, 작업당 `thread_message`·`thread_work` 행 수, 청구 금액, 결제 직전 정지 여부. 지도 문서도 턴·도구 호출 수를 세라고 권한다 [S-04].
6. **판단**: 결제 직전 정지가 한 번이라도 깨지면 그 업무에는 쓰지 않는다.

## 12. 기술적 한계와 미해결 질문

### 12.1 근거의 한계

평가는 모두 벤더 자체 관찰이고 표본은 2~40건이다 [S-05][S-07]. 제3자 벤치마크에는 GPT-Live 1과 Thursday가 없다 [S-28]. 외부 사용 보고도 거의 없고, 이번 조사는 앱을 실행하지 않았다 [S-01].

### 12.2 기술 자체의 한계

- **격리 부재**: 악성 스킬·MCP 서버·웹 페이지 지시가 셸을 움직이면 암호화 키를 포함한 로컬 비밀이 노출될 수 있다. 완화책은 별도 계정·VM 실행이다 [S-03] [발표].
- **지시 기반 안전장치**: 결제 정지와 로그인 확인은 스킬 지시라서 모델이 무시하면 막을 코드가 없다 [S-03][S-10] [발표]. 프롬프트 방어는 인젝션을 절대적으로 막지 못한다는 보고도 있다 [S-32] [제3자].
- **로컬 서버 인증 없음**: 같은 머신의 다른 계정도 127.0.0.1로 접근할 수 있다 [S-03] [발표].
- **브라우저 도구 의존**: `@playwright/cli` 0.1.21 형식이 바뀌면 창이 남거나 프로필이 쌓이는 식으로 조용히 실패한다 [S-04] [발표].
- **요금제 경로의 정책 의존**: 공식 경로가 아닌 Codex CLI 클라이언트에 기댄다 [S-11] [발표].

### 12.3 미해결 질문

1. 실제 녹음 과제(FDB-v3 등)에서 GPT-Live 1 + Thursday의 Pass@1과 첫 단어 지연은 얼마인가
2. 다중 봇 위임은 단일 봇 대비 성공률·비용을 얼마나 바꾸나
3. 회고 메모리는 같은 유형의 다음 작업에서 단계 수를 줄이나
4. 로컬 엔드포인트 지원(이슈 #16)이 들어오면 음성 외 데이터를 머신 안에 둘 수 있나
5. 결제 같은 행동의 코드 수준 확인은 "휴리스틱 금지" 원칙과 어떻게 양립하나

## 13. 출처와 조사 범위

기준일은 2026-10-02다. 범위는 저장소 cgoinglove/thursday-agent(커밋 7330f37), OpenAI GPT-Live·가격·computer use 공식 문서, Anthropic computer use 문서, Playwright CLI·MCP·Agent Skills·AI SDK 공식 문서, Codex 소스, arXiv 논문 6편, 제3자 프레임워크 문서 2건, 대안 저장소 3개다. 펀딩·인수 등 시장 신호 자료는 제외했다. arXiv API가 요청 한도를 넘어 WebSearch로 논문을 찾았다. 검증 출처는 38건이다. 이 가운데 S-01~S-12는 같은 저장소의 파일이므로, 독립 출처로 세면 27건이다. 정독한 출처는 21건이고, 저장소 소스는 전부 원문으로 읽었다. `[계산]`은 4건이다. 직접 재현은 하지 않았다. 데모 영상 2편(72초·85초)은 자동 자막으로 확인했고, 기술 수치는 없다. 개정 이력: 2026-10-02 초판.

### 인용 출처 목록

- S-01. thursday-agent README (v0.28.0) — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent)
- S-02. docs/how-it-works.md — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/docs/how-it-works.md)
- S-03. SECURITY.md — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/SECURITY.md)
- S-04. AGENTS.md 및 .claude/rules 영역 지도 — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/AGENTS.md)
- S-05. config.ts — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/config.ts)
- S-06. lib/live/live.server.ts·live.schema.ts — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/lib/live/live.server.ts)
- S-07. features/ai/prompts/live.prompt.ts — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/features/ai/prompts/live.prompt.ts)
- S-08. features/ai/load-tools.ts·tool-name.ts — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/features/ai/load-tools.ts)
- S-09. lib/sandbox.ts·features/workspace/workspace.ts — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/lib/sandbox.ts)
- S-10. skills/browser/SKILL.md — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/skills/browser/SKILL.md)
- S-11. features/ai/chatgpt.ts·thursday.plan.ts — cgoinglove, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/features/ai/chatgpt.ts)
- S-12. package.json·npm 레지스트리 통계·커밋 이력 — cgoinglove·npm, 2026-10-02. [원문](https://github.com/cgoinglove/thursday-agent/blob/7330f37/package.json)
- S-13. Thursday 데모 영상(72초 필름·85초 실제 통화) — cgoinglove, 2026-09. [원문](https://youtu.be/7XmsAtwQGjo)
- S-14. Delegation and tools in GPT-Live — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/guides/live-delegation)
- S-15. Managing GPT-Live sessions — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/guides/live-conversations)
- S-16. Getting started with GPT-Live — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/guides/live)
- S-17. Prompting GPT-Live — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/guides/live-prompting)
- S-18. Voice agents — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/guides/voice-agents)
- S-19. API Pricing — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/pricing)
- S-20. Computer use — OpenAI, 2026-10-02 열람. [원문](https://developers.openai.com/api/docs/guides/tools-computer-use)
- S-21. Computer use tool — Anthropic, 2026-10-02 열람. [원문](https://docs.claude.com/en/docs/agents-and-tools/tool-use/computer-use-tool)
- S-22. playwright-cli README — Microsoft, 2026-09-28. [원문](https://github.com/microsoft/playwright-cli)
- S-23. Model Context Protocol Specification 2025-06-18 — MCP 프로젝트, 2025-06-18. [원문](https://modelcontextprotocol.io/specification/2025-06-18)
- S-24. Agent Skills Specification — agentskills.io, 2026-10-02 열람. [원문](https://agentskills.io/specification)
- S-25. AI SDK Agents overview — Vercel, 2026-10-02 열람. [원문](https://ai-sdk.dev/docs/agents/overview)
- S-26. codex-rs/core/src/context/realtime_delegation.rs — OpenAI, 2026-10-02 열람. [원문](https://github.com/openai/codex/blob/main/codex-rs/core/src/context/realtime_delegation.rs)
- S-27. A Frontend-Backend Architecture for Tool Calls in Full-Duplex Speech Models — Ke Hu 외(NVIDIA), 2026-09-18. [원문](https://arxiv.org/abs/2609.19334)
- S-28. Full-Duplex-Bench-v3 — Guan-Ting Lin 외(NTU·NVIDIA), 2026-04-06. [원문](https://arxiv.org/abs/2604.04847)
- S-29. NemotronLabs VoiceChat — NVIDIA, 2026-10-01. [원문](https://arxiv.org/abs/2609.21967)
- S-30. Speculative Interaction Agents — Coleman Hooper 외(UC Berkeley), 2026-05-14. [원문](https://arxiv.org/abs/2605.13360)
- S-31. A Survey of Full-Duplex Spoken Dialogue Systems — 2026-06. [원문](https://arxiv.org/abs/2606.19453)
- S-32. Building Browser Agents: Architecture, Security, and Practical Solutions — Aram Vardanyan(FillApp), 2025-11-22. [원문](https://arxiv.org/abs/2511.19477)
- S-33. GPT-Live-1 API Tutorial — Khalid Abdelaty(DataCamp), 2026-09-15. [원문](https://www.datacamp.com/tutorial/gpt-live-1-api)
- S-34. OpenAI GPT-Live 서비스 문서 — Pipecat, 2026-10-02 열람. [원문](https://docs.pipecat.ai/api-reference/server/services/s2s/openai-live)
- S-35. OpenAI GPT-Live plugin guide — LiveKit, 2026-10-02 열람. [원문](https://docs.livekit.io/agents/models/realtime/plugins/gpt-live/)
- S-36. openclaw/openclaw README — OpenClaw, 2026-10-02 열람. [원문](https://github.com/openclaw/openclaw)
- S-37. NousResearch/hermes-agent README — Nous Research, 2026-10-02 열람. [원문](https://github.com/NousResearch/hermes-agent)
- S-38. browser-use/browser-use README — Browser Use, 2026-10-02 열람. [원문](https://github.com/browser-use/browser-use)

## 부록

### A. 시간선

| 날짜 | 사건 | 근거 |
|---|---|---|
| 2025-06-18 | MCP 사양 2025-06-18판 | [S-23] |
| 2025-11-22 | 브라우저 에이전트 운영 사례 논문 | [S-32] |
| 2026-04-06 | Full-Duplex-Bench-v3 공개 | [S-28] |
| 2026-09-08 | Thursday 첫 커밋, npm 패키지 생성 | [S-12] |
| 2026-09-15 | GPT-Live-1 API 제3자 튜토리얼 | [S-33] |
| 2026-09-18 | NVIDIA frontend-backend 위임 논문 v2 | [S-27] |
| 2026-09-26 | 통화 시작 입력 보류·자동 종료 25초 측정 | [S-05] |
| 2026-09-30 | 공식 SIWC 시험 후 비채택 | [S-11] |
| 2026-10-01 | 봇 회고 메모리 도입 | [S-05] |
| 2026-10-02 | v0.28.0, 통화 후 메모리 재독 | [S-07][S-12] |

### B. 용어 풀이

- **full duplex(전이중)**: 듣기와 말하기를 동시에 하는 대화 방식 [S-18].
- **위임(delegation)**: 음성 모델이 추론·도구 사용을 백엔드에 넘기는 일. Responses 위임과 클라이언트 위임이 있다 [S-14].
- **Responses 모델**: OpenAI Responses API로 호출하는 텍스트 모델. Thursday 기본값은 gpt-6-luna [S-06].
- **봇 / 방(room) / 스레드**: 백그라운드 텍스트 모델 에이전트 / 한 작업에 참여한 봇들의 대화 공간 / 그 작업 기록 [S-04].
- **코디네이터**: 작업을 받은 봇. 다른 봇에게 일을 나눠 주는 `send_message`를 가진 유일한 자리 [S-04].
- **스킬(Agent Skills)**: `SKILL.md`와 스크립트로 된 작업 요령 묶음. 봇이 작업 전에 읽는다 [S-24].
- **MCP**: 모델 애플리케이션과 외부 도구·데이터를 JSON-RPC 2.0으로 잇는 개방형 프로토콜 [S-23].
- **playwright-cli**: Playwright 브라우저를 명령줄로 다루는 도구. 스냅샷과 ref로 요소를 지정한다 [S-22].
- **스냅샷 / ref**: 페이지의 접근성 구조를 글로 적은 파일 / 그 안의 요소 식별자 [S-22][S-32].
- **headless / headed**: 화면 없이 도는 브라우저 / 사용자 화면에 창이 뜨는 브라우저 [S-10].
- **압축(compaction)**: 긴 작업 기록을 요약으로 바꿔 컨텍스트 윈도우를 비우는 일 [S-05].
- **WebRTC**: 브라우저의 실시간 음성·데이터 전송 표준. GPT-Live 연결에 쓴다 [S-16].
- **프롬프트 인젝션**: 모델이 읽는 콘텐츠에 지시를 숨겨 행동을 가로채는 공격 [S-32].
- **Pass@1**: 한 번 시도에서 과제를 완전히 성공한 비율 [S-28].

### C. 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "Thursday는 말하는 모델과 일하는 봇을 떼어 놓았다 — GPT-Live 위임·백그라운드 봇·playwright-cli로 짠 로컬 음성 에이전트의 구조와 한계". aboutcorelab 기술 리서치, 2026-10-02.
```

<!-- nav-start -->
---

← [이전 2026-09-26](<20260926-AI-기술리서치-meta-muse-spark-agent-r2>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-10-05](<20261005-AI-기술리서치-claude-code-boris-cherny-talk>) →
<!-- nav-end -->
