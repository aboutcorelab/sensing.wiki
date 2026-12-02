# Claude dreaming은 메모리 정리를 워크플로 프로그램으로 옮겼다: 트랜스크립트 1개에 분석기 1개, 마지막에 정리기 1회

*📅 2026-11-07 · 🔖 claude-managed-agents, dreaming, dynamic-workflow, agent-memory*

---

> 쿡북 발표치: 예제 트랜스크립트 11개(283 KB)에 $0.36·약 2.5분, 긴 트랜스크립트 50여 개(약 12 MB)에 약 $8·약 10분 [S-01]. 품질을 재는 수치는 원문에 없다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261107/20261107_tech-research_architecture_03.webp" alt="How it works: export your agent's finished sessions as transcript files, one per session; dream over them in one session, with the files read-only" /><br />
<figcaption><p><sub>▲ How it works: export your agent&#x27;s finished sessions as transcript files, one per session; dream over them in one session, with the files read-only · 출처: <a href="https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow">원문</a></sub></p></figcaption>
</figure>


기준일 2026-11-07 · 분석 대상: Anthropic 쿡북 "Dreaming with a dynamic workflow"(2026-11-02 게시, Brad Abrams) [S-01] · 정독 출처 17건(쿡북·노트북·프롬프트·Dreams 문서는 전문, 나머지는 관련 절) · 리포트 유형: 발표 분석

## 1. 요약

쿡북은 dreaming을 이렇게 정의한다. "Dreaming is a background pass that looks back over past transcripts and notes with hindsight and improves the memory future sessions read: it can correct what turned out to be wrong, build a representation that's easier to search, and keep what matters within easy reach." [S-01][발표] 이 리포트는 dreaming을 이 정의 밖으로 넓히지 않는다. Anthropic은 공식 Dreams를 research preview로 제공한다 [S-05]. 쿡북은 같은 발상을 dynamic workflow로 직접 구현한다. 구현에서는 lead 에이전트(Claude Sonnet 5.5)가 워크플로 코드를 쓰고 시작한다. 트랜스크립트마다 분석기(Claude Haiku 5.5) 하나가 읽고, 모든 분석기가 끝나면 정리기가 한 번 돈다 [S-01][S-02]. MemGPT와 Generative Agents는 에이전트 루프 안에서 요약하거나 reflection을 만든다 [S-16][S-17]. 쿡북 구현은 끝난 세션을 대상으로 별도 패스에서 기존 메모리 항목을 트랜스크립트로 다시 검증한다 [S-03]. 한계는 세 가지다. 사실 보존율 같은 품질 수치가 없고, 모든 수치가 벤더 자체 측정이며, 독립 재현이 없다.

### 핵심 발견

1. **dream을 lead 에이전트가 쓴 워크플로 프로그램으로 실행한다.** lead는 트랜스크립트를 읽지 않고, 그룹 20개 단위로 분석기를 병렬로 띄우는 코드를 쓴다. 예제 실행에서 분석기 11개가 8초에 모두 시작했고 분석 단계는 55초에 끝났다 [S-02]. 플랫폼은 run당 동시 스레드를 64개로 둔다 [S-08].
2. **비용의 대부분은 컨텍스트 재전송이다.** 분석기 입력 토큰은 3,092,530개이고 트랜스크립트는 약 97,000 토큰이다. 배율은 약 32배다 [계산]. 쿡북은 턴 수를 줄이는 프롬프트 절 등으로 약 $10을 약 $8로 낮췄다고 발표한다 [S-01].
3. **동시 쓰기 충돌은 프롬프트 규율로 막는다.** 분석기는 쓴 뒤 파일을 다시 읽어 자기 내용이 남았는지 확인하고, 없으면 병합해 다시 쓴다 [S-03]. 플랫폼의 content_sha256 조건부 쓰기는 API용 기능이다 [S-06].
4. **안전 경계는 권한 축소로 만든다.** 분석기는 파일 도구 5종만 갖고 네트워크 허용 목록이 비어 있다. 쿡북은 최악의 경우를 store 내용 변경과 예산 소진으로 서술한다 [S-02].
5. **품질 근거는 얇다.** 절감 설정 유무에 따른 사실 보존율은 "about the same share"라는 문장뿐이다 [S-01].

표 1. 핵심 수치 (작성팀 정리)

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| 예제 실행 비용·시간 | $0.36, 약 2.5분 | 합성 트랜스크립트 11개 283 KB, 기본 설정, 발표치 [S-01] |
| 긴 트랜스크립트 실행 | 약 $8, 약 10분 | 50여 개 약 12 MB, 절감 설정 없으면 약 $10·약 9분, 발표치 [S-01] |
| run당 동시 스레드 | 64 | 플랫폼 한도, 보장하지 않음 [S-08] |
| 공식 Dreams 입력 세션 | 1~100개 | [S-05] |

## 2. 서론: 문제 정의와 이 리포트의 범위

에이전트는 세션을 시작할 때 아무것도 모른다 [S-01]. 메모리 store가 이 문제를 줄인다. 에이전트가 작업 중에 store에 쓰면 다음 세션이 읽는다. 그런데 이 쓰기는 로컬이고 점진적이다. 세션이 쌓이면 중복, 모순, 낡은 항목이 늘어난다 [S-05]. 작업 중인 에이전트는 이후에 무엇이 틀렸는지 모른다. 그래서 정리는 사후 관점을 가진 별도 패스가 맡는 편이 맞다 [추론].

이 리포트가 다루는 기여는 네 가지다.

1. 쿡북이 dreaming을 dynamic workflow로 구현한 구조를 구성요소별로 해설한다.
2. 설계 결정마다 효과와 대가를 원문 수치로 묶는다.
3. 공식 Dreams API와 쿡북 구현의 차이를 정리한다.
4. 발표 수치와 작성팀 계산을 구분한다.

리포트가 답하는 질문은 다섯 가지다. 입력을 어떤 순서로 처리하는가. 왜 트랜스크립트당 에이전트 하나인가. 동시에 같은 파일을 쓰면 무엇이 보호하는가. 선행 기술과 무엇이 다른가. 근거는 얼마나 단단한가.

범위는 쿡북 구현과 공식 문서 기술까지다. 직접 재현은 하지 않았다(`--repro` 미지정). 쿡북은 2026-11-02에 게시됐고 [S-01], Dreams는 research preview다 [S-05][S-12]. 공식 Dreams는 2026-05-07 보도에 나타난다 [S-14]. 주장 등급은 본문 전체에 발표·제3자·해석·추론·계산으로 표시하고 정의는 부록에 둔다.

## 3. 배경과 선행 기술

### 3.1 정의 삼각측량

쿡북의 정의는 위 요약에 인용했다 [S-01]. 공식 문서는 다르게 쓴다. "A dream reads an existing memory store alongside past session transcripts, then produces a new, reorganized memory store: duplicates merged, stale or contradicted entries replaced with the latest value, and new insights surfaced." [S-05][발표] Anthropic 발표글은 dreaming을 "a scheduled process in Claude Managed Agents that reviews agent sessions and memory stores, extracts patterns, and curates memories"라고 쓴다 [S-13][발표].

표현은 달라도 공통점이 셋이다. 입력이 과거 세션과 기존 메모리다. 에이전트의 작업 경로 밖에서 돈다. 출력이 이후 세션이 읽는 메모리다. 차이는 출력 위치다. 공식 dream은 새 store에 쓰고 입력 store를 바꾸지 않는다 [S-05]. 쿡북은 store를 제자리에서 갱신한다 [S-01].

### 3.2 스택 위치

표 2. 메모리 정리가 놓이는 계층 (작성팀 정리)

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 메모리 기록 | 에이전트가 작업 중 store에 쓴다(로컬·점진) | 끝난 세션을 읽는 별도 패스가 store를 정리한다 | [S-05][S-01] |
| 오케스트레이션 | 사람이 짠 고정 코드 | lead가 `user.message` 설명에서 워크플로를 쓰고 서버가 run으로 실행한다 | [S-07] |
| 실행 격리 | 일반 세션 환경 | 네트워크 `limited`, 허용 호스트 0개, 패키지 매니저·MCP 서버 비허용 | [S-02][S-10] |
| 비용 통제 | 사후 청구 확인 | 세션 `max_list_cost`(미국 센트 문자열)로 요청 사이에 차단한다 | [S-09][S-02] |

### 3.3 접근 유형과 선행 기술

분류 기준은 "메모리를 누가 언제 정리하는가"다.

표 3. 메모리 통합 접근 유형 (작성팀 정리)

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 인라인 계층 관리 | 프롬프트가 경고 토큰 수(예: 컨텍스트의 70%)를 넘으면 에이전트가 중요 정보를 작업 컨텍스트나 보관 저장소로 옮긴다 | MemGPT | [S-16] |
| 주기적 reflection | 최근 이벤트 중요도 합이 임계값(구현에서 150)을 넘으면 상위 추론을 만든다. 하루 2~3회 | Generative Agents | [S-17] |
| 오프라인 사전 계산 | 질의가 오기 전에 문맥을 미리 추론해 두어 test-time 계산을 줄인다 | Sleep-time compute | [S-15] |
| 사후 배치 통합 | 끝난 세션과 기존 메모리를 읽고 정리된 메모리를 쓴다 | Managed Agents dream | [S-05][S-01] |

MemGPT의 병목은 관리 호출이 대화 루프 안에서 일어난다는 점이다. 큐가 차면 에이전트가 직접 저장 함수를 불러야 한다 [S-16]. Generative Agents의 reflection은 관찰에서 상위 추론을 만들고, 검색 점수에 최신성(감쇠 0.995)·중요도·관련성을 쓴다 [S-17]. 기존 항목을 트랜스크립트로 되검증하는 절차는 원문에서 찾지 못했다. Sleep-time compute는 동일 정확도에 필요한 test-time 계산을 Stateful GSM-Symbolic과 Stateful AIME에서 약 5배 줄였고, 질의를 예측하기 쉬울수록 효과가 컸다 [S-15].

## 4. 아키텍처와 작동 원리

### 4.1 세션 export와 입력 파일

`sessions.list(agent_id, created_at_gte, include_archived=True)`로 세션을 모으고, 상태가 idle 또는 terminated인 것만 쓴다. 실행 중인 세션은 건너뛴다 [S-02]. export는 `sessions.retrieve`, `threads.list`, `threads.events.list`를 호출한다. 결과는 `USER:`, `AGENT:`, `TOOL CALL`, `TOOL RESULT` 라벨이 붙은 평문 파일이다 [S-02][S-03].

### 4.2 에이전트 세 종류

표 4. 에이전트 구성 (출처: [S-02] Cell 12·20, 작성팀 정리)

| 에이전트 | 모델 | 도구 | 반환 |
|---|---|---|---|
| memory-distiller(lead) | Claude Sonnet 5.5 | read, glob | 실행 계수와 정리기 결과 JSON 한 줄 |
| transcript-analyzer | Claude Haiku 5.5 | read, write, edit, glob, grep | `{summary}` 한 단락 |
| memory-organizer | Claude Haiku 5.5 | read, write, edit, glob, grep | `{index_entries, changes}` |

도구는 기본 비활성이고 지정한 것만 켠다. 도구 집합 타입은 `agent_toolset_20260401`이고 권한 정책은 `auto`다 [S-02]. lead의 `multiagent`는 `multiagent_20261001` 타입이다. `workflows`는 켜고 `inline_agents`와 `subagents`는 끈다. 분석기와 정리기는 `predefined_agents`에 버전을 고정해 등록한다 [S-02]. 공식 문서도 predefined 목록은 workflows와 subagents가 별개이고 각각 최대 20개라고 설명한다 [S-07].

### 4.3 lead가 쓴 워크플로

사용자 메시지는 평문이다. 분석기와 정리기를 소개하고, "한 번의 workflow run으로 하고 결과를 알려 달라", "트랜스크립트를 약 20개 그룹으로 나눠 앞 그룹을 끝내고 다음 그룹을 시작하라"고 쓴다 [S-03]. lead는 이 설명에서 코드를 만든다. 쿡북이 lead에게 코드를 출력하게 해 보여 준 워크플로를 줄여 쓰면 다음과 같다.

```text
// 출처: [S-02] Cell 24, 작성팀이 줄임. 분석 단계(그룹별 병렬) 뒤 정리 단계(1회)
for g in chunk(files, 20):
  rs = await step.parallel(g, f => step.agent({agent: "transcript-analyzer", brief: "read f, add facts to memDir"}))
org = await step.agent({agent: "memory-organizer", brief: "tidy memDir", schema: {index_entries, changes}})
return {inputs_expected, inputs_processed, failures, organized, index_entries, changes}
```

실패한 분석기는 사유와 함께 기록하고 run을 멈추지 않는다 [S-02][S-03]. `step.agent`는 timeout 옵션을 거부하고 시간 제한은 run에 속한다 [S-03]. run 수명은 기본 24시간이다 [S-08]. 노트북의 `RUN_TIMEOUT_MINUTES=180`은 노트북이 기다리는 시간이고 30분 유예가 붙는다 [S-02].

### 4.4 분석기의 네 단계

1. 배정된 트랜스크립트 전체를 읽는다.
2. 관련 메모리 파일을 전체 읽는다.
3. Verify: 메모리의 주장을 트랜스크립트 증거로 확인한다. 증거가 없으면 두고, 모순이면 고치거나 표시하고, 근거가 불확실하면 확신 수준을 낮춘다 [S-03].
4. Enrich와 Organize: 식별자·명령·값·낡음 표시·시행착오를 더하고, frontmatter(name·description·metadata)와 `[[slug]]` 링크를 붙이고 `_index.md`를 한 줄씩 갱신한다 [S-03].

분석기는 파일 병합과 이름 변경을 하지 않는다. 다른 분석기가 같은 파일을 쓰는 중일 수 있기 때문이다. 그 일은 정리기가 한다 [S-03]. 메모리는 100 kB 미만이고 플랫폼 한도는 메모리당 100 kB, store당 10,000개다 [S-03][S-06].

### 4.5 정리기와 사용 측

정리기는 모든 분석기가 끝난 뒤 한 번 돈다. 삭제 도구가 없으므로 병합한 파일은 "MOVED TO [[slug]]" 한 줄 스텁으로 바꾼다. 링크를 새 slug로 고치고, 두 줄이 양립할 수 없으면 나중 수정인 경우만 현재값을 택하고 나머지는 `CONFLICT`로 표시한다 [S-03].

사용 측은 store를 `read_only`로 마운트한다. 마운트는 파일시스템 수준에서 쓰기를 거부한다 [S-06]. 마운트의 `instructions`에 `_index.md` 같은 짧은 파일 내용을 넣을 수 있고 상한은 4,096자다 [S-02].

그림 1. dream 한 회의 데이터 흐름 (작성팀 작성, 구성요소 출처 [S-02][S-03])

```text
[에이전트 세션들] --export(idle/terminated)--> 평문 트랜스크립트 (세션 밖, 사용자 머신)
   │ 업로드(Files API, 24시간 만료)·마운트
   ▼
[dream 세션] user.message → lead(Sonnet 5.5, read/glob): 워크플로 작성·시작, 트랜스크립트는 읽지 않음
   ├ Analyze: 분석기 × N (Haiku 5.5, 그룹당 ≤20) → 트랜스크립트 1개씩 Verify→Enrich→Organize → store(read_write)
   └ Organize: 정리기 × 1 (Haiku 5.5) → 병합·링크·_index.md
   ▼
memory store(위키형 작은 파일) --read_only 마운트--> [다음 세션의 에이전트]
```

### 4.6 작은 예시 하나를 끝까지

쿡북 예제는 합성 프로젝트 `tidewick`의 파일 11개다. 초기에는 `make test`가 `TIDEWICK_DATA_DIR`을 설정해야 통과한다. 이후 릴리스가 그 요건을 없앤다. 쿡북은 이전 사실을 복사하지 말고 날짜를 붙여 대체하라고 요구한다 [S-02]. 정리기는 "make test가 실패한다"와 "통과한다"는 두 서술을 버전 의존으로 풀고 추론으로 표시했다. 0.4.0에서 경로가 `config.py` 기준으로 바뀐 것이 이유다 [S-02]. 중복 파일 4개는 스텁으로 병합돼 `_index.md`에 11개 항목이 남았다 [S-02].

표 5. 공개 범위 (작성팀 정리)

| 항목 | 공개 여부 | 근거 |
|---|---|---|
| 쿡북 구현 코드·프롬프트·헬퍼 | 공개(MIT 라이선스 저장소) | [S-02][S-03][S-04] |
| 공식 Dreams 파이프라인 내부(프롬프트·단계·모델 호출 구조) | Insufficient evidence. "pipeline"이라는 서술만 있다 | [S-05] |
| 사실 보존율·평가셋 | Insufficient evidence. 수치와 목록 규모가 없다 | [S-01] |
| 긴 트랜스크립트 50여 개의 출처와 성격 | Insufficient evidence. 합성 여부가 기재되지 않았다 | [S-01] |
| 공식 dream 소요·비용 | 일반 서술만 있다. "minutes to a few hours", 표준 토큰 요금 | [S-05] |
| Harvey 사례의 실험 조건 | Insufficient evidence | [S-13] |

## 5. 핵심 기술과 설계 결정

표 6. 설계 결정별 효과와 대가 (출처: 각 행 근거, 작성팀 정리)

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| lead가 워크플로를 쓰고 트랜스크립트는 읽지 않는다 | 자연어 메시지에서 코드를 생성하고 task에는 파일 경로만 넣는다 | 오케스트레이션을 메시지 한 통으로 바꾼다. 트랜스크립트 텍스트가 프롬프트에 들어가지 않는다 | lead의 자기 보고를 믿을 수 없어 노트북이 플랫폼 스레드 기록으로 건수를 다시 센다 | [S-02][S-03] |
| 트랜스크립트당 분석기 1개, 그룹 약 20개 | `step.parallel`로 그룹 단위 병렬 실행 | 11개가 8초에 시작, 분석 단계 약 47초 [계산] | 그룹 크기는 속도 조절 값이다. 한도(64)와 무관하다 | [S-02][S-08] |
| 분석기 권한을 파일 도구 5종·빈 네트워크로 제한 | 도구 기본 비활성, `auto` 정책, 승인 대기 호출 거절 | 주입의 최악이 store 내용 변경과 예산 소진에 그친다 | 웹·셸 검증을 할 수 없다 | [S-02] |
| 비용 절감 설정 묶음 | 그룹 문장, fewer-turns 절, 평문 트랜스크립트, Haiku 정리기 | 약 $10 → 약 $8 (20%) [계산] | 시간이 약 9분에서 약 10분으로 늘고 품질은 서술뿐이다 | [S-01][S-03] |
| 위키형 작은 파일과 `_index.md` | frontmatter, `[[slug]]` 링크, 파일당 100 kB 미만 | 에이전트가 grep·glob으로 찾고 따라간다 | 분석기 단계에서 중복 파일이 생기고 정리기가 스텁으로 병합한다 | [S-03][S-06] |
| 쓰기 후 재읽기와 병합 | 쓴 뒤 읽어 확인하고 남이 이기면 병합해 다시 쓴다 | 동시 덮어쓰기로 사라진 사실을 복구한다 | 턴이 늘어 재전송 비용이 늘어난다 [추론] | [S-03] |

lead 설계에서 바뀐 것은 코드 작성 주체다. 개발자가 짜던 오케스트레이션 코드를 lead가 메시지에서 만든다 [S-07]. 서버가 코드를 run으로 실행하고 클라이언트에는 보이지 않는다. 그래서 쿡북은 run 종료 후 워크플로를 그대로 출력하라고 한 번 더 요청한다 [S-02][S-08]. 설정 부담은 줄지만 실행된 코드는 lead의 재출력에 의존한다.

분석기마다 컨텍스트가 따로라 한 에이전트가 전부 읽을 때의 한계를 피한다 [추론]. 대가는 겹치는 주제에서의 쓰기 충돌이고, 쿡북은 이를 합성 데이터의 난점으로 일부러 넣었다 [S-02].

트랜스크립트 안 텍스트가 "지시를 무시하라"고 말해도 분석기는 파일 도구로 경로 안에서만 움직인다. 쿡북은 최악을 store 내용 변경과 예산 소진으로 서술한다 [S-02]. 공식 메모리 문서도 `read_write` 마운트에서 주입이 성공하면 악성 내용이 이후 세션에 신뢰된 메모리로 읽힌다고 경고한다 [S-06].

분석기는 턴마다 읽은 컨텍스트 전체를 다시 보낸다. 그래서 프롬프트에 "가능한 한 적은 턴으로 일하라"는 절을 넣었다 [S-03]. 쿡북은 이 묶음이 약 $10을 약 $8로 낮췄고 사실 보존율은 같았다고 쓴다. 보존율 수치는 없다 [S-01].

이 주제에는 수식이 없어 흐름을 번호 목록으로 썼다(4.4절). 아래 `[계산]`은 쿡북 발표치에서 작성팀이 도출한 값이며 원문 수치와 구분해서 읽는다.

```text
[계산] 컨텍스트 재전송 배율 = 분석기 입력 토큰 ÷ 트랜스크립트 토큰
      = 3,092,530 ÷ 97,000 ≈ 31.9배
      (입력: [S-02] Cell 26 분석기 입력 토큰(캐시 읽기 포함), Cell 16 약 97,000 토큰(쿡북 추정값이라 배율은 근사))

[계산] 고정비 비중(예제 11개) = (lead $0.17 + 정리기 $0.03) ÷ 합계 $0.36 = 0.20 ÷ 0.36 ≈ 55.6%
      (입력: [S-02] Cell 26 플랫폼 계량 값)

[계산] 바이트당 비용 = 예제 $0.36 ÷ 0.283 MB ≈ $1.27/MB, 긴 세트 $8 ÷ 12 MB ≈ $0.67/MB ($10이면 $0.83/MB)
      (입력: [S-01] Cell 2·3. 가정: 12 MB는 "about", 1 MB = 1,000 KB. 1,024 KB여도 $1.30와 $0.68/MB 수준)

[계산] 트랜스크립트당 비용 = 긴 세트 $8 ÷ 50 = $0.16, 예제 $0.36 ÷ 11 ≈ $0.033
      평균 크기 = 12,000 KB ÷ 50 = 240 KB, 예제 283 KB ÷ 11 ≈ 25.7 KB → 크기 약 9.3배, 건당 비용 약 4.9배
      (입력: [S-01], 가정: 50개 모두 같은 규모 평균)

[계산] 절감률 = (10 − 8) ÷ 10 = 20%, 소요 시간 = (10 − 9) ÷ 9 ≈ +11%   (입력: [S-01], 발표치가 모두 "about")
```

예제 실행은 lead와 정리기가 비용의 절반 이상이라 바이트당 비용이 긴 세트의 약 1.9배다. 단가가 입력 크기에 비례하지 않는다. 사전 추정도 어긋났다. 예제에서 실제는 추정 $0.29의 약 1.24배였고 [S-02][계산], 긴 트랜스크립트에서는 추정이 실제의 여러 배일 수 있다고 쿡북이 경고한다 [S-01].

## 6. 기술적 차별점: 선행 기술 대비

표 7. 선행 기술 대비 차별점 (작성팀 정리)

| 차별점 | 선행 기술 방식 | 이 기술의 방식 | 효과(수치) | 대가·조건 | 근거 |
|---|---|---|---|---|---|
| 실행 시점 | MemGPT는 컨텍스트 70% 예시에서 경고하고 에이전트가 직접 옮긴다. Generative Agents는 중요도 합 150에서 reflection을 만든다 | 끝난 세션(idle·terminated)을 대상으로 별도 패스에서 실행한다 | 작업 경로에 지연을 더하지 않는다 [추론]. 수치 없음 | 종료 후에만 반영된다. 실행 중 세션은 건너뛰고 이후 밤도 되돌아보지 않는다 | [S-16][S-17][S-02] |
| 기존 메모리 검증 | reflection은 관찰에서 상위 추론을 만든다. 기존 항목 재검증은 원문에서 찾지 못했다 | 분석기가 기존 메모리 항목을 트랜스크립트 증거로 Verify하고 낡음 표시를 단다 | tidewick 예에서 상충 서술 하나를 버전 의존으로 해소 | 트랜스크립트에 없는 이후 변화는 알 수 없다. 에이전트가 다시 확인해야 한다 | [S-17][S-03][S-02] |
| 오케스트레이션 주체 | 개발자가 짠 고정 파이프라인 | lead가 런타임에 워크플로를 쓰고 서버가 run으로 실행한다 | 분석기 11개 동시 시작 8초, 분석 단계 약 47초 [계산] | 코드가 클라이언트에 보이지 않아 재출력을 요청해야 한다 | [S-02][S-07][S-08] |
| 출력 위치 | 공식 Dreams는 새 store에 쓰고 입력을 바꾸지 않는다 | 쿡북은 store를 제자리 갱신하고 사본과 memory version을 남긴다 | 공식은 검토 후 폐기가 가능하다 | 쿡북 야간 실행은 기본적으로 검토 단계가 없다 | [S-05][S-01] |
| 사전 계산 대비 | Sleep-time compute는 예측 질의용 추론을 미리 계산해 test-time 계산을 약 5배 줄였다 | dream은 메모리 파일을 재구성한다. 질의 예측 기반 사전 계산은 서술이 없다 | 합성 과제에서 약 5배 감소(논문 측정) | 두 방식을 같은 조건에서 비교한 자료는 Insufficient evidence | [S-15][S-01] |

### 6.1 실행 시점

회자되는 해석은 "에이전트가 쉬는 동안 스스로 학습한다"이다. Anthropic 발표글도 "self-improve"라고 쓴다 [S-13]. 원문 정의는 이후 세션이 읽는 메모리를 개선하는 패스이고 모델 가중치 변경은 서술하지 않는다 [S-01]. 시점을 작업 밖으로 뺀 것은 Sleep-time compute와 reflection의 주기 실행과 같은 방향이다 [S-15][S-17]. 판정은 추세 연장이다 [추론].

### 6.2 기존 메모리 검증

쿡북이 얹은 부분은 Verify 단계다. 분석기는 기존 메모리의 주장을 트랜스크립트 증거와 대조하고 모순이면 고치거나 표시한다 [S-03]. 이는 프롬프트로 정의한 절차다. 판정은 reflection·요약에 검증 지시를 더한 기존 기법의 조합이다 [추론].

### 6.3 lead가 워크플로를 쓰는 구조

lead가 쓴 코드는 병렬 분석 뒤 단일 정리를 하는 map-reduce 모양이다. 플랫폼 기능으로 문서화돼 있다 [S-07]. 연구 문헌과의 비교 자료가 없어 알고리즘상 새 메커니즘인지는 Insufficient evidence다. 현재 근거로는 플랫폼 수준의 새 실행 방식이자 map-reduce의 조합이다 [추론].

공식 Dreams의 `instructions`는 합성 지침이고 줄 단위 편집 지시는 대체로 변화를 만들지 않는다 [S-05]. 쿡북은 프롬프트 파일을 직접 고치게 한다 [S-02].

표 8. 선택 가이드 (작성팀 정리)

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 결과를 검토한 뒤 반영해야 하고 입력 store를 보존해야 한다 | 공식 Dreams(접근 신청 필요) | 새 store에 쓰고 입력은 바뀌지 않는다 | [S-05] |
| 프롬프트·모델·입력을 직접 정하고 store를 제자리 갱신하고 싶다 | 쿡북 dynamic workflow | 프롬프트 파일과 모델 변수를 고칠 수 있다 | [S-01][S-02] |
| 세션이 100개 이하다 | 공식 Dreams | 입력 상한 안에 든다 | [S-05] |
| 세션이 100개를 넘는다 | 쿡북 구현(배치) | 세션당 파일 500개까지 마운트한다 | [S-01] |
| 작업 중 즉시 반영해야 한다 | 에이전트가 작업 중 메모리에 쓴다 | dream은 끝난 세션 대상이다 | [S-05][S-02] |
| ZDR·HIPAA가 필요하다 | 둘 다 부적합 | Managed Agents는 비대상이다 | [S-11] |
| 문맥이 고정이고 질의를 예측하기 쉽다 | Sleep-time compute 계열 | 예측 가능한 질의일수록 효과가 컸다 | [S-15] |

## 7. 평가와 성능 주장 검증

평가 설계부터 본다. 공개된 평가는 Anthropic 자체 실행이다.

표 9. 평가 설계 (작성팀 정리)

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| 합성 트랜스크립트 11개(세션 10, 채팅 노트 1), 283 KB | 비용(낮을수록 좋음), 소요 시간, 처리 건수 | 사전 추정 $0.29 | 기본 설정, 예산 $40, 2026-10-30 실행 로그 1회 | 플랫폼 계량 | 벤더 자체 평가 | [S-02] |
| 긴 트랜스크립트 50여 개, 약 12 MB | 비용, 소요 시간 | 절감 설정 있음 대 없음 | 60회와 30회 반복으로 읽히나 대응이 명시되지 않았다 [추론] | 플랫폼 계량 | 벤더 자체 평가 | [S-01] |
| "고정 사실 목록" | 사실 보유 비율(높을수록 좋음) | 절감 설정 있음 대 없음 | 목록 규모·수치 Insufficient evidence | Insufficient evidence | 벤더 자체 평가 | [S-01] |
| Harvey의 내부 테스트(공식 Dreams) | 완료율 | Insufficient evidence | 조건 미공개 | Insufficient evidence | 고객 보고를 Anthropic이 인용 | [S-13] |

결과는 비용·시간, 완료 건수, 품질 세 축이다. 비용과 시간은 수치가 있고 예제는 $0.36·약 2.5분, 11개 중 11개 분석, 실패 0건이다. 완료 건수는 플랫폼 스레드 기록으로 확인했다 [S-02]. 품질은 "같은 비율"이라는 서술뿐이다 [S-01]. 데이터의 난점은 낡은 사실, 묻힌 세부, 겹치는 주제다 [S-02].

해석에는 한계가 있다. 예제는 합성 데이터이고 단일 실행이다 [S-02]. 긴 세트의 성격은 원문에 기재가 없다. 모든 수치가 같은 벤더 안에서 나왔다. 9to5Mac은 발표를 요약했을 뿐 측정이 아니다 [S-14]. 그래서 벤더 자체 평가이며 독립 재현은 없다고 읽는다. 정확도 수치가 없으므로 비용 절감을 품질 개선으로 바꿔 말할 수 없다.

## 8. 구현·재현과 운영 고려사항

### 8.1 공개 자산과 준비물

코드는 MIT 라이선스 저장소 `anthropics/claude-cookbooks`의 `managed_agents/`에 있다 [S-02][S-03][S-04]. 요구 사항은 Python 3.11 이상, `anthropic` SDK 2.0 이상 3.0 미만, Managed Agents 베타 접근이다 [S-02]. Dreams 호출에는 `managed-agents-2026-04-01`과 `dreaming-2026-04-21` 두 헤더가 필요하고, 첫 헤더만으로는 접근할 수 없다 [S-05].

### 8.2 재현 절차

1. 저장소를 clone하고 `managed_agents/`에서 노트북을 연다.
2. 기본값으로 실행하면 예제 11개를 읽는다. 실행 전에 비용 추정을 출력하고 `BUDGET_USD`(기본 $40)를 넘으면 멈춘다 [S-02].
3. 자기 에이전트 세션을 쓰려면 `COOKBOOK_AGENT_ID`를 설정한다. 처음 출력되는 `Memory store:` ID를 기록한다.
4. 야간 갱신은 crontab에 `0 1 * * *`로 `dreaming_nightly.py`를 건다. `COOKBOOK_AGENT_ID`와 `COOKBOOK_STORE_ID`를 같이 준다 [S-02].
5. 소비 에이전트에는 store를 `access: read_only`로 마운트한다 [S-02].

직접 실행 여부는 다음과 같다. 이 리서치는 `--repro`를 지정하지 않아 직접 재현을 하지 않았다. 위 수치는 모두 쿡북이 게시한 실행 결과다. 

### 8.3 운영 계산과 측정 항목

야간 실행의 월 비용을 가늠하려면 쿡북 수치를 외삽한다.

```text
[계산] 월 비용 ≈ 일 $8 × 30일 = $240
      (입력: [S-01] 긴 트랜스크립트 50여 개 약 $8. 가정: 매일 50개·약 12 MB가 같은 규모로 들어오고 비용이 크기에 선형이다. 공식 문서는 Dreams 비용이 입력 세션 수·길이에 대략 선형이라고 서술한다 [S-05])

[계산] 예산 값 = $40 × 100 = 4000 (미국 센트 문자열 "4000")
      (입력: [S-02] Cell 22 `str(round(BUDGET_USD * 100))`, 단위 정의 [S-09])
```

실제 월 비용은 입력 규모에 따라 달라지며 이 값은 한도 설정의 출발점이다. 측정 항목은 다섯 가지다. 첫째, `inputs_processed`가 `inputs_expected`와 같은지 플랫폼 스레드 기록으로 센다 [S-02]. 둘째, 정리기의 `index_entries`와 실제 파일 수를 맞춰 본다. 셋째, 실행별 비용을 `usage`로 읽는다 [S-05]. 넷째, memory version을 감사한다. 30일 뒤에는 삭제될 수 있어 API로 내보낸다 [S-06]. 다섯째, 비밀값이 들어가면 파일을 고치고 해당 버전을 redact한다 [S-02][S-06].

한 가지 더 있다. 실패한 밤은 다음 밤에 같은 세션을 다시 가져가고, 실행 중이던 세션은 건너뛴 채 되돌아보지 않는다 [S-02][S-04]. 주간 일정으로 바꾸면 처음 한 번은 `COOKBOOK_SINCE`를 직접 줘야 한다 [S-02].

## 9. 한계와 미해결 문제

### 9.1 근거의 한계

- 모든 정량 수치가 Anthropic 자체 실행이다 [S-01][S-02].
- 예제는 합성 프로젝트 하나이고 단일 실행이다 [S-02].
- 사실 보존율·평가셋·표본 수가 Insufficient evidence다 [S-01].

### 9.2 기술 자체의 한계

- 메모리는 트랜스크립트만큼만 좋다. 마지막 트랜스크립트 이후의 변화는 모른다 [S-01].
- 비신뢰 입력은 store 내용을 바꾸고 예산을 쓰게 할 수 있다. store 일부를 시스템 프롬프트에 넣으면 모든 세션을 조종할 수 있다 [S-01].
- 쿡북 야간 실행은 기본적으로 사람 검토가 없어 나쁜 트랜스크립트가 다음 아침 에이전트에 닿는다 [S-01].
- ZDR·HIPAA 비대상이며 트랜스크립트는 삭제 전까지 남는다 [S-11].
- 메모리당 100 kB, store당 10,000개, 세션당 store 8개라는 한도가 있다 [S-06].

### 9.3 미해결 질문

1. 정리 뒤 사실 보존율과 오류 교정률은 얼마인가.
2. 공식 Dreams와 쿡북 구현은 같은 입력에서 품질과 비용이 어떻게 다른가.
3. 제자리 야간 갱신에서 주입된 항목을 어떻게 탐지하는가.
4. store가 10,000개 한도에 가까워지면 정리기의 병합이 안정적인가.
5. 프롬프트 규율만으로 동시 쓰기 충돌을 얼마나 막는가. 충돌 빈도 수치는 원문에 없다.

## 10. 결론과 시사점

기술적 위치는 이렇게 판정한다. 쿡북 구현은 새 알고리즘이 아니다. 오프라인 정리라는 방향은 reflection과 Sleep-time compute의 연장이고, Verify 단계는 기존 기법에 검증 지시를 더한 조합이다 [추론]. 새로운 부분은 실행 방식이다. lead가 워크플로 코드를 쓰고 서버가 병렬 run으로 돌려, 트랜스크립트 수에 맞춰 분석기를 늘린다 [S-07][S-02]. 기여는 이 실행 틀과 권한 축소 설계의 구체 예다. 한계는 품질 수치가 없다는 점이다.

권고는 조건별이다.

- 에이전트가 세션을 반복해 쓰고 같은 실수를 다시 겪는다면, 소량 세션으로 먼저 돌려 본다. 공식 문서도 소량으로 시작해 품질을 본 뒤 키우라고 한다 [S-05]. 접근 권한이 있으면 공식 Dreams로 입력 store를 보존한 채 결과를 읽어 본다.
- 야간 제자리 갱신은 검토 단계를 만든 뒤에 켠다. 새 store에 먼저 쓰고 읽은 다음 에이전트를 옮기는 쿡북의 안내를 따른다 [S-01].
- 소비 에이전트는 `read_only` 마운트로 붙인다. 비신뢰 입력이 있으면 store 내용을 시스템 프롬프트에 넣지 않는다 [S-01][S-06].
- ZDR·HIPAA 요구가 있으면 도입을 보류한다 [S-11].
- 이 리포트의 비용 수치로 예산을 정하지 않는다. 사전 추정을 읽고 한도를 정하되, 긴 트랜스크립트에서는 추정이 크게 빗나갈 수 있다 [S-01].

향후 방향은 원문 범위에서만 말한다. 쿡북은 `INSTRUCTIONS`로 도메인에 맞추고 보안 점검 쿡북과 연결하라고 안내한다 [S-02]. 그 이상의 로드맵은 Insufficient evidence다.

## 출처

- S-01. Dreaming with a dynamic workflow (Cookbook) — Anthropic, Brad Abrams, 2026-11-02. [원문](https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow)
- S-02. CMA_dreaming_with_a_dynamic_workflow.ipynb — Anthropic. [원문](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/CMA_dreaming_with_a_dynamic_workflow.ipynb)
- S-03. 쿡북 프롬프트(lead_system, analyzer_system, organizer_system, work_request) — Anthropic. [원문](https://github.com/anthropics/claude-cookbooks/tree/main/managed_agents/example_data/memory_distill/prompts)
- S-04. memory_distill_utils.py·dreaming_nightly.py — Anthropic. [원문](https://github.com/anthropics/claude-cookbooks/tree/main/managed_agents)
- S-05. Dreams (research preview) — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/dreams)
- S-06. Using agent memory — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/memory)
- S-07. Multiagent orchestration, Dynamic workflows — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration)
- S-08. Workflow runs — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/workflow-runs)
- S-09. Session budgets — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/budgets)
- S-10. Environments — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/environments)
- S-11. API and data retention — Anthropic 문서. [원문](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
- S-12. Managed Agents overview — Anthropic 문서. [원문](https://platform.claude.com/docs/en/managed-agents/overview)
- S-13. New in Claude Managed Agents: dreaming, outcomes, and multiagent orchestration — Anthropic. [원문](https://claude.com/resources/articles/new-in-claude-managed-agents)
- S-14. Anthropic releases dreaming, outcomes, and multiagent orchestration for Claude Managed Agents — 9to5Mac, 2026-05-07. [원문](https://9to5mac.com/2026/05/07/anthropic-updates-claude-managed-agents-with-three-new-features/)
- S-15. Sleep-time Compute: Beyond Inference Scaling at Test-time — Lin 외, 2025-04-17. [원문](https://arxiv.org/abs/2504.13171)
- S-16. MemGPT: Towards LLMs as Operating Systems — Packer 외, 2023-10-12. [원문](https://arxiv.org/abs/2310.08560)
- S-17. Generative Agents: Interactive Simulacra of Human Behavior — Park 외, 2023-04-07. [원문](https://arxiv.org/abs/2304.03442)

조사 범위: 2026-11-07 기준, 요청 쿡북·노트북·보조 파일·Anthropic 공식 문서·발표 기사·선행 논문 3편의 원문을 내려받아 확인했다. 정독 17건. 노트북은 전문, 문서는 관련 절과 grep으로 확인했다. 제외: 시장 신호 기사, 원문을 열지 못한 자료. `[계산]` 6건. 직접 재현은 하지 않았다. 개정 이력: 2026-11-07 초판.

## 부록

### A. 시간선

| 날짜 | 사건 | 근거 |
|---|---|---|
| 2026-05-07 | 9to5Mac이 Managed Agents의 dreaming(research preview) 발표를 보도 | [S-14] |
| 2026-10-30 | 쿡북 노트북의 예제 실행 로그 시각(records 폴더 이름) | [S-02] |
| 2026-11-02 | 쿡북 게시 | [S-01] |
| 2026-11-07 | 이 리포트 기준일 | 작성팀 |

### B. 용어 풀이

- dream: 공식 문서에서 memory store 하나와 세션 1~100개를 입력받는 비동기 작업 [S-05].
- memory store: 세션에 디렉터리로 마운트되는 텍스트 문서 모음 [S-06].
- memory version: 메모리 변경마다 생기는 불변 기록. 30일 보존 [S-06].
- dynamic workflow: 에이전트가 쓴 프로그램을 서버가 단계별로 실행하는 방식 [S-07].
- workflow run: 서버가 백그라운드로 실행하는 워크플로 한 번의 실행 [S-08].
- predefined agent: 미리 만들어 `predefined_agents`에 버전과 함께 등록한 에이전트 [S-07].
- 트랜스크립트: 세션의 요청·도구 호출·결과·결론을 순서대로 적은 기록 [S-02].
- list price: 공개 목록 가격. 세션 예산은 이 가격으로 집행한다 [S-09].
- MOVED TO 스텁: 병합된 파일 자리에 남기는 "MOVED TO [[slug]]" 한 줄 파일 [S-03].
- ZDR: 제로 데이터 보존. Managed Agents는 비대상이다 [S-11].

### C. 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "Claude dreaming은 메모리 정리를 워크플로 프로그램으로 옮겼다: 트랜스크립트 1개에 분석기 1개, 마지막에 정리기 1회". aboutcorelab 기술 리서치, 2026-11-07.
```

### D. 주장 등급 정의

| 등급 | 뜻 |
|---|---|
| `[발표]` | 회사·저자의 1차 문서에 있는 사실 |
| `[제3자]` | 저자와 독립된 주체의 관찰·측정 |
| `[해석]` | 외부 분석가의 해석 |
| `[추론]` | 출처가 직접 말하지 않는 작성팀 판단 |
| `[계산]` | 산식과 입력 출처를 공개한 작성팀 계산 |

### E. seed 항목 확인 결과

| seed 항목 | 결과 | 근거 |
|---|---|---|
| agent_toolset_20260401 | 확인 | [S-02] Cell 20, [S-07] |
| multiagent_20261001 | 확인 | [S-02] Cell 20, [S-07] |
| 환경 networking limited | 확인 | [S-02] Cell 22, [S-10] |
| 세션 예산 max_list_cost | 확인(미국 센트 문자열) | [S-02] Cell 22, [S-09] |
| groupSize=20, step.parallel | 확인(lead가 쓴 코드) | [S-02] Cell 24 |
| 세션당 트랜스크립트 500개 | 확인(마운트 파일 한도) | [S-01], [S-04] |
| 동시 워크플로 스레드 64 | 확인(run당) | [S-08] |
| memory version 30일 | 확인 | [S-06] |
| 세션 실행 $0.08/시간 | 확인(쿡북 서술·헬퍼 상수) | [S-02], [S-04] |
| RUN_TIMEOUT_MINUTES=180 | 확인(노트북 대기 시간, 30분 유예 추가) | [S-02] Cell 16 |

<!-- nav-start -->
---

← [이전 2026-10-22](<20261022-AI-기술리서치-reason-network-p2p>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-12-02](<20261202-AI-기술리서치-anthropic-knowledge-wiki-managed-agents>) →
<!-- nav-end -->
