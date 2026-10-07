# AI 코딩 에이전트 영구 메모리 아키텍처 — 검색 속도 경쟁이 recall 검증을 대신하지 못한다

> 작성일: 2026-09-11 | 작성: AI 리서치팀

---

## 1. Executive Summary — 쟁점은 속도가 아니라 recall이다

**OKF의 300µs는 속도이지 기억력이 아니다.** 검색 300µs 미만·토큰 80.1% 절감은 recall 없이 잰 벤더 자체 값이다 [S-14].

**상황**: OKF는 Git Markdown을 BM25(어휘 검색)로 찾아 MCP로 넘기는 Go 바이너리다 [S-14].
**판단**: 어휘 검색 선택은 실측으로 방어되나 벤치는 검색 품질을 증명 못 한다 [S-16][S-17][S-10].
**액션**: 도입 전 자사 로그로 ripgrep·OKF·하이브리드의 hit@k를 같은 질문셋으로 잰다.
**신뢰도**: 중간 — 출처 9, peer-reviewed 2, 재현 7개. 반박 근거는 Tier 3 실측이다.

### 기술 성숙도 지표

| 지표 | 수치 | Δ | IRL(도입 준비도) | 출처 |
|---|---|---|---|---|
| OKF 벤치 조건 | 개념 8·과제 1·recall 지표 0 | 2026-09-05 공개 | 4 | [S-14] |
| OKF 성능·재현성 이슈 | 0건 | 2026-09-09 기준 | 4 | [S-25] |
| Mem0 LoCoMo 검색 컨텍스트 | 6,956 토큰 | 풀 컨텍스트 대비 -72% 이상 | 5 | [S-18] |
| 온톨로지 메모리 갱신 질의 정확도 | 0.98~1.00 | 벡터 메모리 6~27% 대비 | 4 | [S-02] |

### 산업 채택 신호

| 신호 | 수치 | 출처 |
|---|---|---|
| OKF GitHub 스타 | 549 (2026-09-11) | [S-14] |

### Top Findings

- **OKF 벤치는 속도와 토큰만 잰다**: 러너는 TTFT(첫 토큰 지연)·토큰·정책 준수만 기록한다 [S-14][S-10].
- **규모가 커지면 첫 결과를 못 맞힌다**: 19,000세션에서 도구 3종 hit@1이 18/100 이하였다 [S-16].
- **벤더 벤치 불신은 분야 공통이다**: Zep LoCoMo 점수는 측정 주체별로 58.44~84%였다 [S-20][S-21].
- **ripgrep 대비 우위는 미입증이다**: 수치 비교는 Insufficient evidence다 [S-17].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_person_01.webp" alt="Hey Zep Team, I am Deshraj, Co-founder and CTO at Mem0. At Mem0, we believe that fair, reproducible benchmarking is the cornerstone of progress in ..." />
<figcaption><em>Hey Zep Team, I am Deshraj, Co-founder and CTO at Mem0. At Mem0, we believe that fair, reproducible benchmarking is the cornerstone of progress in ..., 출처: https://github.com/getzep/zep-papers/issues/5</em></figcaption>
</figure>


### Key Insights

- **[연구]** 평가 단위는 레이턴시가 아니라 규모별 recall과 갱신 사실 처리여야 한다.
- **[엔지니어링]** 출발점은 Git 평문·어휘 검색이고, 병목은 재순위화다.
- **[조직]** 자사 로그 hit@k PoC(개념 검증) 통과를 도입 조건으로 건다.

---

## 2. Background & Context — 메모리는 컨텍스트 밖으로 옮겨갔다

### 2-1. 영구 메모리는 세션 경계를 넘는 저장·검색 계층이다

**핵심 한 줄**: **메모리의 품질은 다시 불러오는 능력으로 잰다.**

원형은 LLM(대규모 언어 모델) 컨텍스트를 OS 페이징처럼 관리한 MemGPT다 [S-03]. 평가 기준은 LongMemEval의 5축 500문항이며, OKF 벤치는 이를 직접 재지 않는다 [S-01][S-14].

### 2-2. 벤치 공방이 2026년 9월 OKF로 번졌다

| 시점 | 사건 | 출처 |
|---|---|---|
| 2023~25 | MemGPT, LoCoMo·LongMemEval, Zep·Mem0 수치 공방 | [S-03][S-06][S-01][S-04][S-05] |
| 2026-02~04 | Letta Git 메모리, 독립 측정·벤치 결함 분석 | [S-24][S-12][S-11] |
| 2026-09 | OKF 공개, HN recall 반박 | [S-14][S-10][S-16] |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_architecture_01.webp" alt="Why current AI memory benchmarks are broken, and a proposal to build one that isn't." />
<figcaption><em>Why current AI memory benchmarks are broken, and a proposal to build one that isn't., 출처: https://penfieldlabs.substack.com/p/proposal-a-new-benchmark-for-long</em></figcaption>
</figure>


**왜 진짜 중요한가**
메모리 평가는 "무엇을 잴지"부터 합의가 없다 [S-11]. OKF 논쟁은 이 미합의가 파일 메모리로 옮겨온 사례다.

---

## 3. Technical Deep Dive — OKF의 설계 무게는 쓰기 규율에 있다

### 3-1. OKF는 커밋된 Markdown을 BM25로 찾아 MCP로 넘긴다

**핵심 한 줄**: **OKF의 메모리는 DB가 아니라 커밋된 Markdown이다.**

**특징 (구성요소)**: 스펙(v0.2)·메모리 규칙·스킬·Go CLI·`knowledge/` 번들의 5계층이다 [S-14]. 개념 1개가 Markdown 1개이고, frontmatter에 출처·신뢰 등급(`generated`/`verified`)·수명주기 `stale_after`를 담는다 [S-14]. 신뢰 등급은 AI 작성과 사람 승인을 가른다 [S-17].

**설명 (동작 흐름)**: Go 코어가 번들을 메모리에 올려 BM25로 점수를 매기고 상위 개념만 돌려준다 [S-14]. `index.md`에서 필요한 개념만 여는 단계적 노출과 쓰기 전 검색을 강제한다 [S-14].

```
OKF 아키텍처 [S-14]
Claude Code·Cursor·Codex
      │ MCP (stdio)
┌─ okf (Go, 의존성 0) ─┐
│ Parser·Validator     │
│ In-memory BM25       │
│ MCP Server           │
└──────────┬───────────┘
           │ 읽기/쓰기
knowledge/ (Git): index.md · log.md · {영역}/{개념}.md
           │
git diff → 사람 리뷰 → commit
```

```
질의·쓰기 시퀀스 [S-14]
Agent ─search─▶ okf ─BM25─▶ 상위 개념만 반환
Agent ─search 먼저─▶ 중복 확인 ─write─▶ index·log 갱신
```

### 3-2. 대안 4종은 쓰기 주체에서 갈린다

**핵심 한 줄**: **차이는 검색 알고리즘보다 누가 쓰느냐에 있다.**

- **mem0**: LLM이 대화에서 사실을 뽑고 벡터·그래프·BM25로 찾는다 [S-18][S-05].
- **Letta/MemGPT**: 에이전트가 DB 메모리 블록을 도구로 고친다 [S-23]. RAG(검색 증강 생성)식 메모리는 컨텍스트를 오염시킨다고 본다 [S-22]. Git worktree 모드도 냈다 [S-24].
- **Zep/Graphiti**: 사실을 TKG(시간 지식그래프)로 저장한다 [S-04]. 후속 연구는 영속·휘발 구분과 멀티홉 개선을 보고했다 [S-08][S-09].
- **ripgrep + CLAUDE.md**: 인덱스 없이 로컬 Markdown을 검색한다 [S-17]. OKF는 이 방식과 벡터 DB의 중간에 있다 [S-14].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_key_content_03.webp" alt="Although RAG provides a way to connect LLMs and agents to more data than what can fit into context, traditional RAG is insufficient for building ag..." />
<figcaption><em>Although RAG provides a way to connect LLMs and agents to more data than what can fit into context, traditional RAG is insufficient for building ag..., 출처: https://letta.com/blog/rag-vs-agent-memory</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_architecture_03.webp" alt="Mem0 persistent memory architecture diagram." />
<figcaption><em>Mem0 persistent memory architecture diagram., 출처: https://mem0.ai/research</em></figcaption>
</figure>


MOOSEDev는 수명주기·대체 링크형 온톨로지 메모리로 OKF와 설계가 겹치고 [S-02], TRUSTMEM은 메모리 갱신의 누락·손상을 검증한다 [S-07].

### 3-3. 구현 요구는 작지만 수치는 벤더 자체 값이다

| 항목 | 값 | 비고 | 출처 |
|---|---|---|---|
| 런타임 | Go 바이너리, 의존성 0, MIT | 코드로 확인 | [S-14] |
| 번들 파싱·검증 | 약 4.0ms (개념 50+) | 벤더 값 | [S-14] |
| 콜드 스타트 / RSS | 4ms 미만 / 15MB 미만 | 환경 미기재 | [S-14] |

**함의**
- **[연구]** 사람 리뷰 쓰기가 메모리 오염을 줄이는지는 미검증이다 [S-07].
- **[엔지니어링]** 도입은 바이너리 1개로 끝나고, 부담은 frontmatter 규율로 옮겨간다 [S-14].
- **[조직]** `verified` 승격 권한이 곧 메모리 거버넌스다.

**왜 진짜 중요한가**
OKF의 강점은 쓰기 규율인데, 벤치는 속도를 잰다 [S-14]. 강점과 측정 대상의 어긋남이 논쟁의 출발점이다.

---

## 4. Benchmarks & Evaluation — 벤더와 반박자는 다른 축을 잰다

### 4-1. 벤더 주장과 HN 실측은 다른 질문에 답한다

**핵심 한 줄**: **OKF 80% 절감의 비교 대상은 검색이 아니라 통째 덤프다.**

| 항목 | 벤더 / HN 수치 | 측정 조건 | 재현 가능 여부 | 독립 검증 여부 | 출처 |
|---|---|---|---|---|---|
| 레이턴시 | 벤더: 300µs 미만 | 코퍼스 미기재, 개념 8 | 러너 공개 | 0건 | [S-14][S-25] |
| 토큰 절감 | 벤더: 3,034→603 (-80.1%) | 덤프 vs BM25, 개념1·과제1 | 공개 | 없음 | [S-14] |
| recall | 벤더: 없음 / langs: "recall을 재야" | - | - | - | [S-10][S-14] |
| hit@1 | vshulcz: 18/100 (19k세션), 약 85 (500세션) | 질문 100, deja(비-OKF) | 링크(미실행) | 개인, 이해관계 공개 | [S-16] |
| 적중률 | opwizardx: BM25 약 61% vs 시맨틱 약 37% | 본인 3개월 세션 | 문서 링크 | 단일 개인 | [S-17] |

```
hit@1 — 19,000세션, 질문 100개 [S-16]
deja (BM25)     ▓▓░░░░░░░░ 18
agentmemory     ▓░░░░░░░░░ 14
MemPalace       ▓░░░░░░░░░ 14
deja @500세션   ▓▓▓▓▓▓▓▓░░ 약 85
```

품질 신호는 정책 준수뿐이다. Gemma 12B에서 덤프 1/4 대 OKF 4/4였고 과제는 1개였다 [S-14]. HN 실측에서 BM25는 임베딩과 거의 동률에 비용 1/100이었고, 절벽은 재순위화였다(found@50 67 vs hit@5 35) [S-16].

> **langs (Hacker News)** · 2026-09-06 · [출처](https://news.ycombinator.com/item?id=49581240) [S-10]
>
> *"이해가 안 된다. 왜 recall/precision이 아니라 레이턴시를 벤치마크하나. LLM 호출 맥락에서 밀리초 단위 최적화는 의미가 없다. 정확도가 이 도구의 가장 큰 가치인데 그걸 시험하지 않았다."*

### 4-2. 다섯 접근의 차이는 쓰기 경로와 측정 축에서 나온다

**핵심 한 줄**: **공개 recall로는 5종을 한 줄에 세울 수 없다.**

| 접근 | 검색 방식 | 품질 근거 | 인프라 | 쓰기 경로 | 검증 상태 |
|---|---|---|---|---|---|
| **OKF** | 인메모리 BM25 [S-14] | 자체 recall 없음, 동계열 BM25 hit@1 18 [S-16] | 바이너리 1개, DB 0 [S-14] | Git 평문, 사람이 승격 [S-14] | 제3자 재현 0 [S-25] |
| **mem0** | 시맨틱·키워드·엔티티 [S-18] | LongMemEval 자체 94.4 vs 독립 49.0 [S-18][S-12] | 벡터·그래프 DB [S-05] | LLM 추출 [S-18] | 공방 당사자 [S-20] |
| **Letta/MemGPT** | 블록 페이징 [S-03][S-23] | Zep 측 DMR 비교뿐 [S-04] | DB 블록 / Git worktree [S-24] | 에이전트 자기 편집 [S-23] | 정량 재현 미확인 |
| **Zep/Graphiti** | TKG 탐색 [S-04] | LoCoMo 84→58.44 재평가 [S-21], 독립 63.8 [S-12] | 그래프 DB, p95 0.632초 [S-20] | 시스템이 갱신 [S-04] | 제3자 baseline [S-09] |
| **ripgrep** | 인덱스 없는 전문 검색 [S-17] | 수치 없음, "평문+FTS면 충분" [S-17] | 없음 | 평문, 규약 없음 [S-14] | Insufficient evidence |

**왜 다른가**: 측정 축과 쓰기 경로가 다르다. OKF는 자원 지표를, mem0·Zep은 정확도를 앞세운다 [S-19][S-20]. OKF·ripgrep은 사람이, mem0·Zep은 LLM 추출이 기억 대상을 정한다 [S-14][S-18]. 갱신된 사실에서 차이가 난다. 벡터 검색엔 "대체된 정보" 개념이 없다 [S-16]. 온톨로지 방식은 갱신 질의에서만 크게 앞섰다 [S-02].

**선택 기준** [추론]: 기록 수백 건·감사 우선 → Git 평문(OKF·ripgrep부터). 세션 수만 건·다중 세션 추론 → 하이브리드·TKG를 독립 측정치로 검토. 서브에이전트 동시 쓰기 → worktree 병합 설계 [S-24].

### 4-3. mem0·Zep 공방이 벤더 벤치의 취약성을 드러낸다

**핵심 한 줄**: **같은 벤치에서 같은 시스템 점수가 25점 넘게 흔들렸다.**

LoCoMo(300턴·최대 35세션 대화 벤치)에서 두 벤더가 네 차례 수치를 주고받았다 [S-06].

| 시스템 | 벤치 | 수치 | 측정 주체 | 시점 | 출처 |
|---|---|---|---|---|---|
| Zep | LoCoMo | 84% | Zep | 2025-05 이전 | [S-21] |
| Zep | LoCoMo | 75.14% | Zep 재산정 | 2025-05-06 | [S-20] |
| Zep | LoCoMo | 58.44% | Mem0 CTO | 2025-05-08 | [S-21] |
| Zep / Mem0 | LoCoMo | 80.32% / 91.6 | Mem0 블로그 | 2026-04-28 | [S-19] |

```
LongMemEval — 벤더 발표 vs 독립 측정 [S-19][S-12]
Mem0 (Mem0 발표)  ▓▓▓▓▓▓▓▓▓░ 93.4
Mem0 (독립)       ▓▓▓▓▓░░░░░ 49.0
Zep  (Mem0 발표)  ▓▓▓▓▓▓▓░░░ 71.2
Zep  (독립)       ▓▓▓▓▓▓░░░░ 63.8
```

LoCoMo 자체도 정답지 오류 6.4%와 LLM judge 오답 허용 63%가 지적됐다 [S-11]. The AI Engineer는 벤더가 이긴 벤치만 게시한다고 비판했다 [S-13].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_architecture_02.webp" alt="Four architectures for agent memory, and how to choose the one that fits your stack" />
<figcaption><em>Four architectures for agent memory, and how to choose the one that fits your stack, 출처: https://theaiengineer.substack.com/p/cognee-vs-zep-vs-mem0-vs-letta</em></figcaption>
</figure>


**왜 진짜 중요한가**
OKF는 러너를 공개해 투명하지만 recall을 재지 않는다 [S-14]. mem0·Zep은 recall을 재도 설정 하나로 수십 점이 움직였다 [S-21]. 어느 벤더 수치도 도입 근거가 못 된다.

---

## 5. Adoption — 평가셋은 표준이 됐고 도구는 초기다

### 5-1. Git 파일 메모리가 새 흐름으로 떠올랐다

LongMemEval(ICLR 2025)과 LoCoMo가 비교 기준이 됐고, MOOSEDev는 NeSy 2026에 실렸다 [S-01][S-06][S-02]. Letta와 OKF는 따로 Git 파일 메모리를 냈다 [S-24][S-14]. 국내 소개 글은 README 수치를 검증 없이 옮겼다 [S-15].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_key_content_01.webp" alt="Git-native persistent memory for AI coding agents. Implements Google OKF v0.2 with sub-300µs in-memory BM25 search, embedded MCP server, and progre..." />
<figcaption><em>Git-native persistent memory for AI coding agents. Implements Google OKF v0.2 with sub-300µs in-memory BM25 search, embedded MCP server, and progre..., 출처: https://github.com/okf-memory/okf-agent-memory</em></figcaption>
</figure>


### 5-2. OKF는 태동기, 메모리 레이어 전반은 과열기다

| 대상 | 성숙도 | IRL | 근거 |
|---|---|---|---|
| OKF | 태동기 | 4 | 제3자 재현·운영 0 [S-14][S-25] |
| mem0 · Zep · Letta | 과열기 [추론] | 5 | 운영 제품, 독립 측정 0~1건 [S-18][S-04][S-24] |
| ripgrep | 판정 보류 | 미판정 | 출처 부재 |

**함의**
- **[연구]** 코딩 전용 평가셋은 MOOSEDev 835개 레코드 수준이다 [S-02].
- **[엔지니어링]** 두 벤더의 Git 모드로 메모리 포맷 호환이 과제가 됐다 [S-24].
- **[조직]** IRL 4 도구는 파일럿으로 제한하되, 평문 Git이라 교체 비용은 낮다 [S-14].

**왜 진짜 중요한가**
채택 규모로 고르면 목소리 큰 쪽을 따르게 된다. 평가셋 결함이 드러난 지금은 자사 데이터 재현이 더 강한 근거다 [S-11].

---

## 6. Limitations & Open Problems — 가장 큰 공백은 OKF와 grep의 정량 비교다

### 6-1. 명시된 한계는 표본 크기에서 온다

- 표본: OKF 과제 1개·판정 4개 [S-14], MOOSEDev 단독 저자 [S-02], TRUSTMEM 재현 미확인 [S-07] · 이해관계: HN 실측자는 경쟁 도구 개발자다 [S-16][S-17] · 벤치 결함: LoCoMo 정답지·judge 결함 [S-11]

### 6-2. 미해결 문제 — Insufficient evidence

- OKF의 recall/precision과 LoCoMo·LongMemEval 성적 [S-14] · OKF vs ripgrep·Letta 정량 비교(질문만 존재) [S-17][S-24] · 대규모·비영어 코퍼스 성능 [S-16]

### 6-3. NIST 4축으로 본 운영 위험

| 축 | 위험 | 대응 |
|---|---|---|
| 정확성 | 규모 커지면 hit@1 급락 [S-16] | hit@k 추적·재순위화 |
| 견고성 | 대체된 사실과 옛 사실이 경쟁 [S-16] | `stale_after` 규칙 강제 [S-14] |
| 설명가능성 | LLM 추출은 사유 추적이 어렵다 [S-18] [추론] | Git diff 리뷰 우선 [S-14] |
| 운영 | MCP 서버 필요성 의문 [S-17] | 파일 직접 접근과 비교 |

**왜 진짜 중요한가**
공백 절반이 OKF에 몰렸지만, 질문셋 100개와 자사 로그로 도입 측이 채울 수 있다 [S-16].

---

## 7. Outlook — 다음 1년의 쟁점은 규모별 recall과 재순위화다

### 7-1. Three Horizons 전망

| Horizon | 전망 [전망] | 확률 | 검증 시점 / 기각 조건 |
|---|---|---|---|
| **H1** | 표준셋 기반 OKF hit@k가 공개된다 | 시나리오 | 2027-03-31 / recall 수치 없으면 기각 |
| **H2** | 어휘 검색 도구 다수가 재순위화를 기본 탑재한다 | 높음 >60% | 2028-09-30 / 탑재 사례 0이면 기각 |
| **H3** | 주요 벤치가 갱신·대체 질의를 별도 카테고리로 둔다 | 시나리오 | 2031-12-31 / 후속판에 없으면 기각 |

### 7-2. Watchlist

- OKF 저장소 recall·재현성 이슈 [S-25] · 19,000세션급 실측 재현 보고 [S-16] · LoCoMo 수정판·대체 벤치 [S-11]

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|---|---|---|---|
| **PoC** | 자사 로그로 ripgrep·OKF·하이브리드 hit@k 비교 | ~3개월 | 질문 100개 hit@5·found@50 격차 |
| **준비** | 신뢰 등급·`stale_after` 규칙, 메모리 PR 리뷰 | 3~6개월 | `verified` 비율 |
| **확장** | 1만 건 도달 시 재순위화 재평가 | 6개월+ | 규모 2배당 hit@1 하락폭 |

PoC 스펙 [추론] (vshulcz 차용 [S-16]):

```yaml
memory_poc:
  corpus: 자사 세션 로그 500건 / 5,000건
  questions: 100
  systems: [ripgrep, okf_bm25, hybrid_vector]
  metrics: [hit@1, hit@5, found@50]
  pass_rule: hit@5가 ripgrep 대비 +10pp 이상
```

### 7-4. 회고

> 첫 발행이라 회고 대상이 없다. 다음 분기부터 추가한다.

**왜 진짜 중요한가**
전망 5개 중 4개가 시나리오 등급이다. 불확실성은 측정 합의에 있고, 합의를 기다리기보다 자사 PoC로 답을 얻는 편이 싸다.

---

## 8. References

> Tier0 36%(9/25)·Tier3 20%(5/25)·재현 7개. 사유 §9-2.

| 분류 | 개수 | ID |
|---|---|---|
| Peer-reviewed | 2 | S-01, S-02 |
| Preprint | 7 | S-03~S-09 |
| 기업 Research·Engineering-grade | 9 | S-14, S-18~S-25 |
| 보조(독립 블로그·커뮤니티) | 7 | S-10~S-13, S-15~S-17 |

### 8-1. 논문

- S-01 Wu et al., "LongMemEval," ICLR 2025 — https://arxiv.org/abs/2410.10813
- S-02 Adam, "MOOSEDev," NeSy 2026 — https://arxiv.org/abs/2608.13662 (코드 https://github.com/Trivyn/moosedev)
- S-03 Packer et al., "MemGPT," 2023 — https://arxiv.org/abs/2310.08560
- S-04 Rasmussen et al., "Zep/Graphiti," 2025 — https://arxiv.org/abs/2501.13956
- S-05 Chhikara et al., "Mem0," 2025 — https://arxiv.org/abs/2504.19413
- S-06 Maharana et al., "LoCoMo," 2024 — https://arxiv.org/abs/2402.17753
- S-07 Yang et al., "TRUSTMEM," 2026 — https://arxiv.org/abs/2606.25161
- S-08 Li et al., "RoMem," 2026 — https://arxiv.org/abs/2604.11544
- S-09 Saifullah et al., "Narrative World Model," 2026 — https://arxiv.org/abs/2607.05577

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260911/20260911_tech-research_key_content_02.webp" alt="MOOSEDev: typed, auditable memory for coding agents, built on the MOOSE neurosymbolic engine" />
<figcaption><em>MOOSEDev: typed, auditable memory for coding agents, built on the MOOSE neurosymbolic engine, 출처: https://github.com/Trivyn/moosedev</em></figcaption>
</figure>


### 8-2. 기업

- S-14 OKF README·benchmarks/ — https://github.com/okf-memory/okf-agent-memory (T2, 러너 공개)
- S-18 Mem0 Research (2026-09) — https://mem0.ai/research
- S-19 Mem0 "Zep vs Mem0" (2026-04) — https://mem0.ai/blog/zep-vs-mem0
- S-20 Zep "Lies, Damn Lies, Statistics" (2025-05) — https://blog.getzep.com/lies-damn-lies-statistics
- S-21 zep-papers 이슈#5 (2025-05) — https://github.com/getzep/zep-papers/issues/5
- S-22 Letta "RAG Is Not Agent Memory" (2025-02) — https://letta.com/blog/rag-vs-agent-memory
- S-23 Letta "Memory Blocks" (2025-05) — https://letta.com/blog/memory-blocks
- S-24 Letta "Context Repositories" (2026-02) — https://letta.com/blog/context-repositories
- S-25 OKF Issues 탭 (2026-09) — https://github.com/okf-memory/okf-agent-memory/issues (T3)

### 8-3. 보조

- S-10 langs, HN (2026-09-06) — https://news.ycombinator.com/item?id=49581240
- S-11 Penfield Labs (2026-04) — https://penfieldlabs.substack.com/p/proposal-a-new-benchmark-for-long
- S-12 Winks, Atlan (2026-04) — https://atlan.com/know/zep-vs-mem0
- S-13 Perrone, AI Engineer (2026-07) — https://theaiengineer.substack.com/p/cognee-vs-zep-vs-mem0-vs-letta
- S-15 파파누보, Tistory (2026-09) — https://digitalbourgeois.tistory.com/m/3633 (근거 제외)
- S-16 vshulcz, HN (2026-09-07), 같은 스레드
- S-17 opwizardx·lukevp·skeledrew, HN (2026-09-06~07), 같은 스레드


---

## 9. Appendix

### 9-1. Methodology

- 수집: arXiv 84건 중 4건, 기업·커뮤니티 자료 21건 채택, 총 25건. 검색 시각 2026-09-11, 연도 범위 2024~2026.
- 검증·종합: tech-source-credibility로 Tier·authority_score·bias_flags를 부여하고, tech-critical-synthesis 6단계를 따랐다.
- **작성 단계 원문 재확인 (2026-09-11)**: 핵심 서사 3건을 원문과 대조해 synthesis 서술을 교정했다.
  - S-14: 저장소에 `benchmarks/`와 `cmd/okf-benchmark` 러너가 있다. 쟁점은 "방법론은 공개됐으나 recall을 재지 않는다"로 교정했다.
  - S-16: hit@1 18/100은 OKF가 아니라 작성자 본인 도구 deja의 값이다. 재현 스크립트 링크와 500세션 약 85% 수치도 함께 밝혔다.
  - S-17: "plain text + fts covers all the basic needs" 발언자는 skeledrew가 아니라 opwizardx다.

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 9 | 36% |
| Tier 1 | 0 | 0% |
| Tier 2 | 11 | 44% |
| Tier 3 | 5 | 20% |
| Reproducible | 7 | 28% |
| Peer-reviewed | 2 | 8% |
| vendor_self_report 플래그 | 10 | 40% |
| 기술 깊이 출처 / market_signal | 24 / 0 | 96% / 0% |

**게이트 부분 면제 사유**
- **Tier 0 36% (목표 40%)**: OKF는 2026-09-05 공개된 도구라 동료 검토 자료가 없다. S-14는 공식 저장소지만 벤더 자체 벤치라 Tier 2로 보수 하향했다. 절대 수 9개로 ≥5 기준은 충족한다.
- **Tier 3 20% (목표 10%)**: 핵심 반박 근거가 HN 실측이라 불가피하다. Tier 3 출처는 사실 주장이 아니라 "누가 무엇을 쟀다"는 관찰로만 인용했다.
- **이해관계**: S-16·S-17 작성자는 경쟁 도구 개발자다. S-19·S-20·S-21은 공방 당사자다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|------------|
| BM25 | Best Matching 25 | 단어 빈도·문서 길이 기반 어휘 검색 점수 |
| MCP | Model Context Protocol | 에이전트와 도구를 잇는 표준 프로토콜 |
| OKF | Open Knowledge Format | 에이전트 지식 파일 포맷 스펙 (v0.2) |
| LLM | Large Language Model | 대규모 언어 모델 |
| RAG | Retrieval-Augmented Generation | 검색 결과를 넣어 생성하는 방식 |
| TKG | Temporal Knowledge Graph | 시간 정보를 가진 지식그래프 |
| hit@k / found@k | - | 상위 k개 결과 안에 정답이 든 비율 |
| recall / precision | - | 재현율 / 정밀도 |
| LoCoMo | Long-term Conversational Memory | 초장기 대화 메모리 벤치마크 |
| DMR | Deep Memory Retrieval | 심층 메모리 검색 벤치마크 |
| TTFT | Time-To-First-Token | 첫 토큰까지 걸린 시간 |
| RSS | Resident Set Size | 프로세스 실사용 메모리 |
| p95 | 95th percentile latency | 상위 5% 요청의 지연 |
| FTS | Full-Text Search | 전문 검색 |
| IRL | Implementation Readiness Level | 도입 준비도 1~9 |
| J-score | LLM-as-a-Judge score | LLM 채점자가 매긴 정답률 |

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-09-11*

<!-- nav-start -->
---

← [이전 2026-09-11](<20260911-AI-기술리서치-boson-ai-higgs-audio-v2-v2-5-v3-0-speech-to-speech>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-16](<20260916-AI-기술리서치-markitdown-문서변환-토큰절감>) →
<!-- nav-end -->
