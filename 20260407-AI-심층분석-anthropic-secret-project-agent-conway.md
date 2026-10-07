# Anthropic의 비밀 프로젝트 Agent Conway — 심층 분석 리포트

> 작성일: 2026-04-07 | 작성: 어바웃코어랩 AI 리서치팀

## 1. Executive Summary (경영진 요약)

> **리포트 목적**: Anthropic이 비밀리에 테스트 중인 상시 가동(Always-On) 자율 에이전트 플랫폼 'Conway'의 기술적 구조, 시장 영향, 경쟁 구도를 분석하여 경영진의 AI 에이전트 전략 수립을 지원한다.

**[SCR 프레이밍]**
- **상황(S)**: AI 에이전트 시장이 '대화형 도구'에서 '자율 운영 플랫폼'으로 패러다임이 전환되고 있다. 2026년 3월 31일 Anthropic의 Claude Code 소스 코드가 npm에 유출되면서 512,000줄의 TypeScript와 44개의 숨겨진 피처 플래그가 공개되었다.
- **문제(C)**: 유출된 소스에서 'Conway'라는 코드명의 상시 가동 자율 에이전트 플랫폼이 발견되었다. 이는 AI가 사용자의 명시적 명령 없이 외부 이벤트에 자율적으로 반응하는 '디지털 트윈'으로 진화하는 신호이며, AI 경쟁 구도가 '모델 성능'에서 '워크플로우 통합/데스크톱 점령'으로 근본적으로 전환되고 있음을 의미한다.
- **해결(R)**: 이 리포트는 Conway의 기술적 아키텍처, KAIROS 데몬 시스템, .cnw.zip 확장 생태계, 경쟁사 비교를 심층 분석하여, 기업이 상시 가동 AI 에이전트 시대에 대비할 수 있는 전략적 방향을 제시한다.

**핵심 포인트 (5가지)**:
1. **Conway는 AI의 패러다임 전환점이다** — 사용자 명령에 반응하는 도구에서, 24시간 외부 이벤트를 자율적으로 감지하고 행동하는 '디지털 트윈'으로의 전환을 의미한다. Anthropic이 이를 내부 테스트 중이라는 사실은 상시 가동 에이전트가 실용화 단계에 진입했음을 보여준다.
2. **KAIROS 데몬 모드가 핵심 기술이다** — Conway의 기술적 기반인 KAIROS는 Tick Loop, SleepTool, 15초 응답성 예산, Append-Only 메모리, autoDream 메모리 통합 등 5가지 핵심 메커니즘으로 구성되며, Claude Code 소스에서 150회 이상 참조될 만큼 Anthropic의 핵심 개발 방향이다.
3. **.cnw.zip 확장 포맷이 플랫폼 전략의 핵심이다** — Conway는 단순 제품이 아닌 '앱 스토어'형 플랫폼으로 설계되었다. .cnw.zip 포맷을 통해 서드파티가 커스텀 도구, UI 탭, 컨텍스트 핸들러를 만들 수 있어, Anthropic은 에이전트 생태계의 플랫폼 오너를 지향한다.
4. **Conway + Cowork 이중 전략으로 기업 데스크톱 점령을 노린다** — Conway(상시 가동 자율 에이전트)와 Cowork(활성 세션 지원 데스크톱 에이전트)의 이중 전략은 기술직과 비기술직(전체 기업 인력의 95%) 모두를 포괄한다. CCO Paul Smith는 Cowork가 Claude Code보다 직장에 더 큰 영향을 미칠 것으로 예측했다.
5. **보안과 자율성의 균형이 성공의 관건이다** — 경쟁 제품 OpenClaw는 초기 4일 내에만 9개의 CVE가 발견되고 현재까지 총 60개 이상의 CVE가 공개되었으며 42,000개+ 인스턴스가 인터넷에 노출되는 등 심각한 보안 문제를 겪었다. Conway는 Anthropic 인프라 내 통제된 클라우드 환경에서 실행되어 보안 우위를 확보하려 한다.

---

## 2. 주요 관심 이슈 (Key Concerns)

### 이슈 1: 소스 코드 유출이 Anthropic의 신뢰도에 미치는 영향
2026년 3월 31일 Claude Code v2.1.88의 59.8MB 소스맵이 npm에 유출된 사건은 단순한 기술적 실수를 넘어 Anthropic의 보안 관리 체계에 의문을 제기한다. 릴리스 팀의 `.npmignore` 설정 누락이라는 기초적 오류로 512,000줄의 소스 코드, 44개의 숨겨진 피처 플래그, 내부 모델 코드명(Fennec=Opus 4.6, Numbat=미출시 모델)까지 노출되었다([Axios](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)). AI 안전성을 핵심 가치로 내세우는 Anthropic에게 이번 사건은 브랜드 리스크가 될 수 있다. 다만 Anthropic은 "고객 데이터나 자격 증명은 포함되지 않았으며, 보안 침해가 아닌 릴리스 패키징 오류"라고 해명했다.

**주시 변곡점**: Anthropic이 이 사건을 계기로 릴리스 프로세스를 강화하는지, 또는 유출된 기능(Conway, KAIROS 등)의 정식 출시 일정을 앞당기는지 여부.

### 이슈 2: 상시 가동 AI 에이전트의 보안/윤리 리스크
Conway가 24시간 자율 운영되면서 Chrome 브라우저를 직접 제어하고 외부 웹훅에 반응하는 구조는 강력하지만, 동시에 새로운 공격 벡터를 만들 수 있다. 경쟁 제품 OpenClaw의 사례(초기 4일 내 9 CVE, 총 60+ CVE, 42,000+ 인터넷 노출 인스턴스)는 상시 가동 에이전트의 보안 위험을 실증한다([TJ Robertson](https://tjrobertson.com/what-is-claude-conway/)). Anthropic은 통제된 클라우드 환경으로 이를 완화하려 하지만, 정식 보안 감사 결과는 아직 미공개 상태이다.

![Claude Conway is Anthropic's always-on AI agent that runs in the background, connects to your tools, and responds to events without a prompt. Here'...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260407/20260407_item_01.webp)
*Claude Conway is Anthropic's always-on AI agent that runs in the background, connects to your tools, and responds to events without a prompt. Here'...*
*출처: [What Is Claude Conway? Anthropic's Always-On AI Agent Explained (2026)](https://tjrobertson.com/what-is-claude-conway/)*


**주시 변곡점**: Conway의 정식 출시 전 보안 감사 결과 공개 여부, 그리고 각국 AI 규제 기관의 상시 가동 에이전트에 대한 규제 움직임.

### 이슈 3: AI 에이전트 플랫폼 생태계 주도권 경쟁
.cnw.zip 확장 포맷은 Anthropic이 에이전트 생태계의 '앱 스토어'를 만들겠다는 의도를 보여준다. 이는 AI 산업에서 '모델 성능 경쟁'을 넘어 '플랫폼 생태계 경쟁'이 시작되었음을 의미한다.

**주시 변곡점**: .cnw.zip 표준의 개방 수준(독점 vs 오픈), 서드파티 개발자 확보 전략, OpenAI/Google의 대응 플랫폼 발표 여부.

---

## 3. 주제 배경 및 현황 (Background & Current State)

### 3-1. 발견 경위: Claude Code 소스 코드 유출 사건

2026년 3월 31일, Anthropic은 실수로 Claude Code의 전체 소스 코드를 공개했다. npm 패키지 `@anthropic-ai/claude-code` v2.1.88에 내부 디버깅용 59.8MB JavaScript 소스맵(.map) 파일이 포함되어 공개 레지스트리에 업로드되었다. 원인은 릴리스 팀이 `.npmignore`에 `*.map`을 추가하지 않거나 `package.json`의 `files` 필드를 올바르게 설정하지 않은 단순한 패키징 오류였다([Axios](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai), [VentureBeat](https://venturebeat.com/technology/claude-codes-source-code-appears-to-have-leaked-heres-what-we-know)).

![The leak provides competitors—from established giants to nimble rivals like Cursor—a literal blueprint for how to build a high-agency, reliable, an...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260407/20260407_item_02.webp)
*The leak provides competitors—from established giants to nimble rivals like Cursor—a literal blueprint for how to build a high-agency, reliable, an...*
*출처: [Claude Code's source code appears to have leaked: here's what we know](https://venturebeat.com/technology/claude-codes-source-code-appears-to-have-leaked-heres-what-we-know)*


유출된 소스 규모는 다음과 같다:
- **512,000줄**의 비난독화(unobfuscated) TypeScript 코드
- 약 **1,900개 파일**
- **44개의 숨겨진 피처 플래그** (20개 이상이 빌드 및 테스트 완료 상태)

### 3-2. 유출에서 드러난 주요 미출시 기능

| 기능 | 설명 | 소스 내 참조 빈도 |
|------|------|-----------------|
| **KAIROS** | 자율 데몬 모드 - 상시 가동 백그라운드 에이전트 | 150회+ |
| **Conway** | 상시 가동 에이전트 플랫폼 (독립 UI, 웹훅, Chrome 통합) | 다수 |
| **autoDream** | 유휴 시간 메모리 통합 시스템 (4단계 프로세스) | 다수 |
| **ULTRAPLAN** | Opus 4.6 기반 원격 계획 시스템 (30분 사고 창) | 다수 |
| **BUDDY** | 다마고치 스타일 AI 펫 컴패니언 (18종, 샤이니 변형) | 다수 |

내부 모델 코드명도 노출되었다: Tengu(Claude Code 프로젝트), Capybara(새 모델 패밀리), Fennec(Opus 4.6), Numbat(미출시 모델). 또한 Anthropic 직원이 공개 리포지토리에서 활동 시 Co-Authored-By 표기를 제거하고 Opus 4.7, Sonnet 4.8 같은 미출시 모델 언급을 차단하는 'Undercover 모드'도 발견되었다([ClaudeFast](https://claudefa.st/blog/guide/mechanics/claude-code-source-leak)).

![Banner](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260407/20260407_item_03.webp)
*Banner*
*출처: [Claude Code Source Leak: Everything Found (2026)](https://claudefa.st/blog/guide/mechanics/claude-code-source-leak)*


### 3-3. 타임라인

| 날짜 | 이벤트 |
|------|--------|
| 2026-03-31 | Claude Code v2.1.88 npm 패키지에 소스맵 실수 포함, 유출 |
| 2026-03-31 | Anthropic 대변인 "릴리스 패키징 오류, 보안 침해 아님" 확인 |
| 2026-04-01 | TestingCatalog, Conway 에이전트 최초 보도 |
| 2026-04-03 | Dataconomy, TechBriefly 등 주요 미디어 상세 분석 보도 |
| 2026-04-07 | 현재 - Conway 아직 사전 출시 테스트 단계 |

---

## 4. 심층 분석 (Deep Analysis)

### 4-1. 기술적 분석

#### Conway 플랫폼 아키텍처

Conway는 표준 채팅 인터페이스와 완전히 분리된 독립 에이전트 환경이다. Claude 인터페이스 내 전용 사이드바 옵션으로 나타나며, 'Conway instance'라는 별도의 웹 기반 환경을 제공한다([TestingCatalog](https://www.testingcatalog.com/exclusive-anthropic-tests-its-own-always-on-conway-agent/)).

**인터페이스 3영역 구조:**
1. **Search** — 실험적 핫키를 통한 신속 접근
2. **Chat** — 기본 대화 인터페이스
3. **System** — 설정 및 구성 제어 (Claude Code 실행, Chrome 상호작용, 외부 서비스 연결, 알림 전송)

**핵심 기술 역량:**
- **Claude Code 네이티브 실행**: 코드 작성, 실행, 디버깅을 에이전트 환경 내에서 직접 수행
- **외부 웹훅 지원**: 공개 URL을 통해 외부 서비스가 Conway 인스턴스를 자동 호출. 서비스별 토글로 트리거 제어
- **Chrome 브라우저 심층 통합**: 웹 브라우징, 정보 수집, 웹 기반 작업을 자체적으로 수행
- **알림 시스템**: 작업 완료, 중요 이벤트 감지 시 사용자에게 자동 알림
- **Connectors and Tools**: 연결된 클라이언트와 노출된 도구를 표시하며, 개별 서비스 트리거에 대한 토글 제공

#### KAIROS: 자율 데몬 모드의 핵심 아키텍처

KAIROS(고대 그리스어로 '적절한 때')는 Conway의 기술적 기반이 되는 자율 데몬 모드이다. Claude Code를 요청-응답(request-response) 도구에서 상시 가동 백그라운드 프로세스로 전환한다([CodePointer](https://codepointer.substack.com/p/claude-code-architecture-of-kairos)).

**5가지 핵심 메커니즘:**

**1) Tick Loop (프로액티브 엔진)**
메시지 큐가 비어 있을 때 `<tick>` 메시지를 자동 주입한다. `setTimeout(0)`으로 이벤트 루프에 양보한 후 틱을 발생시켜, 사용자 입력이 자율 턴을 선점할 수 있도록 설계했다. 시스템 프롬프트는 다음과 같다:

> "You are running autonomously. You will receive `<tick>` prompts that keep you alive between turns — just treat them as 'you're awake, what now?'"

**2) SleepTool (에너지 효율성)**
유휴 상태에서 API 호출 낭비를 방지한다. 프롬프트 캐시가 5분 무활동 후 만료되므로, 모델이 직접 수면 시간을 결정하도록 위임하여 비용과 응답성의 균형을 맞춘다.

**3) 15초 응답성 예산**
셸 명령이 15초 이상 실행되면 자동으로 백그라운드 작업으로 이동한다(`ASSISTANT_BLOCKING_BUDGET_MS = 15,000`). `.unref()`로 타이머가 프로세스를 유지하지 않도록 처리하여, 사용자 경험을 방해하지 않는다.

**4) Append-Only 메모리 시스템**
일반 세션과 달리 `MEMORY.md`를 반복 작성하지 않는다. 일일 로그를 `logs/YYYY/MM/YYYY-MM-DD.md` 형식으로 append-only 기록하고, `/dream` 명령이 매일 밤 로그를 처리해 주제별 파일과 `MEMORY.md` 인덱스를 생성한다.

**5) autoDream (메모리 통합)**
유휴 시간에 forked 서브에이전트로 실행되는 메모리 통합 시스템이다. 3가지 트리거(24시간 이상 경과, 5개 이상 세션 완료, consolidation lock)에 의해 활성화되며, 4단계로 실행된다:
- **Orient**: 현재 상태 파악
- **Gather Recent Signal**: 최근 신호 수집
- **Consolidate**: 관찰 병합, 모순 제거, 모호한 인사이트를 절대적 사실로 변환
- **Prune/Index**: MEMORY.md를 25KB 이하로 유지하면서 인덱싱

autoDream 에이전트에는 읽기 전용 bash 접근 권한이 제공된다.

#### .cnw.zip 확장 생태계

Conway는 `.cnw.zip`이라는 새로운 확장 패키지 포맷을 도입한다([TechBriefly](https://techbriefly.com/2026/04/03/anthropic-explores-extension-based-agent-system-with-conway/)). 이를 통해 개발자는 다음을 만들어 설치할 수 있다:
- **커스텀 도구**: Conway의 기능을 확장하는 새로운 도구
- **UI 탭**: 인터페이스에 새로운 탭 추가
- **컨텍스트 핸들러**: 에이전트의 컨텍스트 처리 방식을 커스터마이징

이는 앱 스토어와 유사한 생태계 확장 전략이며, Anthropic이 Conway를 단순 제품이 아닌 '플랫폼'으로 포지셔닝하고 있음을 보여준다. Conway 자체를 관리하기 위한 커스텀 제어 표면도 .cnw.zip으로 만들 수 있어, 플랫폼의 확장성은 매우 높다.

### 4-2. 시장/비즈니스 분석

#### Conway + Cowork 이중 전략

Anthropic은 에이전트 시장을 두 가지 축으로 공략한다([TJ Robertson](https://tjrobertson.com/what-is-claude-conway/)):

| 구분 | Conway | Cowork |
|------|--------|--------|
| **작동 방식** | 상시 가동, 세션 간 지속 | 활성 세션 중에만 지원 |
| **타겟 사용자** | 자동화가 필요한 전문 사용자 | 비기술직 (전체 인력의 약 95%) |
| **트리거** | 외부 웹훅, 이벤트 기반 자동 호출 | 사용자 직접 호출 |
| **핵심 가치** | 24시간 자율 모니터링 및 실행 | 실시간 업무 지원 |
| **성장성** | 테스트 단계 | 초기 성장률이 Claude Code 초과 |

CCO Paul Smith는 Cowork가 "Claude Code보다 직장에 더 큰 영향을 미칠 것"으로 예측했다. Cowork는 비기술직 95%를 타겟으로 하며, 출시 초기 사용자 성장률이 이미 Claude Code를 넘어섰다([36kr](https://eu.36kr.com/en/p/3749600504660739)).

#### 경쟁 구도: Conway vs OpenClaw

| 측면 | Conway | OpenClaw |
|------|--------|----------|
| **호스팅** | 클라우드 기반 (Anthropic 인프라) | 자체 호스팅 |
| **설정 난이도** | 사이드바 토글 | 명령줄 설정 필요 |
| **보안** | 통제된 환경 | 초기 4일 내 9 CVE, 총 60+ CVE, 135,000+ 인스턴스 노출 |
| **커뮤니티** | 사전 출시 단계 | 346,000+ GitHub 스타 |
| **확장성** | .cnw.zip 독자 표준 | 오픈소스 에코시스템 |

Conway의 가장 큰 차별점은 Anthropic의 통제된 클라우드 환경에서 실행된다는 점이다. OpenClaw는 전체 시스템 접근권을 가지고 자체 호스팅으로 운영되어, 보안 취약점이 발견되면 사용자 시스템 전체가 위험에 노출된다.

### 4-3. 활용 사례 및 실무 적용

Conway가 정식 출시되면 다음과 같은 실무 활용이 가능하다([Toolmesh](https://www.toolmesh.ai/news/anthropic-tests-always-on-conway-autonomous-ai-agent)):

- **금융 보고서 24시간 모니터링**: 시장 데이터 변동, 실적 발표 등을 실시간 감지하고 요약 보고서 자동 생성
- **일정 조정 자동화**: 캘린더 변경, 미팅 요청 등 외부 이벤트에 자율적으로 대응
- **연구 브리프 자동 작성**: 관심 분야의 새로운 논문, 뉴스를 감지하고 브리핑 자료 작성
- **코드 리뷰 및 CI/CD 감시**: GitHub 웹훅을 통해 PR 이벤트를 감지하고 자동으로 코드 리뷰 수행
- **고객 문의 1차 대응**: 웹훅으로 고객 문의를 감지하고 초기 분류 및 응답 초안 작성

이러한 활용 시나리오에서 Conway는 전통적 AI 모델과 달리 사용자의 명시적 지시 없이 외부 이벤트에 자율적으로 반응하는 '사이버 도플갱어'로 기능한다.

---

## 5. 전략적 인사이트 (Strategic Insights)

### AI 경쟁의 새로운 축: '데스크톱 점령'

Conway + Cowork 이중 전략은 AI 산업의 경쟁 구도가 근본적으로 변화하고 있음을 보여준다. 기존의 '모델 파라미터 크기', '벤치마크 점수' 중심 경쟁에서, '누가 인간의 디지털 생활에 더 깊이 자율적으로 통합되는가'의 경쟁으로 전환되고 있다([36kr](https://eu.36kr.com/en/p/3749600504660739)).

Anthropic은 이 전환을 다음과 같이 접근한다:
- **Claude Code**: 개발자 (기술직 5%)
- **Cowork**: 비기술직 (95%)
- **Conway**: 상시 가동 자율 에이전트 (전체 인력의 자동화)

### 시기별 전망

**단기 (3~6개월)**:
- Conway 정식 출시 가능성 (테스트 단계에서 베타로 전환)
- .cnw.zip 확장 포맷의 개발자 프리뷰 공개 예상
- KAIROS 데몬 모드의 Claude Code 통합 (BUDDY 펫 컴패니언은 2026년 5월 출시 예고)
- 경쟁사(OpenAI, Google)의 유사 상시 가동 에이전트 발표 예상

**중기 (1~2년)**:
- .cnw.zip 생태계 확장에 따른 서드파티 확장 마켓플레이스 형성
- 기업용 Conway 에디션 출시 (보안 강화, 관리 콘솔, 감사 로그)
- 상시 가동 에이전트에 대한 각국 규제 프레임워크 구체화

**장기 (3년+)**:
- 에이전트 플랫폼이 새로운 '운영체제'로 자리매김
- 멀티 에이전트 오케스트레이션이 표준 업무 방식으로 정착
- 인간-에이전트 협업 모델의 근본적 재정의

### 경영진이 주목해야 할 시그널

1. **Conway 정식 출시 발표** — 에이전트 전략 재검토 트리거
2. **.cnw.zip 개발자 문서 공개** — 에이전트 확장 개발 역량 확보 시점
3. **OpenAI/Google의 유사 플랫폼 발표** — 시장 경쟁 강도 판단 기준
4. **상시 가동 에이전트 보안 사고 발생** — 도입 시점 조정 필요

---

## 6. 리스크 및 고려사항 (Risks & Considerations)

### 기술적 리스크

| 리스크 | 영향도 | 발생 가능성 | 대응 방안 |
|--------|--------|------------|----------|
| **API 호출 비용 폭증** | 높음 | 높음 | KAIROS의 SleepTool과 15초 예산이 완화하지만, 상시 가동 시 비용 예측이 어려움. 사용량 모니터링 및 상한선 설정 필요 |
| **환각(Hallucination)에 의한 자율 행동** | 매우 높음 | 중간 | 중요 작업에 대한 인간 승인 프로세스 필수. ULTRAPLAN의 실시간 승인/거부 메커니즘 활용 |
| **메모리 통합 오류** | 중간 | 중간 | autoDream의 '모호한 인사이트를 절대적 사실로 변환' 과정에서 오류 가능성. 정기 메모리 감사 필요 |

### 보안 리스크

| 리스크 | 영향도 | 발생 가능성 | 대응 방안 |
|--------|--------|------------|----------|
| **웹훅 기반 공격 벡터** | 높음 | 중간 | Conway의 공개 URL 웹훅이 악용될 가능성. 인증 토큰, IP 화이트리스팅, 속도 제한 필요 |
| **Chrome 통합을 통한 데이터 유출** | 매우 높음 | 낮음 | 브라우저 접근 범위 제한, 민감 사이트 블랙리스트 설정 |
| **OpenClaw형 보안 사고** | 높음 | 중간 | Anthropic의 클라우드 기반 통제 환경이 완화하지만, 정식 보안 감사 결과 확인 필요 |

### 규제/법률 리스크
- **데이터 보호 규정 충돌**: GDPR, 한국 개인정보보호법 등과 상시 가동 AI의 데이터 처리 범위가 충돌할 가능성. 대응: 데이터 처리 범위를 사전에 명확히 정의하고 법률 검토 필수.
- **AI 자율 행동에 대한 책임 소재**: 에이전트가 자율적으로 수행한 행동에 대한 법적 책임이 불명확. 대응: 중요 행동에 대한 인간 승인 단계 유지.

### 시장 리스크
- **기술 표준 경쟁**: .cnw.zip이 독점 표준이 되면 락인(lock-in) 리스크 발생. 대응: MCP(Model Context Protocol) 등 오픈 표준과의 호환성 확인.
- **경쟁사 빠른 추격**: OpenAI, Google이 유사 플랫폼을 빠르게 출시할 경우 Conway의 선점 효과가 감소. 대응: 특정 플랫폼에 종속되지 않는 멀티 에이전트 전략 수립.

---

## 7. 결론 및 권고사항 (Conclusion & Recommendations)

**핵심 메시지 3줄 압축:**
1. Conway는 AI를 '도구'에서 '24시간 자율 운영 디지털 트윈'으로 전환하는 패러다임 변화의 신호이며, Anthropic이 이를 실제로 개발하고 테스트 중이라는 것은 상시 가동 에이전트 시대가 임박했음을 의미한다.
2. KAIROS 데몬 모드, .cnw.zip 확장 생태계, Conway + Cowork 이중 전략은 Anthropic이 '에이전트 플랫폼 오너'를 지향하고 있으며, AI 경쟁이 '모델 성능'에서 '데스크톱 점령'으로 전환되고 있음을 보여준다.
3. 기업은 상시 가동 에이전트 시대에 대비하여 워크플로우 문서화, 보안 프레임워크 수립, 멀티 에이전트 전략 검토를 즉시 시작해야 한다.

**경영진 권고 액션 아이템:**

| 우선순위 | 액션 | 기한 |
|---------|------|------|
| 1 | Conway 정식 출시 모니터링 체계 구축 및 베타 참여 신청 준비 | 2주 내 |
| 2 | 사내 업무 프로세스 중 에이전트 자동화 가능 영역 식별 및 우선순위화 | 1개월 내 |
| 3 | 상시 가동 에이전트 도입 시 보안/규제 리스크 사전 평가 (법무팀 협의) | 1개월 내 |
| 4 | .cnw.zip 확장 개발 역량 확보를 위한 기술 스터디 그룹 구성 | 2개월 내 |
| 5 | 멀티 에이전트 아키텍처 POC (Conway, OpenClaw, 자체 개발 에이전트 비교) | 3개월 내 |

**향후 모니터링 포인트:**
- Anthropic의 Conway 공식 발표 및 출시 일정
- .cnw.zip 개발자 문서 및 SDK 공개
- KAIROS, autoDream 기능의 Claude Code 정식 통합
- OpenAI, Google의 경쟁 플랫폼 발표
- 상시 가동 에이전트 관련 보안 사고 및 규제 동향

### 행동 요청 (CTA)
- **의사결정 필요 사항**: Conway 베타 출시 시 얼리 어답터 참여 여부 결정 (판단 기준: 보안 감사 결과 공개 + 기업용 관리 기능 제공 여부)
- **다음 단계**: 에이전트 자동화 대상 업무 프로세스 매핑 | 책임자: AI 전략팀 | 일정: 2026년 5월 말
- **후속 보고 시점**: Conway 정식 발표 후 1주 내, 또는 2026년 5월 1일 (중 빠른 시점)

---

## 출처

1. [TestingCatalog - Exclusive: Anthropic tests its own always-on Conway agent](https://www.testingcatalog.com/exclusive-anthropic-tests-its-own-always-on-conway-agent/)
2. [Axios - Anthropic leaked its own Claude source code](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)
3. [VentureBeat - Claude Code's source code appears to have leaked](https://venturebeat.com/technology/claude-codes-source-code-appears-to-have-leaked-heres-what-we-know)
4. [CodePointer - Architecture of KAIROS, the Unreleased Always-on Background Agent](https://codepointer.substack.com/p/claude-code-architecture-of-kairos)
5. [ClaudeFast - Claude Code Source Leak: Everything Found (2026)](https://claudefa.st/blog/guide/mechanics/claude-code-source-leak)
6. [TJ Robertson - What Is Claude Conway? Anthropic's Always-On AI Agent Explained (2026)](https://tjrobertson.com/what-is-claude-conway/)
7. [TechBriefly - Anthropic explores extension based agent system with Conway](https://techbriefly.com/2026/04/03/anthropic-explores-extension-based-agent-system-with-conway/)
8. [Toolmesh - Anthropic Tests 'Always-On' Conway: Autonomous AI Agent](https://www.toolmesh.ai/news/anthropic-tests-always-on-conway-autonomous-ai-agent)
9. [Dataconomy - Anthropic Tests Conway As A Persistent Agent Platform For Claude](https://dataconomy.com/2026/04/03/anthropic-tests-conway-platform-for-continuous-claude/)
10. [36kr - Anthropic's Overnight Shocking Upgrade: Claude Goes 'Permanent Online'](https://eu.36kr.com/en/p/3749600504660739)
11. [AI매터스 - 대화형 아닌 24시간 스스로 일하는 AI... 앤트로픽, 자율 에이전트 '콘웨이' 비밀 테스트 중](https://aimatters.co.kr/news-report/ai-news/39750/)
12. [Layer5 - The Claude Code Source Leak: 512,000 Lines](https://layer5.io/blog/engineering/the-claude-code-source-leak-512000-lines-a-missing-npmignore-and-the-fastest-growing-repo-in-github-history/)

<!-- nav-start -->
---

← [이전 2026-04-06](<20260406-AI-심층분석-안드레-카파시andrej-karpathy-지식관리법>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-04-08](<20260408-AI-심층분석-agent-framework-harness-engineering-차별화>) →
<!-- nav-end -->
