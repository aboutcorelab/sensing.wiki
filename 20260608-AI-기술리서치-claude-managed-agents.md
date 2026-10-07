# Claude Managed Agents — 호스팅형 stateful 에이전트 인프라 API

*📅 2026-06-08*

---

## 1. Executive Summary

**Claude Managed Agents는 agent loop·sandbox·세션 상태를 서버사이드로 옮긴 stateful 에이전트 인프라다.**

**상황**: Anthropic이 2026-04-08 Claude를 자율 에이전트로 돌리는 매니지드 harness를 퍼blic 베타로 공개했고, 5월에 Memory·Multiagent·Dreaming을 얹었다 [S-01][S-03].
**판단**: 직접 agent loop·sandbox·세션 저장소를 운영하던 부담을 REST API 뒤로 숨겨, 장기·비동기 에이전트의 운영 진입장벽을 낮춘다 [S-01][S-09].
**액션**: Agent SDK로 로컬 프로토타입을 만든 뒤 장기·비동기 워크로드만 Managed Agents로 이관하는 경로를 평가하라 [S-09].
**신뢰도**: 높음 — 1차 출처 9개, peer-reviewed 0개(인프라 제품·외부 재현 미확인), 재현 가능 자산(공개 SDK·CLI·self-hosted 워커) 3개 [S-01][S-07][S-09].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| p50 TTFT (brain/hands 분리) | 약 60% 감소 | -60% (vs 분리 전) | 5 | 2026-04, [S-02] |
| p95 TTFT (brain/hands 분리) | 90% 이상 감소 | >-90% (vs 분리 전) | 5 | 2026-04, [S-02] |
| 코어·신규 기능 가용 (베타) | 5종 (Sessions·Memory·Multiagent·Dreaming·Self-hosted) | +4종 (vs 4-08 런칭) | 5 | 2026-05, [S-03] |
| 세션당 동시 thread 상한 | 25 | 신규 | 5 | 2026-05, [S-05] |

IRL(Implementation Readiness Level)은 NASA TRL을 도입 준비도로 어댑테이션한 1~9 라벨이다. 본 제품은 공개 SDK·프로덕션 베타 가용 단계(IRL 5)다.

### Top Findings

- 세션은 long-running·일시정지 후 클린 재개·서버사이드 상태 저장을 기본 동작으로 한다 [S-01].
- 아키텍처 핵심은 추론(brain)을 실행환경(hands)·세션 상태와 분리하고, 컨테이너를 필요할 때만 tool call로 lazy 프로비저닝하는 것이다 [S-02].
- Memory store는 /mnt/memory/ 디렉토리로 마운트되어 파일 도구로 read/write되며 모든 변경이 immutable version으로 감사된다 [S-06].
- Multiagent는 coordinator가 최대 20개 roster agent에게 위임하되, 각 agent가 context-isolated session thread에서 동작한다 [S-05].
- 배포는 Anthropic 호스팅 cloud sandbox(기본)와 도구 실행을 자체 인프라로 옮기는 self-hosted sandbox로 이원화된다 [S-01][S-07].

### Key Insights

- **[연구]** Dreaming의 "시간이 지날수록 개선"을 검증할 정량 메트릭이 없어, 메모리 큐레이션 품질의 측정 기준 정의가 다음 과제다 [S-04].
- **[엔지니어링]** stateful 서버사이드 저장이 ZDR·HIPAA BAA를 막으므로, 규제 데이터는 self-hosted sandbox 또는 Bedrock 경로 선택이 강제된다 [S-01][S-07][S-08].
- **[조직]** Agent SDK(자체 운영)와 Managed Agents(호스팅) 사이의 이관 시점을 "장기·비동기 워크로드 진입"으로 정해두면 운영 비용 의사결정이 단순해진다 [S-09].

**왜 진짜 중요한가**는 각 본문 H2가 "답하는 질문 → 메커니즘 → 함의" 순서로 풀어낸다. 다음 절은 이 제품이 왜 지금 등장했는지를 정의한다.

---

## 2. Background & Context — 에이전트 운영의 무게중심을 클라이언트에서 서버로 옮겼다

**이 절이 답하는 질문**: Claude Managed Agents는 정확히 무엇이며 왜 지금 나왔는가.

**호스팅형 에이전트 인프라는 "agent loop을 누가 운영하는가"를 다시 정의한다.**

### 2-1. 정의와 범위

Claude Managed Agents는 Claude를 자율 에이전트로 실행하기 위한 harness와 인프라를 제공하는 매니지드 API다 [S-01]. 사용자가 직접 agent loop·tool 실행·runtime을 구축하는 대신, Claude가 파일을 읽고 명령을 실행하고 웹을 탐색하고 코드를 안전하게 실행하는 완전 관리 환경을 받는다 [S-01]. 제품은 네 개념으로 구성된다 — Agent(model·system prompt·tools·MCP 서버·skills), Environment(cloud sandbox 또는 self-hosted sandbox), Session(특정 작업을 수행하는 실행 인스턴스), Events(애플리케이션과 에이전트 사이 메시지) [S-01].

MCP(Model Context Protocol, 외부 도구 제공자 연결 규약)는 코어 도구 중 하나로 포함된다 [S-01]. 모든 엔드포인트는 managed-agents-2026-04-01 beta header를 요구하며 SDK가 자동 설정한다 [S-01].

### 2-2. 등장 배경과 시간선

런칭은 2026-04-08이고, 같은 날 ant CLI도 함께 공개됐다 [S-03]. 이후 한 달 동안 Memory(2026-04-23 퍼블릭 베타), Multiagent sessions(2026-05-06 퍼블릭 베타), self-hosted sandbox(2026-05-19)가 순차로 추가됐다 [S-03]. Dreaming은 2026-04-21 research preview로 별도 header(dreaming-2026-04-21)를 갖는다 [S-04].

LLM(Large Language Model, 대규모 언어 모델) 기반 멀티에이전트 시스템은 학계에서 오케스트레이션·메모리·도구 실행을 각각 연구해 왔으나, 본 리포트는 일반 이론이 아니라 이 제품의 구현에 무게중심을 둔다. 본 절의 외부 학술 비교는 arXiv 수집 실패로 확보하지 못했으며, 해당 영역은 Insufficient evidence로 둔다.

**왜 진짜 중요한가**: 에이전트 운영의 무게중심이 클라이언트 프로세스에서 서버사이드 인프라로 이동하면, 도입 조직은 sandbox·세션 저장소·복구 로직을 더 이상 직접 책임지지 않는다 [S-01][S-02]. 다음 절은 그 서버사이드 무게중심이 어떤 메커니즘으로 구현됐는지 분해한다.

---

## 3. Technical Deep Dive [정성-기반] — brain/hands 분리가 stateful 세션을 떠받친다

**이 절이 답하는 질문**: 이 인프라는 내부적으로 어떻게 동작하는가.

**상태는 세션에 외재화되고, 추론은 실행에서 분리된다.**

본 주제는 인프라·오케스트레이션 제품이라 메커니즘을 표준 벤치마크로 정량화할 수 없다(정성-기반). 따라서 특징(구성요소)·설명(동작 흐름)·차이점 3축으로 깊이를 만들고, 정량 평가 표준 부재는 §6에서 1순위 미해결 문제로 다룬다.

### 3-1. 핵심 메커니즘 — Session·Harness·Sandbox 세 요소로 분해된다

아키텍처 원칙은 "추론(brain)을 실행환경(hands)·세션 상태에서 분리한다"는 것이다 [S-02]. 세 가상화 요소가 그 분리를 구현한다 — Session은 일어난 모든 일의 append-only log, Harness는 Claude를 호출하고 tool call을 라우팅하는 loop, Sandbox는 코드 실행·파일 편집 환경이다 [S-02].

핵심 설계 선택은 lazy container provisioning이다. 컨테이너는 필요할 때만 brain의 tool call로 프로비저닝된다 [S-02]. 이 덕분에 sandbox 접근이 즉시 필요 없는 세션은 컨테이너 기동 오버헤드 없이 추론을 시작하고, 그 결과 p50 TTFT(Time To First Token, 첫 토큰까지 시간)가 약 60%, p95가 90% 이상 줄었다 [S-02].

```
Application
   │  (events: user turns, tool results)
   ▼
┌──────────────────────────────────────┐
│  Control plane (brain)                │
│  ┌──────────┐   ┌──────────────────┐  │
│  │  Claude  │──▶│ Harness (loop)   │  │
│  │ inference│   │ route tool calls │  │
│  └──────────┘   └────────┬─────────┘  │
│   Session = append-only event log     │
└────────────────────────┬──────────────┘
       lazy: execute(name, input) → string
                          ▼
        ┌──────────────────────────────┐
        │ Sandbox (hands)              │
        │ Bash · file ops · web · MCP  │
        │ /mnt/memory · /workspace     │
        └──────────────────────────────┘
   ▲ 결과는 SSE로 stream + server-side 영속
```

세션 상태는 외재화된 컨텍스트로 쓰인다. brain은 getEvents로 event stream의 위치 슬라이스를 선택해 컨텍스트 창 밖의 이력을 유연하게 가져온다 [S-02]. harness와 컨테이너는 무상태·교체 가능하게 설계돼 wake(sessionId)로 복구되고 durable event log로 내구성을 얻는다 [S-02]. 자격증명은 생성 코드에서 구조적으로 접근 불가하게 유지된다 — git push/pull은 토큰을 초기화 때 번들해 에이전트가 토큰을 직접 다루지 않고, 외부 도구는 vault의 OAuth 토큰을 proxy로 접근한다 [S-02].

이 구조 위에서 stateful 동작이 성립한다. 세션은 long-running이고 일시정지 후 클린 재개되며 대화 이력·sandbox 상태·출력을 서버사이드에 저장한다 [S-01]. 그 대가로 ZDR(Zero Data Retention)·HIPAA BAA 대상에서 제외된다 [S-01].

### 3-2. 주요 변형 / 분류 체계 — 세 기능 축이 코어 위에 얹힌다

코어 세션 위에 세 기능이 분류된다.

- **Memory**: workspace-scoped 텍스트 문서 컬렉션을 /mnt/memory/ 디렉토리로 마운트해 표준 agent toolset으로 read/write한다 [S-06]. 모든 변경은 immutable memory version을 만들어 audit trail과 시점 복구를 제공하고 30일 보존된다 [S-06]. memory당 100kB(~25k tokens), store당 2,000 memories, 세션당 최대 8 stores 상한을 갖는다 [S-06].
- **Multiagent Orchestration**: coordinator가 roster의 agent에게 작업을 위임한다 [S-05]. 모든 agent가 같은 sandbox·filesystem·vault를 공유하되 각자 context-isolated session thread에서 독립 대화 이력을 갖고, 각 agent는 자체 model·system prompt·tools·MCP·skills를 쓴다 [S-05]. roster는 최대 20 unique agents, 위임 깊이는 1단계만(depth>1 무시), 세션당 최대 25 동시 thread다 [S-05].
- **Dreaming**: 비동기 job이 기존 memory store와 1~100개 세션 전사를 입력받아 중복 병합·stale/모순 항목 최신화·새 insight 발굴을 거친 재구성 출력 store를 만든다 [S-04]. 입력 store는 절대 수정되지 않아 출력을 검토 후 폐기할 수 있다 [S-04].

### 3-3. 구현 고려사항 — 라이선스·하드웨어·제약

| 항목 | 값 | 출처 |
|------|-----|------|
| beta header | managed-agents-2026-04-01 (+ dreaming-2026-04-21) | [S-01][S-04] |
| 도구 셋 | agent_toolset_20260401 (bash·read·write·edit·glob·grep) | [S-05] |
| self-hosted 호스트 요건 | Linux + /bin/bash, TS SDK는 Node.js 22+·unzip·tar | [S-07] |
| Memory 가용성 | cloud sandbox만(self-hosted 미지원) | [S-06][S-07] |
| 데이터 보존 | stateful 서버사이드 → ZDR·HIPAA BAA 비대상 | [S-01] |

**왜 진짜 중요한가**: brain/hands 분리는 단순 최적화가 아니라 long-horizon·내결함성·자격증명 격리를 동시에 푸는 설계다 [S-02]. 다음 절은 이 설계가 대안 접근과 어떻게 다른지를 비교 매트릭스로 정리한다.

---

## 4. Benchmarks & Evaluation — 표준 벤치마크가 없어 동작 특성으로 비교한다

**이 절이 답하는 질문**: 이 접근은 대안과 무엇이 어떻게 다른가.

**유일한 공개 시스템 메트릭은 분리 아키텍처의 TTFT 개선이다.**

### 4-1. 평가 메트릭과 한계

인프라 제품은 MMLU 류 표준 벤치마크가 없다. 공개된 정량 시스템 메트릭은 brain/hands 분리가 만든 TTFT 개선(p50 약 60%↓, p95 90% 이상↓)뿐이다 [S-02]. 이는 단일 벤더 자체 측정이라 외부 재현이 확인되지 않았다. throughput·동시성·비용 SLA 수치는 Insufficient evidence다.

### 4-2. 비교 매트릭스 — Managed Agents vs Agent SDK vs Bedrock AgentCore

| 접근 | 실행 위치 | 세션 상태 | 도구 실행 | 메모리 | 격리 단위 | 출처 |
|------|----------|----------|----------|--------|----------|------|
| Managed Agents (Anthropic 호스팅) | Anthropic 인프라(REST API) | Anthropic-hosted event log(append-only) | managed sandbox per session, lazy 프로비저닝 | memory store, /mnt/memory 마운트, version audit | 세션 sandbox + session thread(multiagent) | [S-01][S-02][S-05][S-06] |
| Managed Agents (self-hosted) | 오케스트레이션 Anthropic, 실행 자체 인프라 | Anthropic-hosted(control plane) | 자체 환경 worker가 work queue polling 후 실행 | Memory 미지원 | 자체 호스트 격리 | [S-07] |
| Claude Agent SDK | 자체 프로세스(라이브러리) | 자체 filesystem의 JSONL | in-process Python/TS 함수 | Claude Code 파일 기반(CLAUDE.md 등) | 프로세스 자체 | [S-09] |
| Amazon Bedrock AgentCore | AWS 운영(serverless) | AgentCore Runtime 세션 | Code Interpreter 격리 sandbox | short-term + long-term memory | 세션별 dedicated microVM | [S-10][S-12] |

**왜 다른가**: 차이의 근본 원인은 "누가 agent loop과 상태를 소유하는가"다. Managed Agents는 brain/hands를 분리해 Anthropic이 loop·sandbox·event log를 소유하므로 운영 부담이 사라지지만 stateful 저장 탓에 ZDR이 막힌다 [S-01][S-02]. Agent SDK는 loop이 자체 프로세스에서 돌아 파일·서비스에 직접 작업하고 상태가 로컬 JSONL이라 운영을 직접 책임지는 대신 데이터가 떠나지 않는다 [S-09]. AgentCore는 AWS가 스택을 운영하고 세션별 microVM으로 격리해, 운영 주체가 AWS라는 점에서 Anthropic이 운영하는 Managed Agents와 갈린다 [S-08][S-10]. self-hosted는 그 사이에서 오케스트레이션만 Anthropic에 남기고 실행을 자체로 끌어와 data-residency를 만족시킨다 [S-07].

**선택 기준**: 로컬 프로토타입·자체 파일 직접 작업이면 Agent SDK, 장기·비동기·운영 무부담이면 Managed Agents 호스팅, 데이터가 네트워크를 못 떠나면 self-hosted sandbox, AWS가 단독 데이터 처리자여야 하는 규제 환경이면 Bedrock 계열을 택한다 [S-08][S-09][S-07].

### 4-3. 재현성 평가

공개 재현 자산은 Python/TS Agent SDK [S-09], ant CLI [S-03], self-hosted environment worker(CLI·SDK 내장 + Cloudflare/Daytona/Modal/Vercel 가이드)다 [S-07]. 외부 그룹의 독립 벤치마크 재현은 미확인이다.

**왜 진짜 중요한가**: 표준 벤치마크 부재는 도입 평가를 정성 기준(운영 소유권·data-residency·격리 단위)으로 강제한다 [S-07][S-08]. 다음 절은 학계·산업 채택 신호를 정리한다.

---

## 5. Adoption — 학계와 산업

**이 절이 답하는 질문**: 누가 어디까지 쓰고 있는가.

**채택 신호는 SDK·CLI·서드파티 sandbox 가이드의 가용성에 모인다.**

### 5-1. 학계·기술 채택

외부 학술 인용·후속 연구는 arXiv 수집 실패로 확인하지 못했고 Insufficient evidence다. 기술 채택의 1차 신호는 self-hosted sandbox에 대한 Cloudflare·Daytona·Modal·Vercel 플랫폼별 통합 가이드 제공이다 [S-07].

### 5-2. 산업 채택

산업 통합 사례는 Claude Platform on AWS 가용성이 대표 신호다. 2026-05-11 런칭 후 2026-05-29 webhooks·multiagent·self-hosted가 AWS에서 가용해졌다 [S-03][S-08]. 시장 신호(펀딩·M&A·valuation)는 본 리포트 범위에서 제외한다.

### 5-3. 성숙도 + IRL 진단

성숙도는 태동기에서 회복기 초입으로 본다 — 코어가 베타로 안정화되고 SDK·CLI·서드파티 가이드가 붙은 단계다 [S-03][S-07]. 종합 IRL은 5(프로덕션 베타·공개 SDK 가용, 외부 독립 재현 미확인)다.

**왜 진짜 중요한가**: 서드파티 sandbox 가이드와 AWS 확장은 단일 벤더 락인을 일부 완화하는 신호다 [S-07][S-08]. 다음 절은 남은 한계를 정리한다.

---

## 6. Limitations & Open Problems

**이 절이 답하는 질문**: 무엇이 아직 풀리지 않았는가.

**정량 평가 표준 부재가 1순위 미해결 문제다.**

### 6-1. 정량 평가 표준 부재 (1순위)

인프라·오케스트레이션 제품이라 동작을 표준 벤치마크로 정량화할 수 없다. 공개 시스템 메트릭은 TTFT 개선 하나뿐이고 단일 벤더 측정이다 [S-02]. Dreaming의 "시간이 지날수록 개선"도 정성 평가(curation quality)에 머문다 [S-04].

### 6-2. 명시된 한계 (저자 기술)

- stateful 서버사이드 저장으로 ZDR·HIPAA BAA 비대상 [S-01].
- 릴리스 간 동작이 다듬어질 수 있는 베타 단계 [S-01].
- Dreaming은 라인 단위 명령형 편집이 무효인 합성 패스다 [S-04].
- read_write 기본 memory store는 prompt injection 시 오염 위험이 있어 참조용은 read_only 권장 [S-06].

### 6-3. 위험·운영 이슈 (NIST 4축)

- **정확성**: Insufficient evidence(표준 벤치마크 없음).
- **견고성**: 세션·thread 25개 상한·memory 2,000개 상한 도달 시 쓰기 실패 [S-05][S-06].
- **설명가능성**: primary/session thread 이벤트로 추적 가능하나 정량 지표 부재 [S-05].
- **운영**: self-hosted는 Memory 미지원·파일 자동 마운트 안 됨, AWS는 6시간 재인증·일부 기능 미지원 [S-07][S-08].

**왜 진짜 중요한가**: 한계의 다수가 "stateful·매니지드"라는 선택의 직접 귀결이라, 규제·평가 요구가 강한 조직은 self-hosted/Bedrock 경로를 함께 설계해야 한다 [S-01][S-07][S-08]. 다음 절은 12~24개월 전망이다.

---

## 7. Outlook (12~24개월 전망)

**이 절이 답하는 질문**: 다음에 무엇을 추적해야 하는가.

**베타 졸업과 정량 메트릭 공개 여부가 핵심 분기점이다.**

### 7-1. Three Horizons

- **H1 (~6개월)**: 코어·Memory의 GA 전환과 rate limit 상향이 진행될 가능성이 높다 [S-03][S-04].
- **H2 (1~2년)**: self-hosted·multiagent의 AWS 외 클라우드 확장과 서드파티 sandbox 생태계 확대가 예상된다 [S-07][S-08].
- **H3 (3~5년)**: Dreaming류 자기개선 메모리의 표준 평가 메트릭 정립이 장기 베팅이다 [S-04].

### 7-2. 예측 (시점·임계값·기각 조건)

- 2026-12까지 Memory가 퍼블릭 베타에서 GA로 전환될 가능성이 높다(>60%). 기각 조건: 2026-12까지 release notes에 GA 표기가 없으면 틀린 것 [S-03][S-06].
- 2027-Q2까지 self-hosted가 AWS 외 1개 이상 메이저 클라우드의 1급 통합으로 등장하는 시나리오(<60%). 기각 조건: 해당 분기까지 공식 가이드가 추가되지 않으면 기각 [S-07].

### 7-3. Watchlist

- TTFT 외 throughput·동시성·비용 시스템 메트릭의 공개 여부 [S-02].
- Dreaming의 curation quality 정량 메트릭 도입 [S-04].
- self-hosted의 Memory 지원 추가 여부 [S-06][S-07].

### 7-4. 도입 경로 3단계

1. PoC: Agent SDK 로컬로 agent loop·도구를 검증 [S-09].
2. 준비: 장기·비동기 워크로드를 식별하고 data-residency 요건을 분류 [S-01][S-07].
3. 확장: 호스팅 또는 self-hosted sandbox로 이관, multiagent·Memory를 단계 도입 [S-05][S-06].

**왜 진짜 중요한가**: 베타 졸업과 정량 메트릭 공개는 도입 의사결정의 신뢰 임계값을 직접 바꾼다 [S-02][S-03]. 마지막 절은 출처를 정리한다.

---

## 8. References

### 8-3. 기업 Research-grade
- [S-01] Anthropic, Claude Managed Agents overview. https://platform.claude.com/docs/en/managed-agents/overview (Tier 0)
- [S-02] Anthropic Engineering, Scaling Managed Agents: Decoupling the brain from the hands. https://www.anthropic.com/engineering/managed-agents (Tier 0)
- [S-03] Anthropic, Claude Platform release notes. https://platform.claude.com/docs/en/release-notes/overview (Tier 0)
- [S-04] Anthropic, Dreams. https://platform.claude.com/docs/en/managed-agents/dreams (Tier 0)
- [S-05] Anthropic, Multiagent sessions. https://platform.claude.com/docs/en/managed-agents/multi-agent (Tier 0)
- [S-06] Anthropic, Using agent memory. https://platform.claude.com/docs/en/managed-agents/memory (Tier 0)
- [S-07] Anthropic, Self-hosted sandboxes. https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes (Tier 0)
- [S-08] Anthropic, Claude Platform on AWS. https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws (Tier 0)
- [S-09] Anthropic, Claude Agent SDK overview. https://code.claude.com/docs/en/agent-sdk/overview (Tier 0)

### 8-4. 기업 Engineering-grade
- [S-10] AWS, Amazon Bedrock AgentCore overview. https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (Tier 0)
- [S-12] AWS ML Blog, Amazon Bedrock AgentCore Memory. https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-memory-building-context-aware-agents/ (Tier 1)

### 8-5. 보조 자료
- [S-11] Help Net Security, Claude Managed Agents bring execution and control to AI agent workflows. https://www.helpnetsecurity.com/2026/04/09/claude-managed-agents-bring-execution-and-control-to-ai-agent-workflows/ (Tier 3, 런칭 교차검증 보조)

### 8-6. 코드·재현 자산
- Claude Agent SDK (Python/TypeScript) [S-09]
- ant CLI [S-03]
- self-hosted environment worker(CLI·SDK + Cloudflare/Daytona/Modal/Vercel 가이드) [S-07]

---

## 9. Appendix

### 9-1. Methodology

키워드: scope.json의 primary(Claude Managed Agents·managed-agents-2026-04-01·self-hosted sandbox·memory store·dreaming·multiagent) + comparison_targets. 수집: 공식 문서(platform.claude.com·code.claude.com) 최우선 WebFetch, AWS 문서·보도 교차검증. arXiv 수집은 429/timeout으로 1회 재시도 후 0건 — §2 학술 비교는 Insufficient evidence로 처리. 시점 2026-06-08.

### 9-2. Source Audit

Tier 0 9/12(75%, 절대 수 9 ≥5), Tier 1 1건, Tier 3 본문 인용 1건(S-11, ≤10%). 보조 S-12는 비교 보조로만 사용. 기술 깊이 출처 비율 ~0.92(≥0.60), market_signal 0%(≤15%). conflicts of interest: 대상 벤더(Anthropic) 자체 문서 비중이 높아 vendor_pitch 플래그 다수 — 수치(TTFT)는 단일 벤더 측정임을 §4-1에 명시. peer-reviewed 0(인프라 제품 특성).

면제 사유: 정량 벤치마크 표 미충족은 mechanism_quantifiable="no"의 정성-기반 escape로 처리(§3 제목 [정성-기반], §6-1 1순위 진입). 벤치마크 표는 TTFT 단일 메트릭 + 기능 가용 표로 대체.

### 9-3. Glossary

- **harness**: Claude를 호출하고 tool call을 라우팅하는 agent loop [S-02].
- **TTFT (Time To First Token)**: 요청 후 첫 토큰까지 시간 [S-02].
- **IRL (Implementation Readiness Level)**: 도입 준비도 1~9 라벨(NASA TRL 어댑테이션).
- **MCP (Model Context Protocol)**: 외부 도구 제공자 연결 규약 [S-01].
- **ZDR (Zero Data Retention)**: 데이터 무보존 옵션 [S-01].
- **session thread**: multiagent에서 각 agent의 context-isolated event stream [S-05].
- **lazy provisioning**: 필요할 때만 tool call로 컨테이너를 띄우는 방식 [S-02].

<!-- nav-start -->
---

← [이전 2026-06-06](<20260606-AI-기술리서치-agent-team-self-organizing-distributed-orchestration>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-08](<20260608-AI-기술리서치-microsoft-scout-mxc>) →
<!-- nav-end -->
