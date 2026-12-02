# Anthropic knowledge-wiki는 문서 읽기를 구축 시점의 한 번으로 옮겼다: 구축 $16, Haiku 위키 답변은 Sonnet 원문 검색의 1/15 비용

*📅 2026-12-02 · 🔖 claude-managed-agents, knowledge-wiki, dynamic-workflow, llm-wiki, agentic-retrieval*

---

> 벤더 벤치마크 21문항에서 Haiku 5.5 위키 91.9 ± 0.7점·답변당 $0.0056, Sonnet 5.5 원문 검색 92.8 ± 0.5점·$0.086 [S-02]. 1/15 중 약 13배는 모델 교체에서, 약 1.2배만 위키에서 나온다 [계산].

기준일 2026-12-02 · 분석 대상: anthropics/claude-quickstarts `managed-agents/knowledge-wiki`(commit 4a4224b, 2026-11-06) [S-01] · 정독 출처 11건(저장소 README·노트북·프롬프트·유틸리티·git 이력, Managed Agents 문서 3건, Karpathy gist, 내부 llm-wiki-project) · 리포트 유형: 발표 분석

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261202/20261202_tech-research_architecture_01.webp" alt="How it works: build the wiki, then ask it read-only" /><br />
<figcaption><p><sub>▲ How it works: 위키를 구축한 뒤 읽기 전용으로 질의한다 · 출처: <a href="https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki">Anthropic claude-quickstarts (MIT)</a></sub></p></figcaption>
</figure>

## 1. 요약

knowledge-wiki quickstart는 문서 묶음을 한 번 읽어 출처와 시점이 붙은 마크다운 위키로 만드는 구현 예제다. 에이전트는 그 위키를 읽기 전용으로 질의한다 [S-01][발표]. 구축은 Managed Agents 세션 하나가 dynamic workflow 하나를 실행하는 방식이다. lead 에이전트(Claude Sonnet 5.5)가 워크플로를 쓰고, extractor·resolver·analyzer·organizer(모두 Claude Haiku 5.5)가 단계마다 일한다 [S-02][S-03]. Karpathy의 LLM Wiki는 구현을 에이전트에 맡기는 아이디어 파일이고 소스를 한 번에 하나씩 넣는다 [S-10]. 이 예제는 배치 병렬 빌드, 사실 줄마다 붙는 출처·날짜, 원문으로 위키를 다시 점검하는 분석 단계를 실행 가능한 프롬프트로 공개한다 [S-02][S-03]. 벤더 벤치마크에서 Haiku 위키는 92.8점의 Sonnet 원문 검색에 0.9점 뒤지고 답변당 비용은 1/15다 [S-02][발표]. 한계는 독립 재현이 없고, 정답지와 채점 하네스가 폴더에 없으며, 구축 비용이 코퍼스 크기에 비례한다는 점이다. 디렉터리의 최초 추가일은 2026-08-03이고 현행 설계는 2026-11-06에 다시 만들어졌다 [S-06][발표].

### 핵심 발견

1. **구축 비용의 72%는 분석 단계가 쓴다.** 기록 실행의 list 합계 $16.03 중 analyzer 25개가 $11.50, extractor 25개가 $3.50이다. analyzer 입력은 133,012,585 토큰으로 코퍼스(약 788,835 토큰)의 약 169배다 [S-02][계산].
2. **"1/15"의 대부분은 위키가 아니라 모델 교체에서 나온다.** 같은 Haiku로 원문을 검색하면 $0.0066이고 위키는 $0.0056이다. 위키가 같은 모델에서 줄이는 비용은 약 15%이고, 점수는 88.9에서 91.9로 3.0점 오른다 [S-02][계산].
3. **손익분기 약 240 질문은 산술로 재현된다.** $19 ÷ ($0.086 − $0.0056) = 약 236이다. 기록 노트북은 6문항 평균으로 244를 낸다 [S-02][계산]. 비교 대상이 같은 Haiku의 원문 검색이면 비용만으로는 약 19,000건이 필요하다 [계산].
4. **사실 줄마다 `[source | as-of]`가 붙고 충돌은 CONFLICT로 남는다.** 가격 질문의 위키 답은 $44.00이 $46.50으로 대체된 경로를 출처와 날짜로 보고했다. 자사주 매입 질문에서는 주식 수와 현금이 맞지 않는다는 CONFLICT를 함께 보고했다 [S-02][발표].

표 1. 핵심 수치 (작성팀 정리)

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| 구축 비용 | $16.02, 약 17분 | core 티어 문서 8건+합성 2건, 25 배치, 세션 list, 기록 실행 [S-02] |
| 벤치마크 점수 | 91.9 ± 0.7 대 92.8 ± 0.5 | Haiku 5.5 위키 대 Sonnet 5.5 원문, 21문항, 판정 모델 2개, 27 실행 [S-02] |
| 답변당 비용 | $0.0056 대 $0.086 | list price, 약 1/15 [S-02] |
| 손익분기 | 약 240 질문 | 구축 평균 $19, 위 두 구성 비교 [S-01][S-02] |
| 최초 추가일 | 2026-08-03 | commit 40a7a14, 현행 설계는 2026-11-06 [S-06] |

## 2. 서론: 문제 정의와 이 리포트의 범위

에이전트가 문서를 검색해 답하면 질문마다 처음부터 다시 읽는다. 문서 사이의 사실은 한 구절에 들어 있지 않다. 같은 이름의 지표 두 개, 이름이 셋인 한 회사, 뒤 공시가 뒤집은 숫자가 그 예다 [S-01][발표]. knowledge-wiki는 이 대조를 구축 시점에 한 번 끝내 두는 설계다.

리포트가 답하는 질문은 여섯 가지다. 위키는 어떻게 만들어지는가. 출처와 시점은 어떻게 붙는가. 질의 경로는 왜 읽기 전용인가. 벤치마크는 무엇을 근거로 하는가. Karpathy 패턴과 무엇이 다른가. 어떤 한계가 있는가. 형제 쿡북인 Dreaming with a dynamic workflow의 lead·analyzer·organizer 구조와 CONFLICT 처리는 작성팀의 2026-11-07 리포트에서 다뤘다. 이 리포트는 겹치는 부분을 짧게 참조하고 knowledge-wiki에서 새로 나온 부분에 분량을 쓴다.

범위는 저장소 파일과 공식 문서까지다. 직접 재현은 하지 않았다(`--repro` 미지정). 노트북의 저장된 출력은 2026-11-01에 기록한 실제 실행이다 [S-02][S-05]. 주장 등급 정의는 부록 D에 있다.

## 3. 배경과 선행 기술

### 3.1 정의 삼각측량

Karpathy는 LLM이 "incrementally builds and maintains a persistent wiki"를 둔다고 쓴다. 이 위키는 원본과 사용자 사이에 놓인 상호 연결된 마크다운 모음이다 [S-10][발표]. Anthropic README는 코퍼스를 한 번 읽어 memory store의 마크다운으로 만든다고 쓴다. 모든 사실에 출처가 붙고, 문서 간 충돌과 대체된 수치는 그대로 남는다 [S-01][발표]. Managed Agents 문서는 memory store를 세션에 마운트되는 텍스트 문서 모음으로 정의한다 [S-07][발표]. 표현은 달라도 세 정의의 공통점은 셋이다. 위키는 질의 때가 아니라 그 전에 만들어진다. 노드는 사람이 읽을 수 있는 마크다운이다. 유지보수는 LLM이 맡는다.

### 3.2 스택 위치

표 2. knowledge-wiki가 놓이는 계층 (작성팀 정리)

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 지식 표현 | 원문 청크나 원문 파일 그대로 | 엔티티·관계·지표·열린 질문 노드, 위키링크로 연결 | [S-02] Cell 12 |
| 저장소 | 벡터 색인이나 파일 디렉터리 | Managed Agents memory store, 쓰기마다 불변 버전 | [S-07] |
| 구축 실행 | 사람이 한 소스씩 ingest | lead가 쓴 워크플로 run이 배치를 병렬 처리 | [S-08][S-09] |
| 질의 | 질문마다 원문 검색 | 위키만 읽는 에이전트, read_only 마운트 | [S-02] Cell 29 |

### 3.3 접근 유형과 선행 기술

같은 문제인 "반복 질의 비용과 문서 간 모순"을 푸는 접근은 세 유형이다. 분류 기준은 지식을 언제 누가 합치는가다.

표 3. 반복 질의 접근 유형 (작성팀 정리)

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 질의 시점 합성 | 질문마다 원문을 검색하고 읽어 답한다 | 노트북의 baseline analyst(Sonnet 5.5, 원문 store) | [S-02] Cell 37 |
| 대화형 증분 위키 | 사람이 소스를 하나씩 넣고 요점을 확인하며 위키를 키운다 | Karpathy LLM Wiki | [S-10] |
| 배치 구축 위키 | 문서 묶음 전체를 병렬 에이전트가 한 번에 위키로 만든다 | knowledge-wiki | [S-01][S-02] |

Karpathy 패턴의 한 소스는 위키 10~15 페이지를 건드리고, 약 100 소스 규모에서는 index.md만으로 잘 동작한다 [S-10][발표]. 그 밖의 구축 절차는 gist가 정하지 않는다("intentionally abstract"). knowledge-wiki는 그 빈칸을 한 코퍼스의 프롬프트와 스키마로 채운다 [S-10][해석].

## 4. 아키텍처와 작동 원리

### 4.1 에이전트 구성

빌드는 세션 하나, 메시지 하나, 워크플로 run 하나다. 일하는 에이전트 네 종류는 미리 만들어 두고(predefined agent), lead는 이 네 종류만 호출한다. 인라인 에이전트와 서브에이전트는 꺼 둔다 [S-02][S-08].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261202/20261202_tech-research_architecture_02.webp" alt="The workflow: extract, resolve, analyze, organize phases in one session" /><br />
<figcaption><p><sub>▲ 워크플로 phase 순서: Extract, Resolve, Analyze, Organize · 출처: <a href="https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki">Anthropic claude-quickstarts (MIT)</a></sub></p></figcaption>
</figure>

표 4. 에이전트 구성 (출처: [S-02] Cell 5·12·16·20, 작성팀 정리)

| 에이전트 | 모델 | 도구 | 기록 실행의 수 | 하는 일 |
|---|---|---|---|---|
| wiki-builder (lead) | Sonnet 5.5 | read, glob | 1 | 메시지에서 워크플로를 쓰고 시작해 JSON 한 줄로 보고 |
| wiki-extractor | Haiku 5.5 | read, write, edit, glob, grep | 25 | 배치 하나를 끝까지 읽고 스키마대로 위키에 파일링 |
| wiki-resolver | Haiku 5.5 | 위와 같음 | 1 | 열린 질문 최대 10개를 위키, 문서 순으로 확인해 해결하거나 해결 불가로 표시 |
| wiki-analyzer | Haiku 5.5 | 위와 같음 | 25 | 배치를 위키와 대조해 검증하고 빠진 것을 추가 |
| wiki-organizer | Haiku 5.5 | 위와 같음 | 1 | 중복 병합, 링크 재지정, `_index.md`·`escalations.md` 정리 |

### 4.2 lead가 쓰는 워크플로와 실패 규칙

사용자 메시지는 목표, 배치 디렉터리 25개, 에이전트별 한 문장, "Run this as one workflow run"으로 끝난다 [S-02] Cell 18. lead는 이 메시지에서 phase 네 개짜리 워크플로를 쓴다. Extract는 `step.parallel`로 배치마다 extractor를 띄운다. Resolve, Analyze, Organize가 차례로 이어진다 [S-02] Cell 24. 기록 실행은 스레드 25개를 12초에 모두 시작했고 run은 987초에 completed로 끝났다 [S-02] Cell 20.

실패 규칙은 lead의 시스템 프롬프트에 고정돼 있다. extractor나 analyzer가 실패하면 한 번 더 시작한다. 또 실패하면 기록하고 계속한다. 다만 추출하지 못한 배치가 있으면 이후 phase 전에 run을 끝낸다. 일부 문서만 읽은 위키는 빠진 문서가 아무 말도 하지 않은 것처럼 답하기 때문이다 [S-03][발표].

### 4.3 스키마: 출처와 시점 모델

스키마는 store의 첫 memory인 `/_schema.md`로 심어진다. 모든 에이전트가 같은 규칙을 읽고, 아무도 수정하지 못한다 [S-02] Cell 12. 본문의 사실 한 줄은 반드시 `[source: <doc> | as-of: <date>]`로 끝나고, 다른 엔티티는 `[[wikilink]]`로 잇는다.

시점은 두 층이다. 사실 줄의 `as-of`는 출처 문서의 날짜다. 사실이 참이 된 날이 아니라 그 문서가 말한 날이므로 [해석], 같은 값이 여러 문서에 있으면 줄이 여러 개가 된다. 관계 파일(`relations/<doc>.md`)의 한 줄에는 `valid_from`과 `valid_to`가 있다. extractor 프롬프트는 뒤 문서가 앞 사실을 대체하면 옛 사실을 지우지 않고 `valid_to`로 닫고 새 사실을 `valid_from`으로 추가하라고 지시한다 [S-02] Cell 12.

충돌은 세 방식으로 남는다. analyzer는 새 관찰이 옛 값을 이기게 하되 옛 값을 "was X until <date>"로 보존한다. 사람이 기록한 결정과 에이전트의 추론이 부딪히면 "CONFLICT: ..."에 양쪽 출처와 날짜를 적는다 [S-03][발표]. 노드가 8,000자를 넘으면 정리 단계가 맨 위에 `## Current picture`(최대 30줄)를 만들고, CONFLICT와 대체된 값을 줄마다 요약한다 [S-02] Cell 12·16.

### 4.4 검증 에이전트

검증은 두 곳에서 일어난다. resolver는 extractor가 남긴 열린 질문을 상한 10개까지 처리한다. 위키 안에서 답을 찾고, 없으면 원문을 읽고, 그래도 없으면 `CONFIRMED UNRESOLVABLE`로 표시하고 요청할 문서를 적는다 [S-02] Cell 12. 기록 실행은 9개를 해결하고 1개를 해결 불가로 표시했으며 303개를 열린 채 남겼다 [S-02] Cell 20.

검증 에이전트의 중심은 analyzer다. 배치 디렉터리를 처음부터 끝까지 읽고 관련 위키 파일을 읽은 뒤 위키의 주장을 원문 증거와 맞춘다. 원문이 모든 사실의 진실 기준이다. 입력에 증거가 없으면 그대로 두고, 모순이면 고치거나 표시하며, 근거가 흐리면 주장을 낮춘다 [S-03][발표]. 노트북은 에이전트의 말이 아니라 플랫폼 기록으로 실행을 점검한다. 대상은 phase 순서, 스레드 버전, 배치별 읽기, 오류 없음이다. lead가 다시 출력한 워크플로가 기록과 다르면 기록이 이긴다 [S-04][S-05][발표].

### 4.5 질의 경로와 되돌려 쓰기

analyst는 질문마다 새 세션을 열고 위키를 `read_only`로 마운트한다. 읽는 순서도 고정이다. `_index.md` 앞 60줄의 "Where to start"로 파일을 고르고, 그 파일의 앞 60줄(Current picture)을 읽고, 필요하면 검색한다. 위키에 답이 없으면 "Not in the wiki"와 필요한 문서를 적는다 [S-02] Cell 30. 읽기 전용은 쓰기가 파일시스템에서 거부되는 `access` 설정으로 강제된다 [S-07][발표].

쓰지 못하게 한 이유를 노트북은 이렇게 밝힌다. 질의 때의 추측이 다음 analyst의 사실이 되기 때문이다 [S-02] Cell 29. 되돌려 쓰려면 analyst의 트랜스크립트를 dreaming 패턴에 위키 복사본(`kw.copy_store`)으로 먹이고, 새 복사본을 읽어 본 뒤 analyst를 옮긴다 [S-02] Cell 43.

### 4.6 작은 예시 하나를 끝까지

질문은 "주당 합병 대가는 얼마이고 과정에서 어떻게 바뀌었는가"다. analyst는 읽기와 검색을 4번 하고 입력 50,760 토큰, 약 $0.003으로 답한다 [S-02] Cell 31. 답은 $46.50을 먼저 말하고, 2024-05-13 합병 계약의 $44.00과 2024-09-09 개정 계약의 $46.50을 각각 출처와 날짜로 붙인다.

그림 1. 구축과 질의의 데이터 흐름 (작성팀 작성, 구성요소 출처 [S-02][S-03][S-07])

```text
[문서 배치 25개: /mnt/session/uploads/corpus/batch-NN, read-only]
        |
 lead(Sonnet 5.5): 메시지 -> 워크플로 코드 -> run 시작
        |
 Extract  x25 (병렬)  --쓰기-->  [memory store = 위키, read_write]
 Resolve  x1                      _schema.md / _index.md / escalations.md
 Analyze  x25 (병렬, 원문 재대조)  entities/ relations/ metrics/ open_questions/
 Organize x1 (단독)
        |
 JSON 보고

[질문 1건] -> 새 세션 -> 위키 read_only 마운트 -> deal-analyst(Haiku 5.5) -> 인용 답
```

표 5. 공개 범위 (작성팀 정리)

| 항목 | 상태 | 근거 |
|---|---|---|
| 노트북·프롬프트·유틸리티·스키마 전문 | 공개(MIT) | [S-01][S-02] |
| 벤치마크 21문항과 정답지 | 폴더에 없음 | [S-02] Cell 2 |
| 판정 모델 2개의 이름과 채점 하네스 | 폴더에 없음 | [S-02][S-04] |

## 5. 핵심 기술과 설계 결정

표 6. 설계 결정별 효과와 대가 (출처: 각 행 근거, 작성팀 정리)

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| 한 번 구축하고 읽기 전용으로 질의 | 문서를 구축 때 한 번 읽고 질문 세션은 위키만 마운트 | Haiku 위키 $0.0056, 원문 Haiku $0.0066, 점수 +3.0 | 새 문서는 새 빌드가 필요 | [S-02] |
| 사실 줄마다 출처·날짜 | `[source \| as-of]`를 줄 끝에 강제 | 답에 출처와 날짜가 그대로 인용됨 | 줄이 길어지고 페이지가 커짐 | [S-02] Cell 12 |
| 옛 값을 `valid_to`로 닫음 | 삭제 대신 닫고 새 사실을 추가 | $44.00이 대체된 값으로 보고됨 | 닫는 정확도는 측정되지 않음 | [S-02] Cell 12·31 |
| 문서별 쓰기 경로 + 공유 엔티티 노드 | relations·metrics·open_questions는 문서 slug 아래에만 쓴다 | 구조 파일의 덮어쓰기를 막음 | 공유 엔티티 줄의 약 5%가 유실 | [S-01][S-02] |
| analyzer가 원문으로 재검증 | 배치마다 analyzer가 위키와 원문을 대조 | 누락 보충, 모순 표시 | 구축 비용의 약 72% | [S-02] Cell 22 |

### 5.1 시점과 충돌을 구축 때 풀어 두는 이유

원문 검색 에이전트는 두 EBITDA 수치를 질문마다 다시 만난다. 위키는 이를 한 번 풀어 둔다. 스키마가 서로 다른 기준의 수치를 합치지 못하게 하므로 위키는 보고치 $235.4M과 신용계약 기준 추정 약 $252M을 각자의 기준과 출처로 따로 가진다. analyst는 두 값이 비교할 수 없다고 답하고, 후자에는 확인할 정의 문서(신용계약 1.1절)가 코퍼스에 없다고 짚었다 [S-02] Cell 32. 대가는 extractor의 규칙 의존이다 [해석].

### 5.2 동시 쓰기와 비용 구조

extractor 25개가 같은 엔티티 노드에 동시에 쓴다. 스키마는 relations·metrics·open_questions를 문서 slug 아래 한 에이전트만 쓰게 하고, 에이전트는 쓴 뒤 다시 읽어 병합한다 [S-03]. 그래도 가장 바쁜 엔티티 페이지 줄의 약 5%가 유실된다 [S-01]. 빌드 세션의 memory version 1,096개 중 884개가 수정이므로 파일 하나가 평균 5.2번 쓰였다 [S-02][계산].

비용은 입력 재전송에서 나온다. analyzer 25개의 입력은 133,012,585 토큰, extractor 25개는 57,666,556 토큰이다 [S-02] Cell 22. 코퍼스는 약 788,835 토큰이므로 입력 합계는 코퍼스를 한 번 읽는 양을 크게 넘는다. 요청마다 컨텍스트가 다시 전송되는 구조에서 나온 배율로 본다 [추론].

```text
[계산] 분석 단계 비중 = 11.50 / 16.03 = 0.717 (list, 에이전트별 합 $16.03)  (입력: [S-02] Cell 22)
[계산] analyzer 입력 배율 = 133,012,585 / 788,835 = 168.6 ;  extractor = 57,666,556 / 788,835 = 73.1  (코퍼스 토큰: [S-02] Cell 16)
[계산] list 대 priced = 16.03 / 4.39 = 3.65 (Haiku 5.5 프롬프트 100,000 토큰 초과 요청은 입력 $0.50/100만 토큰, 기본 $0.10)  (입력: [S-02] Cell 22, [S-04])
```

list와 priced가 3.65배 벌어지는 이유는 Haiku 5.5의 장문 프롬프트 요금이다 [S-04][발표]. 위키 질의 6건 중 입력이 100,000 토큰을 넘은 2건은 $0.006~$0.007로 나머지보다 비쌌다 [S-02][계산].

## 6. 기술적 차별점: 선행 기술 대비

표 7. 선행 기술 대비 차별점 (작성팀 정리)

| 차별점 | 선행 기술 방식 | 이 기술의 방식 | 효과(수치) | 대가·조건 | 근거 |
|---|---|---|---|---|---|
| 구축 방식 | Karpathy: 소스를 하나씩, 사람이 요점 확인 | 배치 25개를 병렬 에이전트가 한 번에 구축 | 기록 실행 987초, $16.02 | 사람 검토 단계가 없고 점검은 에이전트·기록 | [S-10][S-02] |
| 사실의 출처·날짜 | 페이지 요약과 인용 달린 답 | 사실 줄마다 `[source \| as-of]` | 답이 줄 단위로 출처를 인용 | extractor 규칙 의존, 줄 증가 | [S-10][S-02] |
| 충돌과 시간 | 주기적 lint가 모순·낡은 주장을 찾음 | 구축 때 CONFLICT 표시, 옛 값은 `valid_to`로 닫음 | 대체된 $44.00과 CONFLICT가 답에 나옴 | 정확도 측정 없음 | [S-10][S-02] |
| 검증 | lint 점검 | analyzer가 배치를 원문으로 재대조, 노트북이 플랫폼 기록으로 점검 | 분석 단계가 비용의 72% | 비용 큼, 사람 승인 없음 | [S-03][S-02] |
| 질의 쓰기 | 좋은 답을 위키에 다시 넣음 | 질의는 읽기 전용, 되돌려 쓰기는 별도 절차 | 질의 추측이 사실이 되는 경로 차단 | 되돌려 쓰는 비용·지연 | [S-10][S-02] |

### 6.1 구축·출처·충돌·검증에서 달라진 점

Karpathy는 소스를 하나씩 넣고 요약을 읽으며 강조점을 안내한다 [S-10][발표]. knowledge-wiki는 사람의 자리에 에이전트 phase를 둔다. 추출 단계는 스레드 25개를 12초에 동시에 시작해 201초에 끝났다 [S-02][계산]. 대가는 사람의 검토 시점이 사라지는 것이다. Karpathy 패턴에도 출처와 모순 표시가 있다 [S-10]. 이쪽은 줄 단위 `[source | as-of]`와 CONFLICT·"was X until"의 쓰는 법을 스키마와 프롬프트로 강제한다 [S-02][S-03]. 다만 `valid_to`는 스키마상 관계 줄에 정의돼 있고 사실 줄에는 `as-of`만 있어서 시점 모델은 문서 날짜 모델에 가깝다 [해석]. Karpathy의 lint는 위키 안의 모순과 고아 페이지를 찾는다. analyzer는 위키 밖의 원문으로 돌아가 위키를 맞추고 빠진 것을 더하며, 이 차이가 비용의 72%를 쓴다 [S-03][계산]. 노트북은 추출·질의·판정·정답지 모두 가끔 거짓 "not disclosed"를 냈다고 밝혀 이 검증이 완전하지 않다고 스스로 쓴다 [S-02] Cell 39 [발표].

### 6.2 회자되는 주장 대 측정된 실제

README는 "within a point of a larger model"와 "about 1/15 of the price"를 앞세운다 [S-01].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261202/20261202_tech-research_architecture_03.webp" alt="Benchmark results: score out of 100 and cost per answer for four analysts" /><br />
<figcaption><p><sub>▲ 벤치마크 결과: 구성 4종의 점수와 답변당 비용 · 출처: <a href="https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki">Anthropic claude-quickstarts (MIT)</a></sub></p></figcaption>
</figure>

표 8. 1/15의 분해 (출처: [S-02] Cell 2, 작성팀 계산)

| 구성 | 점수 | 답변당 비용 | 비교 |
|---|---|---|---|
| Sonnet 5.5 원문 검색 | 92.8 ± 0.5 | $0.086 | 기준 |
| Sonnet 5.5 위키 | 92.6 ± 0.6 | $0.064 | 비용 0.744배, 점수 −0.2 |
| Haiku 5.5 원문 검색 | 88.9 ± 0.6 | $0.0066 | 기준 대비 비용 약 1/13, 점수 −3.9 |
| Haiku 5.5 위키 | 91.9 ± 0.7 | $0.0056 | 기준 대비 비용 약 1/15, 점수 −0.9 |

```text
[계산] 총 배율 = 0.086 / 0.0056 = 15.36
[계산] 모델 교체분 = 0.086 / 0.0066 = 13.03 ;  위키분 = 0.0066 / 0.0056 = 1.18 ;  13.03 × 1.18 = 15.36
[계산] 단가비 = Sonnet 5.5 입력 2.00 / Haiku 5.5 입력 0.10 = 20배 (출력 10.00 / 0.50 = 20배)  (입력: [S-04] PRICES)
```

위키 자체는 같은 모델에서 비용을 15~26% 줄이고(Haiku 0.0066→0.0056, Sonnet 0.086→0.064), 큰 폭은 Sonnet을 Haiku로 바꿔서 나온다 [계산]. 위키의 역할은 그 교체를 점수 손실 0.9점에 묶는 것이다 [S-02]. 신뢰구간 91.9 ± 0.7과 92.8 ± 0.5는 겹친다(91.2~92.6과 92.3~93.3). "within a point"는 이 수치와 일치하지만 동률의 증거는 아니다 [해석].

### 6.3 새 메커니즘인가

네 차별점 중 새 메커니즘은 없다. 구축 방식은 기존 패턴의 자동화, 줄 단위 출처와 충돌 표기는 스키마 구체화, analyzer 재대조는 다단계 에이전트 검증의 추세 연장이다 [추론]. 이 예제의 기여는 이를 한 코퍼스에서 끝까지 돌려 비용·점수·실패 규칙을 측정으로 남긴 데 있다 [해석].

표 9. 선택 가이드 (작성팀 정리)

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 천천히 바뀌는 코퍼스를 반복 질의, 대형 모델 비용이 문제 | knowledge-wiki | 위키가 소형 모델 교체를 점수 −0.9점에 묶음 | [S-02] |
| 질문이 적거나 코퍼스가 자주 바뀜 | 원문 검색 | 손익분기 약 240 질문 전에는 구축이 비쌈, 갱신은 새 빌드 | [S-02] Cell 43 |
| 소규모(약 100 소스)를 사람이 키우며 쓰고 싶음 | Karpathy식 증분 위키 | index.md로 충분, 사람이 요점 확인 | [S-10] |

## 7. 평가와 성능 주장 검증

표 10. 평가 설계 (작성팀 정리)

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| 벤치마크 21문항, 27 실행(정답지 미공개) | 점수(100점 만점, 높을수록 좋음), 답변당 list 비용(낮을수록 좋음) | analyst 모델 2종 × 위키·원문 4구성 | 기본 모델, 이전 문구 프롬프트 | 판정 모델 2개(이름 미기재), 95% 구간 | Anthropic(벤더 자체 평가) | [S-02] Cell 2·39 |
| held-out 6문항(조회 3, 교차 문서 3) | 토큰 가격, list 비용, 읽기 수, 답 내용 | Haiku 위키 대 Sonnet 원문 | 질문당 위키 $2·원문 $10 상한 | 사람이 읽는 답, 정답 요소는 셀 주석 | Anthropic(벤더 자체 평가) | [S-02] Cell 37·38 |

벤치마크는 위키의 효과를 구성별로 분해한다. Haiku는 위키에서 약 3점을 얻고 Sonnet은 위키 유무와 점수가 같다 [S-02][발표]. 판정 모델별로 Haiku 위키는 93.7과 90.2, Sonnet 원문은 94.5와 91.1이다. 두 판정의 평균은 91.95와 92.8로 요약 수치와 맞고, 두 판정 모두 Haiku 위키가 0.8~0.9점 낮다 [S-02][계산].

held-out 6문항에서는 위키가 6문항 모두 더 쌌다. 평균 토큰 가격은 $0.004 대 $0.070, 질문당 차이는 $0.025~$0.154이고 읽기는 위키 2~7번, 원문 3~24번이다 [S-02] Cell 38. 입력 토큰은 위키가 더 많은 문항도 있고(109,977 대 31,657) 위키가 싼 이유는 Haiku의 단가다 [S-02][계산]. 답 내용의 차이는 자사주 매입 질문에서 나왔다. 위키 답은 주식 수와 현금이 맞지 않는 CONFLICT를 보고했고, 원문 답은 $22.17을 보고하고 12월 평균 $28.92를 따로 적었다 [S-02] Cell 37.

### 7.1 확인된 불일치와 해석 한계

README는 기록 실행이 23분 걸렸다고 쓰지만 [S-01], 노트북 출력은 run 987초와 "the pass took 17 minutes"다 [S-02] Cell 20·22. 이유는 원문에 없다. 추정 $25.77은 실제 list $16.02보다 컸다 [S-02] Cell 16·22. 모든 수치가 벤더 자체 평가이고 독립 재현은 없다. 정답지와 채점 하네스가 폴더에 없어 같은 점수를 다시 낼 수 없다 [S-02]. 단일 코퍼스이고 6문항은 표본이라고 노트북이 쓴다 [S-02] Cell 38.

## 8. 구현·재현과 운영 고려사항

### 8.1 공개 자산과 재현

저장소는 MIT다 [S-01]. 코퍼스는 `fetch_data_room.py`가 EDGAR에서 내려받는다. 필요한 것은 Python 3.11 이상, `anthropic` SDK 2.0 이상 3.0 미만, Managed Agents(베타) 접근, `EDGAR_USER_AGENT`다 [S-01][S-05]. 세션은 ZDR·HIPAA 대상이 아니다 [S-07]. `fetch_data_room.py --tier=core` 뒤 노트북을 위에서 아래로 실행하면 되고, 노트북은 구축 전 추정을 출력해 예산(기본 $60) 초과 시 멈춘다 [S-02] Cell 16. 직접 재현은 하지 않았다(`--repro` 미지정).

### 8.2 운영 계산과 한도

```text
[계산] 손익분기(대형 모델 대비) = 19 / (0.086 - 0.0056) = 236.3 질문  (입력: [S-02] Cell 2)
[계산] 손익분기(기록 노트북) = 16.02 / (0.070 - 0.004) = 242.7 질문 ;  플랫폼 계산 244  (입력: [S-02] Cell 38)
[계산] 손익분기(같은 Haiku 원문 대비) = 19 / (0.0066 - 0.0056) = 19,000 질문  (반올림 오차로 범위가 큼)
```

손익분기 약 240은 Haiku 위키가 Sonnet 원문 검색을 대체할 때만 성립한다. 갱신 비용과 세션 시간($0.08/시간)은 계산에 없다 [S-04][해석]. 갱신은 새 빌드 또는 dreaming 패턴이다 [S-02] Cell 43.

한도는 memory 100 kB, store당 10,000개, 세션당 store 8개 [S-07], run당 동시 스레드 64·시작 에이전트 1,000·수명 24시간이다 [S-09]. 기록 실행의 `entities/squarespace.md`는 102,386 bytes로, 100 kB를 1,024바이트로 읽으면 한도 102,400바이트에서 14바이트 아래다 [S-02][계산]. 예산에 닿으면 열린 run이 멈추고 스레드당 요청 한 건만큼 넘을 수 있다 [S-09].

## 9. 한계와 미해결 문제

### 9.1 근거의 한계

모든 수치는 벤더 자체 평가다. 독립 제3자 평가는 0건이다. 판정 모델의 이름, 정답지, 채점 하네스가 폴더에 없다 [S-02]. 벤치마크는 현행과 두 곳이 다른 프롬프트로 실행됐다 [S-02] Cell 39. 코퍼스는 하나이고 법무·지원 문서에서의 측정은 없다.

### 9.2 기술 자체의 한계

- 쓰기 유실: 가장 바쁜 엔티티 페이지의 줄 약 5%가 덮어써진다 [S-01].
- 갱신: 새 문서는 새 빌드가 필요하다 [S-02] Cell 43.
- 부재 판단: 위키 analyst도 위키나 문서에 있는 사실을 놓칠 수 있다. "Not in the wiki"는 원문으로 확인해야 한다 [S-02] Cell 29.
- 주입: 비신뢰 문서가 위키를 바꾸고 예산을 소진시킬 수 있다. 완화책은 도구·네트워크 축소와 버전 롤백이다 [S-02] Cell 10 [발표]. 롤백 전용 엔드포인트는 없고 이전 버전 내용을 다시 쓴다 [S-07].

### 9.3 미해결 질문

1. 같은 설계가 다른 도메인(법무 증거, 제품 문서)에서도 위키 대 원문 점수 차를 유지하는가.
2. `valid_to` 닫기와 CONFLICT 표시의 정확도는 얼마인가.
3. 문서 일부만 추가될 때 증분 갱신 비용은 구축 비용의 몇 배인가.
4. analyzer 비용(72%)을 줄이는 길은 무엇인가. 노트북은 줄이는 설정을 제시하지 않는다.

## 10. 결론과 시사점

knowledge-wiki의 기여는 새 메커니즘이 아니다. Karpathy 패턴을 배치 병렬 워크플로, 줄 단위 출처·날짜, 원문 재검증 단계로 구체화하고 비용과 점수를 함께 측정해 공개한 데 있다 [S-01][S-02][S-10][추론]. 의사결정자에게는 세 조건이 있다. 질문이 약 240건 이상이고, 코퍼스가 천천히 바뀌며, 큰 모델 대신 소형 모델을 쓰려는 경우에만 비용이 맞는다 [S-02][계산]. 이 조건 밖에서는 원문 검색이 더 단순하다. 도입 전에는 자기 질문 세트로 위키와 원문 검색을 각각 3회 이상 돌려 점수와 비용을 직접 재야 한다. 노트북이 같은 권고를 한다 [S-02] Cell 43.

### 10.1 디렉터리 날짜와 4개월 전 게시 댓글

최초 추가 commit은 40a7a14, 2026-08-03이다 [S-06]. 그 판은 Dreaming 연구 프리뷰와 프리뷰 SDK를 요구했고, 질의가 원문 검색보다 약 5배 싸다고 썼다 [S-06][발표]. 현행 판은 2026-11-06 commit 4a4224b(#534)가 dynamic workflow로 다시 만들었다. 1/15, $19, 약 240 질문은 이 판에 있다 [S-06][S-01]. "4개월 전에 올라왔다"는 말은 디렉터리 최초 추가일 기준으로 맞다. 지금 읽히는 설계와 수치는 약 26일 전 판이다 [계산].

### 10.2 llm-wiki-project 적용 검토

llm-wiki-project는 Karpathy 스타일 위키다. 소스 1,863, 엔티티 360, 개념 548, 답변 2페이지이고 raw 마크다운은 약 35.7 MB다(리더가 `ls`와 `wc`로 센 값) [S-11]. 이미 있는 것은 다음과 같다. 페이지별 `last_verified`, 클레임별 `[검증: ...]` 마커, 페이지 단위 `supersedes`와 `contradictions`가 있다. 위키만 근거로 답하는 `wiki_ask.sh`와 검색·조회만 하는 `wiki_mcp_server.py`도 있다 [S-11].

- 사실 줄의 출처+날짜: 사실 줄마다 날짜는 없다. 새 페이지부터 줄 끝 `[source | as-of]`를 `CLAUDE.md` 규칙 한 절로 추가할 수 있다. 기존 908페이지(엔티티·개념) 소급은 LLM 패스가 필요하고 비용을 측정하지 않았다.
- `valid_to` 닫기: 지금은 페이지 단위 대체 사슬이다. 사실 단위로 쓰려면 필드를 정하고 `wiki_lint.py`에 닫힌 사실의 대체 사실 존재 검사를 더해야 한다 [추론].
- 검증 에이전트: 위키 페이지를 raw 원문으로 다시 읽는 패스는 없다. 기록 실행의 analyzer는 코퍼스 MB당 약 $4.17이다.

```text
[계산] analyzer 단가 = 11.50 / 2.761 MB = 4.17 $/MB ;  35.7 MB × 4.17 = 148.7 $  (입력: [S-02] Cell 22·16, raw 35.7 MB: [S-11])
```

이 환산은 선형 가정이고 Haiku 5.5 list(Managed Agents 기준)다. llm-wiki-project는 `claude -p` 구독으로 도는 파이프라인이라 실제 부담과 다르다. 한국어는 토큰당 글자 수가 낮아 비용이 더 클 수 있다 [추론].

- 읽기 전용 질의: `wiki_ask.sh`와 MCP 서버가 이미 읽기 전용이다. `/query`는 고신뢰 답변을 `.staging/answers`에 초안으로 두고 사용자 확인 뒤 올린다. 사람의 확인이 추측의 사실화를 이미 막으므로 추가 비용은 0에 가깝다.

판정: 비용 없이 쓸 수 있는 것은 새 페이지의 줄 단위 출처·날짜와 읽기 전용 유지다. 검증 패스는 약 $149의 일회성 비용이 들고 효과는 이 리포트에서 측정되지 않았다. 도입한다면 raw 일부(최근 30일 소스)로 비용과 수정률을 먼저 재야 한다 [추론].

## 출처

- S-01. knowledge-wiki README · Anthropic, commit 4a4224b(2026-11-06). [원문](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki/README.md)
- S-02. distill_documents_into_knowledge_wiki.ipynb (저장된 출력 = 2026-11-01 기록 실행) · Anthropic. [원문](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki/distill_documents_into_knowledge_wiki.ipynb)
- S-03. prompts/ (lead·analyzer·organizer·baseline) · Anthropic. [원문](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki/prompts)
- S-04. utilities.py (가격표·추정·economics·검사) · Anthropic. [원문](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki/utilities.py)
- S-05. skill.md·CLAUDE.md · Anthropic. [원문](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki/skill.md)
- S-06. knowledge-wiki 디렉터리 git 이력(40a7a14 2026-08-03, 4a4224b 2026-11-06) · Anthropic. [원문](https://github.com/anthropics/claude-quickstarts/commits/main/managed-agents/knowledge-wiki)
- S-07. Using agent memory · Anthropic Managed Agents 문서. [원문](https://platform.claude.com/docs/en/managed-agents/memory)
- S-08. Multiagent orchestration (Dynamic workflows) · Anthropic Managed Agents 문서. [원문](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration)
- S-09. Workflow runs (Limits) · Anthropic Managed Agents 문서. [원문](https://platform.claude.com/docs/en/managed-agents/workflow-runs)
- S-10. LLM Wiki (idea file) · Andrej Karpathy, 2026-04-04. [원문](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- S-11. llm-wiki-project CLAUDE.md와 scripts · 어바웃코어랩 내부 자료, 읽기만 수행.

조사 범위: 기준일 2026-12-02. 저장소는 git clone으로 전체를 읽었다. Managed Agents 문서 3건과 gist는 원문을 내려받아 대조했다. 정독한 출처 11건, `[계산]` 산식 블록 10건. 직접 재현은 하지 않았다. arXiv 논문 수집은 하지 않았다. 독립 제3자 평가는 찾지 못했다. Threads 게시물과 댓글은 출처로 쓰지 않았다. 개정 이력: 2026-12-02 최초 작성.

## 부록

### A. 시간선

| 날짜 | 사건 | 근거 |
|---|---|---|
| 2026-04-04 | Karpathy LLM Wiki gist 생성(리비전 2026-10-16) | [S-10] |
| 2026-08-03 | knowledge-wiki 디렉터리 최초 추가(commit 40a7a14, Dreaming 프리뷰 기반) | [S-06] |
| 2026-09-22~10-23 | 에이전트 태그, 모델·SDK 고정 갱신 | [S-06] |
| 2026-11-01 | 현행 노트북 기록 실행(위키 디렉터리 이름의 날짜) | [S-02] |
| 2026-11-06 | dynamic workflow로 재구축(commit 4a4224b, #534) | [S-06] |

### B. 용어 풀이

- memory store: 세션에 마운트되는 텍스트 문서 모음. 쓰기마다 불변 버전이 생긴다 [S-07].
- dynamic workflow: 에이전트가 쓰는 프로그램으로 여러 에이전트를 phase로 돌리고 서버가 백그라운드 run으로 실행한다 [S-08].
- predefined agent: 모델·프롬프트·도구를 미리 정해 만들어 둔 에이전트 [S-08].
- extractor, resolver, analyzer, organizer: 추출, 열린 질문 해결, 원문 재대조, 정리를 맡는 에이전트 이름이다 [S-02].
- as-of / valid_to: 출처 문서의 날짜 / 관계 줄에서 옛 사실을 닫는 날짜 [S-02].
- CONFLICT: 두 출처가 양립하지 않을 때 양쪽을 남기는 표기 [S-03].
- list price: 플랫폼이 공개 단가로 계량한 비용 [S-02].
- 손익분기: 구축 비용 ÷ 질문당 절감액 [S-04].
- ZDR: 데이터 보존 제로 옵션 [S-07].

### C. 인용 방법

어바웃코어랩 AI 리서치팀 (2026). "Anthropic knowledge-wiki는 문서 읽기를 구축 시점의 한 번으로 옮겼다: 구축 $16, Haiku 위키 답변은 Sonnet 원문 검색의 1/15 비용". aboutcorelab 기술 리서치, 2026-12-02.

### D. 주장 등급 정의

| 등급 | 뜻 |
|---|---|
| [발표] | 회사·저자의 1차 발표(저장소·문서·gist) |
| [제3자] | 독립 주체의 관찰(이 리포트에는 없음) |
| [해석] | 작성팀의 해석(출처가 직접 말하지 않는 풀이) |
| [추론] | 작성팀 추론 |
| [계산] | 작성팀 계산(산식과 입력 출처 공개) |

### E. seed 항목 확인 결과

| seed 주장 | 결과 | 근거 |
|---|---|---|
| Haiku 5.5 위키 91.9 ± 0.7 대 Sonnet 5.5 원문 92.8 ± 0.5 | 확인 | [S-02] Cell 2 |
| 답변당 $0.0056 대 $0.086, 약 1/15 | 확인(0.086/0.0056 = 15.4) | [S-02] |
| 21문항, 27 실행, 판정 모델 2개 | 확인(판정 모델 이름은 원문에 없음) | [S-02] Cell 2 |
| 구축 평균 약 $19 | 확인($4 추출 + $15 정리, 기록 실행은 $16) | [S-02] |
| 손익분기 약 240 질문 | 확인(산술 236, 6문항 기준 244) | [S-02][계산] |
| 8 filings, 23분, 약 $16, 예산 상한 | 부분 확인. 8 filings·$16·예산 상한은 확인. 23분은 README 서술이고 노트북 출력은 17분 | [S-01][S-02] |
| 4개월 전 게시 | 최초 추가 2026-08-03은 맞음. 현행판은 2026-11-06 | [S-06] |
| Karpathy 비교표(작성자 정리) | 저장소에 Karpathy 언급 없음. 비교는 이 리포트가 gist와 직접 대조 | [S-10] |

<!-- nav-start -->
---

← [이전 2026-11-07](<20261107-AI-기술리서치-claude-managed-agents-dreaming-dynamic-workflow>) · [기술 리서치 아카이브](아카이브-기술리서치)
<!-- nav-end -->
