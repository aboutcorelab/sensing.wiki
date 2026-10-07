# Microsoft Scout & MXC — OpenClaw 에이전트와 정책 기반 보안 실행 계층 (Build 2026)

*📅 2026-06-08*

---

## 1. Executive Summary — Microsoft가 에이전트 보안을 OS 계층으로 끌어내렸다

**MXC는 에이전트 격리를 앱이 아니라 OS가 강제하는 계층으로 옮겼다.**

이 리포트가 답하는 질문은 하나다. Microsoft가 Build 2026(2026-06-02)에서 내놓은 Scout와 MXC는 정확히 무엇이고, 둘은 어떻게 맞물리며, 기존 격리 방식과 무엇이 다른가. Scout는 OpenClaw 기반의 상시 구동(always-on) 에이전트이고, MXC(Microsoft Execution Containers)는 그런 에이전트를 정책으로 가두는 실행 계층이다 [S-04][S-01].

**상황**: Microsoft가 OpenClaw 기반 상시 에이전트 Scout와 그 격리 계층 MXC를 Build 2026에서 동시에 preview로 공개했다 [S-04][S-01].
**판단**: 에이전트 보안의 경계를 애플리케이션에서 운영체제 강제 정책으로 옮긴 설계로, 엔터프라이즈 도입 검토의 기준점이 바뀐다 [S-01][S-08].
**액션**: MXC 정책 스키마(github.com/microsoft/mxc)를 직접 읽고 자사 에이전트의 filesystem·network·UI 접근 선언을 시범 작성하라 [S-03].
**신뢰도**: 높음 — 1차 출처 6개(Microsoft 공식 Windows Developer Blog·Microsoft 365 Blog·commandline.microsoft.com·github.com/microsoft/mxc), peer-reviewed 0개, 재현 코드 공개 1개(MXC SDK, MIT).

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| MXC SDK 공개 스키마 버전 | 0.6.0-alpha | 신규(Build 2026 공개) | 4 | 2026-06, [S-03] |
| 지원 격리 백엔드 수 | 11종(3 OS 합산) | 신규 | 4 | 2026-06, [S-03] |
| MXC 컨테이너 시작 지연(2차 출처 기준) | single-digit ms | 측정 표준 없음 | 4 | 2026-06-03(비공식), [S-07] |
| Scout 제공 단계 | private preview | 신규(Frontier 한정) | 5 | 2026-06-02, [S-04] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| 사내 ClawPilot 사용자 | 수천 명 규모 | [S-05] |
| MXC 채택 파트너 | GitHub Copilot CLI·NVIDIA OpenShell·Hermes·OpenClaw | [S-01][S-02] |

### Top Findings

- MXC는 개발자가 제약을 선언하면 Windows가 런타임에 일관 강제하는 cross-platform policy-driven execution layer다 [S-01].
- 정책은 선언형 JSON(filesystem·network·UI), 제어는 TypeScript SDK(`@microsoft/mxc-sdk`)이며 MIT로 공개됐다 [S-03].
- 격리는 단일 방식이 아니라 process·session·micro-VM·WSL container로 조합 가능한 스펙트럼(composable sandbox)이다 [S-01][S-03].
- Scout는 OpenClaw 기반 always-on Autopilot agent로, 모든 에이전트가 고유 Entra identity로 동작한다 [S-04].
- OpenClaw가 node·gateway를 MXC로 contained 실행하며, Agent 365가 Windows 로컬 에이전트를 관리한다 [S-01][S-02].

### Key Insights

- **[연구]** untrusted 컨테이너 + 외부 신뢰 평면(identity/token/policy) 모델의 침해 내성은 아직 측정 표준이 없는 미해결 문제다.
- **[엔지니어링]** 격리 선택을 코드가 아니라 JSON 정책으로 분리하면 Windows·Linux·macOS의 단일 정책 스택으로 수렴한다.
- **[조직]** Scout 도입은 Frontier 등록·Intune 정책·Copilot 라이선스를 전제로 하므로 보안팀과 라이선스 예산을 먼저 정렬해야 한다.

---

## 2. Background & Context — 에이전트가 untrusted 코드가 되면서 격리가 OS 문제가 됐다

이 섹션이 답하는 질문은 "왜 지금 OS가 에이전트 격리를 떠맡는가"다.

### 2-1. 정의와 범위

**MXC는 untrusted 코드를 가두는 OS 강제 정책 계층이다.**

MXC(Microsoft Execution Containers)는 model output·plugin·tool 같은 untrusted 코드를 Windows·Linux·macOS에서 실행하기 위한 sandboxed code execution system이다 [S-03]. 개발자나 IT 관리자가 에이전트가 무엇에 접근 가능한지(파일·네트워크 등) 선언하면, 봉쇄 경계가 런타임에 강제된다 [S-01].

Scout는 별개 계층의 제품이다. Microsoft는 Scout를 "Autopilots" 카테고리, 즉 자율적으로 동작하며 고유 identity로 사용자를 대행하는 always-on 에이전트로 규정한다 [S-04]. Scout가 "무엇을 하는가"라면, MXC는 "그것을 어디까지 허용하는가"를 맡는다.

OpenClaw는 둘을 잇는 오픈소스 기반이다. Scout는 OpenClaw 기술로 구동되고 [S-04], OpenClaw는 node·gateway를 MXC로 contained 실행한다 [S-01]. 즉 Scout(에이전트) → OpenClaw(런타임) → MXC(격리)의 적층 구조다.

### 2-2. 등장 배경과 시간선

**상시 에이전트는 영속 자격증명을 쥔 untrusted 코드라는 점이 문제를 만들었다.**

상시 구동 에이전트는 사용자를 대신해 파일·네트워크·UI에 접근하면서 영속 credential을 보유한다. 그래서 Microsoft 보안팀은 OpenClaw를 영속 자격증명을 가진 untrusted 코드 실행으로 취급하는 가이드를 냈다 [S-05]. 컨테이너 자체를 신뢰하지 않고, identity·token·policy를 컨테이너 외부에 두는 zero-trust runtime이 그 귀결이다 [S-05].

시간선은 짧고 가파르다. 2026년 3월 Omar Shahine가 OpenClaw 스타일 상시 에이전트를 M365에 들이는 mandate를 받았고, 개인 비서 Lobster는 8주 만에 에이전트 3개에서 9개로 늘었다 [S-05]. 봄에 ClawPilot 데스크톱 변형이 사내 수천 명에게 퍼졌고 [S-05], Build 2026(2026-06-02)에서 Scout와 MXC가 동시에 preview로 공개됐다 [S-04][S-01].

**왜 진짜 중요한가**: 에이전트가 untrusted 코드라는 전제를 받아들이면 격리는 앱의 선택이 아니라 플랫폼의 책임이 된다. MXC는 그 책임을 OS로 명시적으로 옮긴 첫 대규모 시도다 [S-01].

다음 섹션은 그 OS 계층이 실제로 어떻게 작동하는지를 분해한다.

---

## 3. Technical Deep Dive [정성-기반] — 정책을 선언하면 OS가 격리를 조립한다

이 섹션이 답하는 질문은 "MXC와 Scout는 내부적으로 어떻게 동작하는가"다. 본 주제는 공개된 정량 벤치마크 표준이 없어 정성-기반으로 분석하되, 특징·설명·차이점 3축 깊이는 유지한다.

### 3-1. MXC는 정책 선언과 격리 백엔드를 분리한다

**MXC의 핵심은 선언형 정책과 격리 구현의 분리다.**

구성요소를 분해하면 세 층이다. 첫째, 선언형 정책. README는 정책을 세 유형으로 나눈다 — Filesystem(read-only·read-write 경로 목록), Network(proxy 지원·outbound allow/block·host filter), UI(clipboard·display·GUI 접근 제어) [S-03]. 둘째, control surface. 개발자는 `@microsoft/mxc-sdk` TypeScript SDK로 정책을 구성에 매핑한다 [S-03]. 셋째, 격리 백엔드. 같은 정책 모델·SDK가 워크로드와 봉쇄 요건에 따라 서로 다른 격리 구성으로 매핑된다 [S-01].

동작 흐름은 state-aware lifecycle로 진행된다 — provision → start → exec → stop → deprovision [S-03]. 정책 선언 예시는 다음과 같다(SDK README 발췌, 30줄 이내) [S-03].

```typescript
const config = createConfigFromPolicy({
  version: '0.6.0-alpha',
  filesystem: {
    readonlyPaths:  tools.readonlyPaths,
    readwritePaths: temp.readwritePaths,
  },
  network: { allowOutbound: false },
  timeoutMs: 30_000,
});
```

아키텍처를 다이어그램으로 보면 정책이 위에서 들어와 control surface를 거쳐 OS가 격리 백엔드를 고르는 구조다.

```
 Developer / IT Admin
        │  declares
        ▼
┌──────────────────────────────────────┐
│ MXC Policy (JSON)                     │
│  filesystem · network · UI            │  ← 선언형, 무엇을 제약할지
└───────────────┬──────────────────────┘
                │  @microsoft/mxc-sdk (control surface)
                ▼
┌──────────────────────────────────────┐
│ MXC runtime (OS enforces)             │  ← composable sandbox
│  lifecycle: provision→start→exec→stop │
└───────┬───────────────┬───────────────┘
        │ maps to        │
   ┌────▼────┐      ┌────▼─────┐
   │ Process │      │ Session  │   … MicroVM / WSLC / Windows Sandbox
   │Container│      │Isolation │       / Hyperlight / IsolationSession
   └────┬────┘      └────┬─────┘
        │                │ bound to
        └──────► Entra / local identity (모든 활동 귀속)
```

세션 격리는 에이전트 실행을 사용자의 desktop·clipboard·UI·input device·active session과 분리해 UI spoofing·input injection·cross-session leakage를 완화한다 [S-01]. 그리고 distinct user account(local ID 또는 Entra cloud identity)에 컨테이너의 모든 활동을 귀속시켜 human과 agent를 구분한다 [S-01].

**왜 진짜 중요한가**: 정책 선언과 격리 구현을 분리하면 개발자는 저수준 격리를 직접 다루지 않아도 된다 [S-01]. 이것은 "어떻게 가둘까"를 OS에 위임하고 "무엇을 허용할까"만 개발자가 책임지는 분업이다.

- **[엔지니어링]** filesystem·network·UI 정책을 JSON으로 외부화하면 동일 정책이 여러 격리 백엔드로 재타깃된다 [S-03].
- **[연구]** 같은 정책이 process와 micro-VM에 매핑될 때 보장되는 격리 등가성을 어떻게 검증할지는 열린 문제다 [S-01].

### 3-2. 격리 semantics는 단일 컨테이너가 아니라 스펙트럼이다

**MXC는 하나의 격리가 아니라 조합 가능한 격리 스펙트럼이다.**

분류 체계(taxonomy)는 격리 강도와 비용의 trade-off 축을 따라 펼쳐진다. README가 명시한 백엔드는 OS별로 다음과 같다 [S-03].

| 플랫폼 | 기본 백엔드 | 추가 백엔드 |
|--------|------------|------------|
| Windows | ProcessContainer | Windows Sandbox · WSLC · MicroVM · Hyperlight · IsolationSession |
| Linux | Bubblewrap | LXC · MicroVM · Hyperlight |
| macOS | Seatbelt | (기본 단일) |

스펙트럼의 양 끝은 명확하다. Process isolation은 사용자 환경 내의 빠르고 경량인 봉쇄로, 모델 생성 코드를 전용 프로세스 경계에서 돌려 정책 밖 파일·네트워크 도메인 접근을 막는다 [S-01]. 반대편 micro-VM은 hypervisor 기반 hardware-backed 격리로 로드맵에 올라 있다 [S-01]. 그 사이에 session isolation과 WSL Linux container가 놓인다 [S-01].

이 스펙트럼은 intent·risk에 따라 동적으로 조합된다. 같은 정책 모델과 SDK가 워크로드·봉쇄 요건에 따라 다른 격리 구성으로 매핑되기 때문이다 [S-01]. 낮은 위험의 코드 실행은 process container로 충분하고, 데스크톱 분리가 필요하면 session으로, 강한 격리가 필요하면 micro-VM으로 올린다.

- **[조직]** 위험 등급별로 격리 강도를 정책에 묶으면, 도입 조직은 에이전트마다 격리 수준을 SLA처럼 지정할 수 있다 [S-01].

### 3-3. Scout는 OpenClaw 위에서 거버넌스를 외부화한다

**Scout의 보안 모델은 컨테이너를 믿지 않고 identity를 컨테이너 밖에 둔다.**

Scout는 OpenClaw 기술로 구동되며 WorkIQ와 결합한다 [S-04][S-06]. 사용자는 Teams에서 상호작용하고 데스크톱 앱으로 브라우저·로컬 리소스·MCP(Model Context Protocol) 서버까지 확장한다 [S-04]. 기능 측면에서 Scout는 시간대를 가로질러 미팅을 스케줄·조정하고, 준비 자료를 생성하며, 마감을 식별해 캘린더를 자동으로 블록하고, stalled decision 같은 리스크를 플래그한다 [S-04].

보안 측면의 특징은 zero-trust runtime이다. 모든 tool call·model request·network hop이 매개되고, 에이전트 컨테이너는 untrusted로 취급되며, identity·token·policy는 컨테이너 외부에 둔다 [S-05]. 모든 에이전트는 공유 익명 서비스 계정이 아니라 고유 governed Entra identity로 동작하고, credential은 태스크 범위로 제한되며 로그·진단에서 redaction된다 [S-04]. 메모리는 감쇠형으로, 쓰이지 않으면 사라지고 자주 쓰이면 관련성이 커진다 [S-05].

구현·도입 고려사항을 표로 정리하면 다음과 같다.

| 항목 | 내용 | 출처 |
|------|------|------|
| 라이선스(MXC) | MIT, github.com/microsoft/mxc, schema 0.6.0-alpha | [S-03] |
| 지원 플랫폼(MXC) | Windows 11 24H2+, Linux x64/ARM64, macOS ARM64/x64 | [S-03] |
| Scout 접근 요건 | Frontier enrollment + Intune 정책 + opt-in attestation + GitHub Copilot license | [S-04] |
| Scout identity | 고유 governed Entra identity(공유 서비스 계정 아님) | [S-04] |
| Agent 365 통합 | Defender·Entra·Intune·Purview 런타임 보호(일부 7월 preview) | [S-01][S-02] |

**왜 진짜 중요한가**: Scout의 신뢰 경계는 컨테이너가 아니라 컨테이너 밖의 제어 평면이다 [S-05]. 격리(MXC)와 거버넌스(Agent 365·Entra)를 분리해 쌓는 이 구조가 "에이전트는 untrusted, 통제는 외부"라는 일관된 원칙을 만든다.

다음 섹션은 이 격리 모델이 기존 컨테이너·VM·OS 원시 격리와 무엇이 어떻게 다른지 비교한다.

---

## 4. Benchmarks & Evaluation — 정량 표준은 없고, 차이는 격리 모델에 있다

이 섹션이 답하는 질문은 "MXC는 기존 격리와 무엇이 다른가"다. 공개된 SOTA 벤치마크 표준이 없으므로(정성-기반) 평가는 격리 모델 차이 중심으로 수행한다.

### 4-1. 정량 벤치마크 표준은 부재하다

**MXC에는 비교 가능한 공개 성능 벤치마크 표준이 아직 없다.**

Microsoft 1차 자료(S-01·S-03)는 throughput·overhead·격리 강도의 정량 지표를 제시하지 않는다 [S-01][S-03]. 유일하게 인용 가능한 수치는 2차 출처의 single-digit ms near-native 시작 지연이며, 이는 단일 비공식 출처 기준이라 보조로만 둔다 [S-07]. 따라서 평가 축은 측정값이 아니라 격리 모델의 구조적 차이다(아래 4-2). 정량 표준 부재 자체는 §6의 1순위 한계로 다룬다.

### 4-2. 비교 매트릭스 — 격리 접근별 차이

**MXC는 컨테이너의 공유 커널과 VM의 무거움 사이를 정책으로 메운다.**

비교 대상은 시장 경쟁사가 아니라 격리 기술 접근이다. 핵심 축 5개(커널 경계·시작 비용·정책 모델·identity 귀속·대상 워크로드)로 점수화한다.

| 접근 | 커널 경계 | 시작 비용 | 정책 모델 | identity 귀속 | 대상 워크로드 | 출처 |
|------|----------|----------|----------|--------------|--------------|------|
| MXC (process/session) | OS 강제 봉쇄, process/session 경계 | 경량(2차 기준 single-digit ms) | 선언형 JSON, OS가 런타임 강제 | Entra/local identity에 활동 귀속 | 에이전트(untrusted 코드) 전용 | [S-01][S-03][S-07] |
| MXC (micro-VM, 로드맵) | hypervisor hardware-backed | VM급(미공개) | 동일 JSON 정책 재사용 | 동일 | 고위험 에이전트 | [S-01] |
| 전통 컨테이너(Docker/K8s) | 호스트 커널 공유 | 컨테이너 시작 | 이미지·런타임 설정 중심 | 컨테이너 단위, agent별 귀속 약함 | 일반 서비스·배포 | [S-07] |
| Linux 원시 격리(seccomp/AppArmor/SELinux/Bubblewrap/namespace) | 커널 기능 조합 | 경량 | OS별 분리된 정책 스택 | 프로세스 자격 기반 | 범용 sandboxing | [S-07] |
| Anthropic managed/self-hosted sandbox | Insufficient evidence | Insufficient evidence | Insufficient evidence | Insufficient evidence | 에이전트 코드 실행 | (1차 미수집) |

왜 다른가. 전통 컨테이너는 호스트 커널을 공유하므로 격리 경계가 커널 공격면에 노출되고, MXC는 process/session 봉쇄에서 micro-VM의 hardware-backed 경계까지 같은 정책으로 끌어올릴 수 있다 [S-07][S-01]. Linux 원시 격리는 강력하지만 Windows의 AppLocker와 Linux의 SELinux/seccomp를 별도 스택으로 유지해야 했고, MXC는 단일 JSON 정책으로 cross-platform을 수렴시킨다 [S-07][S-03]. 결정적 차이는 identity 귀속이다 — MXC는 모든 컨테이너 활동을 scoped·auditable identity에 묶어 human/agent를 구분하는데, 이는 전통 격리가 일급으로 다루지 않던 축이다 [S-01][S-07].

선택 기준은 명확하다. 일반 서비스 배포라면 컨테이너·K8s가 맞고, MXC는 K8s·Azure Container Apps와 경쟁하지 않는다 [S-07]. 사용자를 대행하며 영속 credential을 쥔 에이전트라면 MXC의 정책·identity 모델이 적합하고, 위험 등급에 따라 process→session→micro-VM으로 격리를 올린다 [S-01].

Scout와 GitHub Copilot의 차이도 같은 결로 정리된다. Copilot은 사용자가 호출하는 어시스턴트에 가깝고, Scout는 고유 identity로 자율 동작하는 Autopilot 에이전트다 [S-04]. 실제로 GitHub Copilot CLI는 동적 생성·실행 코드의 권한을 제한하려 MXC process isolation을 채택했다 [S-01].

### 4-3. 재현성 — SDK는 공개, 측정은 미공개

**MXC SDK는 MIT로 공개됐으나 격리 강도 측정은 재현 불가다.**

재현 자산은 SDK 한 축에만 존재한다. `@microsoft/mxc-sdk`와 JSON 스키마는 github.com/microsoft/mxc에 MIT로 공개돼 정책 작성·lifecycle 실행은 재현 가능하다 [S-03]. 반면 격리 강도·overhead·prompt injection 방어 효과는 측정 데이터가 공개되지 않아 재현·검증이 불가하다 [S-01].

**왜 진짜 중요한가**: 차이는 수치가 아니라 신뢰 모델에 있다. MXC의 차별점은 "더 빠르다"가 아니라 "정책으로 격리를 조합하고 모든 행위를 identity에 귀속한다"는 구조적 선택이다 [S-01][S-07].

다음 섹션은 이 모델이 학계·산업에서 어디까지 채택됐는지 본다.

---

## 5. Adoption — 학계와 산업

이 섹션이 답하는 질문은 "누가 이미 쓰고 있고 성숙도는 어디인가"다.

### 5-1. 기술 채택 — 파트너가 MXC 위에 빌드 중이다

**MXC는 발표 시점에 이미 복수 파트너가 빌드 대상으로 채택했다.**

GitHub Copilot CLI는 process isolation을 채택해 동적 생성 코드의 권한을 제한했다 [S-01]. NVIDIA는 OpenShell을 MXC 위에 올려 Windows로 가져왔고 [S-01], Hermes Agent는 OpenShell·MXC를 Windows 앱에 통합할 예정이며, OpenAI는 Codex와 MXC를 결합한 보안 코드 생성 패턴을 탐색한다 [S-02]. OpenClaw는 node·gateway를 MXC로 contained 실행한다 [S-01].

### 5-2. 엔터프라이즈 채택 — Agent 365가 통제 평면을 댄다

**Agent 365가 로컬 에이전트를 발견·관리하는 통제 평면을 제공한다.**

Agent 365는 Windows의 로컬 에이전트를 발견·관리하며 OpenClaw 에이전트부터 시작했다 [S-02]. Entra·Intune 정책 기반 제어로 특정 에이전트에 MXC 제약을 적용하고, Intune 정책으로 filesystem rule 같은 guardrail과 함께 MXC isolation을 요구할 수 있다 [S-01]. Defender·Entra·Intune·Purview의 런타임 보호 중 일부는 7월 preview로 예정돼 있다 [S-02]. 사내 검증 측면에서 ClawPilot은 수천 명 규모로 사용됐다 [S-05].

### 5-3. 성숙도 + IRL 진단

**성숙도는 태동기, IRL은 4~5 구간이다.**

성숙도 라벨은 태동기(Innovation Trigger)다. Scout는 private preview, MXC는 early preview·alpha 스키마이며 일부 보호는 7월 preview 예정이다 [S-04][S-01][S-03]. IRL로 보면 MXC SDK는 오픈소스 구현 공개 단계(IRL 4)이고 [S-03], Scout는 프로덕션 사례(사내 dogfooding + Frontier preview)를 가진 IRL 5에 가깝다 [S-05][S-04]. GitHub Copilot CLI·NVIDIA OpenShell의 통합은 표준 프레임워크 통합 방향(IRL 7)으로 진입하는 신호다 [S-01].

**왜 진짜 중요한가**: 발표 시점에 이미 OpenClaw·Copilot CLI·NVIDIA가 MXC 위에 올라타 있다는 점은, MXC가 단일 제품이 아니라 Windows 에이전트 생태계의 격리 표준을 노린다는 의도를 보여준다 [S-01][S-02].

다음 섹션은 이 모델의 한계와 미해결 문제를 짚는다.

---

## 6. Limitations & Open Problems — 정량 표준 부재가 가장 큰 공백이다

이 섹션이 답하는 질문은 "무엇을 아직 믿을 수 없는가"다.

### 6-1. 정량 평가 표준 부재 (1순위)

**MXC에는 격리 강도를 비교할 공개 표준 벤치마크가 없다.**

가장 큰 미해결 문제는 정량 평가 표준의 부재다. Microsoft 1차 자료는 격리 강도·overhead·방어 효과의 측정값을 공개하지 않으며, 유일한 시작 지연 수치도 비공식 2차 출처다 [S-01][S-03][S-07]. 정책이 process와 micro-VM에 매핑될 때 격리 등가성을 어떻게 검증할지도 열려 있다 [S-01].

### 6-2. 미해결 문제 — 외부 신뢰 평면 의존

**컨테이너를 안 믿는 대신 외부 제어 평면을 믿어야 한다.**

zero-trust runtime은 컨테이너를 untrusted로 두는 대신 identity·token·policy를 컨테이너 외부에 둔다 [S-05]. 이는 신뢰를 컨테이너 밖 제어 평면(Entra·정책 엔진)으로 옮긴 것이므로, 제어 평면 자체가 침해되면 격리 전제가 흔들린다 [S-05]. 또한 Anthropic 등 외부 격리 모델과의 직접 보안 비교는 1차 자료 부재로 Insufficient evidence다.

### 6-3. 위험·안전·운영 (NIST 4축)

**Defender의 prompt injection 방어는 주장되나 효과는 미측정이다.**

- 정확성: 격리 정책의 오탐·과제약 영향은 미공개 [S-01].
- 견고성: Defender가 prompt injection 등에 real-time 보호를 제공한다고 하나 효과 측정치는 없다 [S-01].
- 설명가능성: 모든 활동을 identity에 귀속해 auditable하다는 점은 강점이나 [S-07], 정책 결정의 추적 상세는 미공개.
- 운영: Frontier enrollment·Intune·attestation·Copilot license 요건이 도입 장벽이고, 다수 기능이 preview 단계다 [S-04][S-02].

**왜 진짜 중요한가**: 보안 계층의 가치는 측정으로 증명돼야 하는데, 현재는 설계 주장에 의존한다 [S-01]. 도입 검토자는 preview 기간에 자체 위협 모델로 격리 강도를 직접 시험해야 한다.

다음 섹션은 12~24개월 전망을 정리한다.

---

## 7. Outlook — 격리 표준화 여부가 다음 12~24개월을 가른다

이 섹션이 답하는 질문은 "다음 1~2년에 무엇을 추적해야 하는가"다.

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | process·session isolation이 Windows Insider 빌드로 확산, Agent 365 native MXC 통합 preview(7월) [S-02] |
| H2 (중기) | 1~2년 | micro-VM·WSL Linux container 격리가 로드맵에서 GA로 이동, 파트너 빌드(Copilot CLI·OpenShell) 확대 [S-01] |
| H3 (장기) | 3~5년 | 정책 기반 OS 격리가 에이전트 실행의 기본 가정으로 정착할지 여부의 분기점 |

### 7-2. 예측 (시점·임계값·기각 조건)

- 2026-Q4까지 Agent 365의 MXC native 통합이 preview를 넘어 GA에 도달하면 엔터프라이즈 채택이 가속된다. 기각 조건: 2026-Q4까지 preview에 머물면 이 전망은 틀린 것 [S-02]. 확률: 가능성 높음(>60%).
- 2027-Q2까지 micro-VM 백엔드가 GA로 공개되지 않으면 고위험 에이전트의 hardware-backed 격리 약속은 미충족으로 본다 [S-01]. 확률: 시나리오(<60%).
- 회고: 본 리포트는 첫 발행이라 회고 표를 면제한다(첫 발행 사유).

### 7-3. Watchlist (기술 지표)

- MXC 격리 강도·overhead의 공개 측정 표준 등장 여부 [S-01].
- micro-VM·Hyperlight 백엔드의 alpha→GA 전환 [S-03].
- 외부 그룹의 MXC 보안 모델 독립 검증·재현 [S-03].

### 7-4. 도입 경로 3단계

1. PoC: github.com/microsoft/mxc 스키마로 filesystem·network·UI 정책을 시범 작성, process container에서 자사 에이전트 실행 [S-03].
2. 준비: Intune 정책으로 MXC isolation을 guardrail과 함께 요구하도록 통제 평면 구성 [S-01].
3. 확장: 위험 등급별로 session·micro-VM 격리를 매핑하고 Agent 365 거버넌스에 연결 [S-01][S-02].

**왜 진짜 중요한가**: 다음 1~2년의 관건은 기능 추가가 아니라 측정과 표준화다. 격리 강도를 검증 가능한 형태로 공개하느냐가 MXC가 표준이 될지 마케팅으로 남을지를 가른다 [S-01].

---

## 8. References

### 8-3. 기업 Research-grade (Microsoft 공식)

- [S-01] Windows platform security for AI agents — Microsoft Windows Developer Blog, 2026-06-02. https://blogs.windows.com/windowsdeveloper/2026/06/02/windows-platform-security-for-ai-agents/ (Tier 0)
- [S-02] Build 2026: Furthering Windows as the trusted platform for development — Microsoft Windows Developer Blog, 2026-06-02. https://blogs.windows.com/windowsdeveloper/2026/06/02/build-2026-furthering-windows-as-the-trusted-platform-for-development/ (Tier 0)
- [S-04] Introducing Microsoft Scout: Your always-on personal agent — Microsoft 365 Blog, 2026-06-02. https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/02/introducing-microsoft-scout-your-always-on-personal-agent/ (Tier 0)
- [S-05] Project Lobster: OpenClaw personal AI assistant goes enterprise secure — commandline.microsoft.com, 2026-06. https://commandline.microsoft.com/project-lobster-openclaw-personal-ai-assistant-enterprise-secure/ (Tier 0)
- [S-06] Microsoft Build 2026: Be yourself at work — The Official Microsoft Blog, 2026-06-02. https://blogs.microsoft.com/blog/2026/06/02/microsoft-build-2026-be-yourself-at-work/ (Tier 0)

### 8-5. 보조 자료 (2차)

- [S-07] Microsoft Introduces Execution Containers to Keep AI Agents in Check — Cloud Native Now, 2026-06-03. https://cloudnativenow.com/features/microsoft-introduces-execution-containers-to-keep-ai-agents-in-check/ (Tier 2)
- [S-08] Microsoft launches MXC, an OS-level sandbox for AI agents — VentureBeat, 2026-06-02. https://venturebeat.com/security/microsoft-launches-mxc-an-os-level-sandbox-for-ai-agents-with-openai-and-nvidia-already-on-board (Tier 2, 전문 미확보)

### 8-6. 코드·체크포인트

- [S-03] microsoft/mxc — Policy-driven, layered isolation and containment (MIT, schema 0.6.0-alpha). https://github.com/microsoft/mxc (Tier 0, 재현 자산)

---

## 9. Appendix

### 9-1. Methodology

수집 키워드: "Microsoft Scout", "Microsoft Execution Containers", "MXC SDK", "OpenClaw Windows", "policy-driven execution layer agent", "agent sandbox containment". 연도 범위 2025-2026. 1차 출처(Microsoft 공식 Windows Developer Blog·Microsoft 365 Blog·commandline.microsoft.com·github.com/microsoft/mxc)를 우선 확보하고, 2차(Cloud Native Now·VentureBeat)는 교차검증 보조로만 사용했다. arXiv API는 2회 호출 모두 0건 반환(네트워크 egress 제약 추정)이라 학술 preprint는 보조 컨텍스트로만 남겼다. verified_sources.json에 없는 사실은 본문에 추가하지 않았고, 공식 미확인 항목(제3자 모델 라우팅, 100→3000 수치, Anthropic sandbox 비교)은 Insufficient evidence로 명시했다.

### 9-2. Source Audit

총 8개 출처. Tier 0 = 6개(75%, 기준 ≥40%·절대 ≥5 충족), Tier 2 = 2개(25%), Tier 3 = 0개(기준 ≤10% 충족). tech_depth ∈ {architecture, mechanism, feature, comparison} = 7개(87.5%, 기준 ≥60% 충족). market_signal = 0개(기준 ≤15% 충족). 재현 자산 1개(MXC SDK). 편향: Microsoft 공식 출처 6개 모두 vendor_pitch 플래그 — 보안 효과 측정 주장은 외부 검증 부재로 §6에 한계로 명시했다.

### 9-3. Glossary

- MXC (Microsoft Execution Containers): 에이전트용 cross-platform policy-driven execution layer / sandbox.
- OpenClaw: Scout를 구동하는 오픈소스 에이전트 기술. node·gateway가 MXC로 contained 실행.
- Scout: OpenClaw 기반 always-on Autopilot agent for Microsoft 365.
- Autopilot agent: 상시 구동·고유 identity로 사용자를 대행하는 에이전트 카테고리.
- composable sandbox: 정책을 여러 격리 백엔드로 조합 매핑하는 MXC의 격리 모델.
- process isolation: 사용자 환경 내 경량 프로세스 경계 봉쇄.
- session isolation: 에이전트 실행을 사용자 desktop·clipboard·UI·input과 분리.
- micro-VM: hypervisor 기반 hardware-backed 격리(로드맵).
- Entra: Microsoft의 클라우드 identity 서비스. 에이전트 identity 귀속의 기반.
- Agent 365: Windows 로컬 에이전트를 발견·관리하고 MXC 제약을 적용하는 통제 평면.
- MCP (Model Context Protocol): 에이전트가 외부 도구·서버에 접근하는 프로토콜.
- IRL (Implementation Readiness Level): 구현 성숙도 1~9 라벨(NASA TRL 어댑테이션).
- Frontier: Microsoft의 실험적 제품 조기 접근 프로그램.
- WorkIQ: Scout가 사용자 업무 맥락을 이해하는 데 결합되는 Microsoft 기술.

<!-- nav-start -->
---

← [이전 2026-06-08](<20260608-AI-기술리서치-claude-managed-agents>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-09](<20260609-AI-기술리서치-loop-engineering>) →
<!-- nav-end -->
