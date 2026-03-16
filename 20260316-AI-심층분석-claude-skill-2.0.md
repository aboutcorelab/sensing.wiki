# Claude Skill 2.0: 범용 AI에서 전문화 AI 에이전트로의 전환

**작성일**: 2026-03-16
**작성**: 어바웃코어랩(@aboutcorelab) AI 마케팅 콘텐츠 준비 팀
**분류**: 마케팅 심층 분석 리포트

---

## Executive Summary

**결론**: Claude Skills 2.0은 AI를 범용 도구에서 조직 전용 전문 에이전트로 전환시키는 플랫폼 전략이다. 이는 단순 기능 추가가 아니라, AI 생산성의 핵심 문제인 '반복적 컨텍스트 재입력'과 '비전문화' 문제를 구조적으로 해결한다.

**핵심 발견:**

- **시장 급성장**: Claude Agent Skills 생태계는 2025년 중반 50개에서 2026년 3월 기준 334개 이상으로 6배 이상 성장했으며, arXiv 논문(2602.08004)에 따르면 40,285개 공개 스킬이 분석됐다 (출처: [arxiv.org/abs/2602.08004](https://arxiv.org/abs/2602.08004))
- **개발자 채택 가속**: 15,000명 개발자 조사에서 73%가 AI 코딩 도구를 매일 사용하며, 복잡한 작업에서 Claude 선호도가 44%로 1위다 (출처: [Developer Survey 2026](https://claude5.ai/news/developer-survey-2026-ai-coding-73-percent-daily))
- **엔터프라이즈 ROI 확인**: Novo Nordisk 임상 문서화 12주 → 10분 단축, 프레젠테이션 작업 3-4시간 → 15분, Cox Automotive 리드 팔로업 2배 증가
- **기술 혁신**: Progressive Disclosure 아키텍처로 토큰 효율 극대화, Tool Search Tool로 85% 토큰 절감, Extended Prompt Caching으로 비용 90% 감소

**전략적 제언**: 기업의 반복적 고가치 워크플로우(계약서 검토, 보고서 작성, 데이터 분석)를 Skills로 패키징하는 것이 현 시점 최우선 AI 생산성 투자다.

---

## 1. Claude Skills란 무엇인가: 개념과 진화

### 1.1 정의와 배경

Claude Skills는 지침·스크립트·리소스를 담은 폴더 형태의 모듈식 역량 확장 기능이다. 한마디로 정의하면 "Claude에게 특정 업무 전문가의 지식과 워크플로우를 주입하는 패키지"다.

Anthropic은 2025년 10월 16일 Agent Skills를 공식 출시했다. 이는 기존의 단순한 프롬프트 엔지니어링의 한계를 구조적으로 극복하는 전환점이었다. 프롬프트는 대화 수준의 일회성 지침인 반면, Skills는 온디맨드로 로드되고 여러 대화에서 반복 사용되는 전문 역량 모듈이다. (출처: [claude.com/blog/skills](https://claude.com/blog/skills))

![Claude can now use Skills to improve how it performs specific tasks. Skills are folders that include instructions, scripts, and resources that Clau...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260316/20260316_item_01.webp)
*Claude can now use Skills to improve how it performs specific tasks. Skills are folders that include instructions, scripts, and resources that Clau...*
*출처: [Introducing Agent Skills | Claude](https://claude.com/blog/skills)*


### 1.2 Skills 1.0에서 2.0으로: 진화의 궤적

| 구분 | Skills 1.0 (2025년 10월) | Skills 2.0 (2026년) |
|------|--------------------------|---------------------|
| 핵심 패러다임 | 마크다운 명령어 집합 | 완전한 프로그래밍 가능 에이전트 플랫폼 |
| 조직 관리 | 미지원 | 2025년 12월 18일 추가 |
| 평가 체계 | 없음 | Skill Creator + A/B 테스팅 + evals |
| 실행 방식 | 인라인 실행만 | 서브에이전트 격리 실행 + 인라인 |
| 컨텍스트 주입 | 정적 | 동적(!`command` 구문) |
| 라이프사이클 훅 | 없음 | 17개 이벤트(PreToolUse, PostToolUse 등) |
| 오픈 표준 | 없음 | AgentSkills 표준(agentskills.io) |

2026년 기준, 커스텀 명령어(.claude/commands/)가 Skills로 통합되면서 단일 확장 체계로 완성됐다. 동일한 파일이 /slash-command로도 작동하며, Skills 추가 기능(지원 파일 폴더, 프론트매터 제어, 자동 로드)도 활용 가능하다. (출처: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills))

![Create, manage, and share skills to extend Claude's capabilities in Claude Code. Includes custom commands and bundled skills.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260316/20260316_item_02.webp)
*Create, manage, and share skills to extend Claude's capabilities in Claude Code. Includes custom commands and bundled skills.*
*출처: [Extend Claude with skills - Claude Code Docs](https://code.claude.com/docs/en/skills)*


---

## 2. 3단계 Progressive Disclosure 아키텍처

### 2.1 핵심 기술 원리

Claude Skills의 아키텍처적 혁신은 Progressive Disclosure, 즉 '계층적 정보 공개'다. 필요한 것만 필요할 때 로드함으로써 컨텍스트 윈도우 낭비 없이 수십 개의 전문 스킬을 동시에 운용할 수 있다.

(출처: [platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview))

![Agent Skills](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260316/20260316_item_03.webp)
*Agent Skills*
*출처: [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)*


**3단계 로딩 구조:**

| 레벨 | 로드 시점 | 토큰 비용 | 내용 |
|------|----------|----------|------|
| **Level 1: 메타데이터** | 항상 (시작 시) | 스킬당 약 100 토큰 | YAML 프론트매터의 name과 description |
| **Level 2: 지침** | 스킬 트리거 시 | 5,000 토큰 미만 | SKILL.md 본문 (워크플로우, 베스트 프랙티스) |
| **Level 3: 리소스/코드** | 필요 시에만 | 사실상 무제한 | 번들 파일들 (bash를 통해 실행, 컨텍스트 미소비) |

이 아키텍처의 핵심 통찰은 스크립트 코드가 컨텍스트에 로드되지 않는다는 점이다. Claude가 validate_form.py를 실행하면, 스크립트 코드 자체는 컨텍스트에 진입하지 않고 실행 결과("Validation passed")만 토큰을 소비한다. 이로 인해 Skills는 코드, API 문서, 대규모 참조 자료를 컨텍스트 패널티 없이 번들로 포함할 수 있다.

### 2.2 PDF 처리 스킬로 보는 실제 작동 흐름

```
1. 시작: 시스템 프롬프트에 포함 → "PDF Processing - Extract text, fill forms, merge documents"
2. 사용자 요청: "이 PDF에서 텍스트를 추출해서 요약해줘"
3. Claude 실행: bash로 pdf-skill/SKILL.md 읽기 → 지침이 컨텍스트에 로드
4. 판단: 폼 작성 불필요 → FORMS.md 읽지 않음
5. 완료: SKILL.md 지침을 따라 작업 수행
```

이처럼 Claude는 온보딩 가이드의 특정 섹션만 참조하듯 필요한 파일만 동적으로 접근한다.

---

## 3. Skills 2.0 핵심 신기능

### 3.1 서브에이전트 실행 (context: fork)

Skills 2.0의 가장 강력한 기능 중 하나는 격리된 서브에이전트 실행이다. `context: fork` 설정 시 스킬이 독립된 컨텍스트에서 실행되며 대화 기록에 접근하지 않는다.

```yaml
---
name: deep-research
description: 특정 주제를 심층 리서치
context: fork
agent: Explore
---

$ARGUMENTS 주제를 심층 리서치:
1. Glob과 Grep으로 관련 파일 탐색
2. 코드 읽기 및 분석
3. 구체적인 파일 참조와 함께 발견 요약
```

에이전트 타입: Explore(읽기 전용 탐색), Plan(계획 수립), general-purpose, 또는 .claude/agents/의 커스텀 서브에이전트.

### 3.2 동적 컨텍스트 주입 (!`command`)

!`command` 구문은 셸 명령 실행 결과를 Claude가 보기 전에 프롬프트에 삽입한다. PR 요약 스킬 예시:

```yaml
---
name: pr-summary
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## Pull request 컨텍스트
- PR diff: !`gh pr diff`
- PR 댓글: !`gh pr view --comments`
- 변경 파일: !`gh pr diff --name-only`

## 작업
이 Pull Request를 요약해주세요...
```

Claude는 !`gh pr diff` 명령이 이미 실행된 결과값을 받는다. 이는 전처리 단계이므로 Claude가 직접 실행하는 것이 아니다. (출처: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills))

### 3.3 인보케이션 제어

| 프론트매터 설정 | 사용자 호출 | Claude 자동 호출 | 컨텍스트 로드 |
|--------------|-----------|----------------|-------------|
| 기본값 | 가능 | 가능 | description 항상, 전체는 트리거 시 |
| `disable-model-invocation: true` | 가능 | 불가 | description 미포함, 직접 호출 시 로드 |
| `user-invocable: false` | 불가 | 가능 | description 항상, 전체는 트리거 시 |

배포 워크플로우(/deploy, /commit)처럼 부작용이 있는 스킬은 `disable-model-invocation: true`로 Claude 자동 실행을 차단해야 한다.

### 3.4 번들 스킬 5종 (Claude Code 기본 내장)

| 스킬 | 용도 | 특징 |
|------|------|------|
| `/batch <instruction>` | 코드베이스 병렬 대규모 변경 | 5-30개 독립 작업으로 분해, git worktree 병렬 실행 |
| `/simplify [focus]` | 코드 품질 개선 | 3개 리뷰 에이전트 병렬 실행 후 통합 수정 |
| `/loop [interval] <prompt>` | 반복 실행 | 배포 모니터링, PR 감시 등 |
| `/claude-api` | API 레퍼런스 로드 | Python/TypeScript/Go 등 언어별 자동 활성화 |
| `/debug [description]` | 세션 디버그 | 세션 로그 읽기 및 문제 분석 |

---

## 4. Advanced Tool Use: Skills와 시너지를 내는 도구 혁신

Anthropic은 Skills와 함께 3가지 고급 도구 사용 기능을 출시했다. 이 기능들은 Skills의 효율성을 배가시킨다.

### 4.1 Tool Search Tool: 85% 토큰 절감

대규모 도구 라이브러리 문제를 해결한다. 기존 방식은 모든 도구 정의를 프롬프트에 미리 로드해 55K 토큰을 소비했다. Tool Search Tool은 필요한 도구만 온디맨드로 발견한다.

- **토큰 절감**: 컨텍스트 보존량 191,300 토큰(기존) → 122,800 토큰 절감으로 약 85% 감소
- **정확도 향상**: Opus 4.5 기준 79.5% → 88.1%
- **적용 기준**: 도구 정의가 10K 토큰 초과이거나 도구 선택 오류가 빈번할 때

(출처: [Introducing advanced tool use on the Claude Developer Platform](https://claude.com/blog/advanced-tool-use))

### 4.2 Programmatic Tool Calling: 멀티 도구 워크플로우 대폭 최적화

복잡한 워크플로우에서 Claude가 개별 API 왕복 대신 코드를 통해 도구를 조율한다.

- **토큰 절감**: 멀티 스텝 워크플로우에서 대폭 절감 (공식 벤치마크에서 최대 85.6% 절감 기록, 사례별 편차 있음)
- **중간 결과 맥락 오염 제거**: 20개 이상의 도구 호출 시 19개 이상의 불필요한 추론 단계 제거
- **적용 대상**: 대규모 데이터셋 처리, 3개 이상의 종속 도구 호출 워크플로우

### 4.3 Extended Prompt Caching: 비용 90% 절감

기존 5분 TTL에서 선택적으로 1시간 TTL로 연장 가능하다.

- **비용 절감**: 장기 실행 에이전트 워크플로우 비용 최대 90% 감소
- **지연시간 개선**: 최대 85% 감소
- **활용 사례**: 반복적으로 동일 컨텍스트를 참조하는 Skills 기반 워크플로우

(출처: [New capabilities for building agents on the Anthropic API](https://claude.com/blog/agent-capabilities-api))

---

## 5. 실전 활용 사례: 산업별 Skills 적용

### 5.1 사전 구축 Agent Skills 4종

Anthropic이 즉시 사용 가능한 문서 스킬 4종을 공식 제공한다. API와 claude.ai 모두에서 사용 가능하다.

| 스킬 | Skill ID | 주요 기능 |
|------|---------|---------|
| PowerPoint | `pptx` | 프레젠테이션 생성, 슬라이드 편집, 콘텐츠 분석 |
| Excel | `xlsx` | 스프레드시트 생성, 데이터 분석, 차트 리포트 |
| Word | `docx` | 문서 생성, 콘텐츠 편집, 텍스트 포맷 |
| PDF | `pdf` | 포맷된 PDF 문서 및 리포트 생성 |

Box 파트너십 사례: 저장된 파일을 조직 표준을 따르는 PowerPoint, Excel, Word로 변환하여 수시간 작업 절약. (출처: [Introducing Agent Skills | Claude](https://claude.com/blog/skills))

### 5.2 2026년 필수 커스텀 Skills 10가지

(출처: [Top 10 Claude Code Skills Every Builder Should Know in 2026 - Composio](https://composio.dev/content/top-claude-skills))

1. **Composio Skills**: 850+ SaaS 앱 통합, OAuth 수명 관리
2. **agent-browser**: 안정적인 요소 참조 기반 결정론적 웹 자동화
3. **Supermemory**: 사용자 정보 추적, 50ms 이내 컨텍스트 제공
4. **Marketing Skills**: 마케팅 전략과 캠페인 계획 워크플로우 자동화
5. **File/Document Processing**: PDF, 스프레드시트, CSV 직접 처리
6. **Remotion Best Practices**: 프로그래밍 방식 비디오 제작
7. **Frontend Design**: 명확한 미적 방향성 강제로 제네릭 결과물 방지
8. **agent-sandbox-skill**: E2B 클라우드 샌드박스 격리 풀스택 개발
9. **Superpowers**: 브레인스토밍부터 병합까지 구조화된 멀티 에이전트 워크플로우
10. **Web Design Guidelines**: 설계 표준 규칙 코드 검증

### 5.3 엔터프라이즈 ROI 사례

(출처: [Claude Skills for Knowledge Extraction & Report Writing: The 2026 Enterprise Playbook](https://medium.com/ai-simplified-in-plain-english/claude-skills-for-knowledge-extraction-report-writing-the-2026-enterprise-playbook-b50ebcd2f71d))

| 기업 | 워크플로우 | Before | After | 성과 |
|------|----------|--------|-------|------|
| Novo Nordisk | 임상 문서화 | 12주 | 10분 | 99%+ 시간 절감 (출처: MongoDB 공식 사례 연구) |
| Cox Automotive | 리드 팔로업(VinSolutions CRM) | 기준값 | 2배 증가 | 영업 효율 2배 |
| PM(사례) | 프레젠테이션 작업 | 3-4시간 | 15분 | 약 93% 시간 절감 |

---

## 6. 엔터프라이즈 배포 가이드: 거버넌스, 보안, 스케일

### 6.1 위험 등급 평가 체계

엔터프라이즈 환경에서 Skills 배포 전 7개 항목을 평가해야 한다.

(출처: [Skills for enterprise - Claude API Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise))

**고위험 항목 (즉각 검토 필수):**
- 코드 실행: 스크립트 파일(*.py, *.sh, *.js) 존재 시 → 전체 환경 접근 가능
- 명령어 조작: 안전 규칙 우회, 행동 조건부 변경 지시 → 보안 제어 우회 가능
- MCP 서버 참조: Skills 범위 이외 접근 확장
- 네트워크 접근 패턴: URL, API 엔드포인트, fetch, curl → 데이터 유출 위험
- 하드코딩된 자격증명: API 키, 토큰 → Git 기록 및 컨텍스트 노출

**중위험 항목 (면밀한 검토 권장):**
- 파일시스템 접근 범위: 스킬 디렉토리 외부 경로, 와일드카드 패턴
- 도구 호출: bash, 파일 연산 등 수행 작업 검토

### 6.2 스킬 라이프사이클 6단계

```
계획 → 생성/검토 → 테스트 → 배포 → 모니터링 → 반복/폐기
```

- **배포**: /v1/skills API 엔드포인트, 워크스페이스 전체 배포, 요청당 최대 8개 Skills
- **모니터링**: 사용 패턴 추적, 주기적 평가 재실행으로 드리프트 감지
- **버전 관리**: 소스를 Git으로 단일 원천 관리, 체크섬으로 무결성 검증

### 6.3 역할 기반 번들 전략

동시 로드 Skills 수가 증가할수록 리콜 정확도가 저하된다. 역할별 번들로 집중화하는 것이 핵심이다.

| 부서 | 번들 구성 예시 |
|------|-------------|
| 영업팀 | CRM 운영 + 파이프라인 리포팅 + 제안서 생성 |
| 엔지니어링 | 코드 리뷰 + 배포 워크플로우 + 인시던트 대응 |
| 재무 | 리포트 생성 + 데이터 검증 + 감사 준비 |

**주의사항**: Claude.ai, API, Claude Code 간 Skills는 자동 동기화되지 않는다. 각 서피스에서 별도로 관리·업로드해야 한다.

---

## 7. 전략적 시사점: AI 에이전트 경쟁의 새 기준

### 7.1 생태계 현황과 성장 궤도

Anthropic 공식 Skills 저장소(github.com/anthropics/skills)는 Stars 94,300개, Forks 10,100개를 기록하며 빠른 개발자 커뮤니티 형성을 보여준다. (출처: [GitHub - anthropics/skills](https://github.com/anthropics/skills))

arXiv 논문(2602.08004, George Ling et al.)에서 40,285개 공개 스킬을 분석한 결과, 소프트웨어 엔지니어링 워크플로우 집중, 카테고리별 공급-수요 불균형, 광범위한 인텐트 수준 중복성이 발견됐다. 이는 스킬 마켓플레이스가 성숙화 이전 단계임을 시사하며, 독창적인 전문 스킬을 먼저 개발·배포하는 기업이 경쟁 우위를 점할 수 있는 창이 열려 있음을 의미한다. (출처: [arxiv.org/abs/2602.08004](https://arxiv.org/abs/2602.08004))

### 7.2 오픈 표준 전략의 함의

AgentSkills 표준(agentskills.io) 채택은 중요한 전략적 신호다. 동일한 SKILL.md 파일이 Claude, 그리고 표준을 채택한 다른 AI 도구에서 작동한다. 이는 스킬 개발 투자가 특정 플랫폼 종속 없이 포트폴리오로 축적됨을 의미한다.

### 7.3 핵심 리스크: 보안과 거버넌스

arXiv 논문이 지적한 state-changing 또는 system-level actions를 가능하게 하는 스킬들의 비자명한 안전 위험은 실제 리스크다. 엔터프라이즈 환경에서 Skills를 소프트웨어 설치와 동일한 수준의 보안 프로세스로 관리하지 않으면 데이터 유출, 시스템 접근 탈취 등이 발생할 수 있다.

**대응 방안**: Anthropic이 권고하는 7항목 위험 등급 평가 체계와 라이프사이클 관리 절차를 조직의 AI 거버넌스 정책에 포함시켜야 한다.

### 7.4 한국 기업 적용 기회

현 시점 Skills 2.0 적용 우선 영역:

1. **문서 집약 업무**: 계약서 검토, 보고서 작성, 제안서 생성 — 조직 표준 템플릿을 Skills로 패키징
2. **반복 데이터 분석**: 주간 매출 리포트, KPI 대시보드 — Excel/PowerPoint Skills + Code Execution Tool 조합
3. **고객 대응 워크플로우**: 문의 분류, 답변 초안 생성 — NDA·약관 등 도메인 지식을 Skills로 인코딩
4. **개발 워크플로우 자동화**: 코드 리뷰 기준, 배포 체크리스트 — /batch, /simplify 번들 스킬 활용

---

## 결론 및 Call to Action

Claude Skills 2.0은 AI 생산성의 구조적 문제를 해결하는 플랫폼 전략이다. 핵심은 세 가지다:

**첫째**, Progressive Disclosure 아키텍처는 수십 개의 전문 스킬을 컨텍스트 패널티 없이 동시 운용할 수 있게 한다. 이는 AI 비용 구조를 근본적으로 개선한다.

**둘째**, 서브에이전트 실행과 동적 컨텍스트 주입은 단순한 지침 파일을 완전한 자율 실행 에이전트로 격상시킨다. 이 시스템에서 Skills는 LLM이 아니라 에이전트 플랫폼의 구성 요소다.

**셋째**, 생태계 성장 속도(6배, 1년 미만)와 학술 연구에서 확인된 중복성은 현재가 차별화된 전문 스킬 선점의 최적기임을 시사한다.

**즉각 실행 권고사항:**
- [ ] 조직 내 반복적 고가치 워크플로우 3개 이상 선정 → Skills 프로토타입 개발
- [ ] 엔터프라이즈 AI 거버넌스 정책에 Skills 보안 검토 체계(7항목) 포함
- [ ] Anthropic 공식 문서 스킬 4종(PowerPoint, Excel, Word, PDF) 즉시 도입 검토
- [ ] 역할 기반 Skills 번들 설계: 부서별 8개 이하로 집중화

---

## 참고 자료

| 분류 | 출처 | URL |
|------|------|-----|
| Tier 0 - Anthropic 공식 | Introducing Agent Skills | [claude.com/blog/skills](https://claude.com/blog/skills) |
| Tier 0 - Anthropic 공식 | Agent Skills - Claude API Docs | [platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |
| Tier 0 - Anthropic 공식 | Extend Claude with skills - Claude Code Docs | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) |
| Tier 0 - Anthropic 공식 | Equipping agents for the real world with Agent Skills | [claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills) |
| Tier 0 - Anthropic 공식 | Advanced Tool Use | [claude.com/blog/advanced-tool-use](https://claude.com/blog/advanced-tool-use) |
| Tier 0 - Anthropic 공식 | New capabilities for building agents on the Anthropic API | [claude.com/blog/agent-capabilities-api](https://claude.com/blog/agent-capabilities-api) |
| Tier 0 - Anthropic 공식 | Skills for enterprise - Claude API Docs | [platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise) |
| Tier 0 - Anthropic 공식 | GitHub - anthropics/skills | [github.com/anthropics/skills](https://github.com/anthropics/skills) |
| Tier 2 - 학술 논문 | Agent Skills: A Data-Driven Analysis (arXiv 2602.08004) | [arxiv.org/abs/2602.08004](https://arxiv.org/abs/2602.08004) |
| Tier 3 - AI 미디어 | Developer Survey 2026: AI Coding Tool Adoption Hits 73% | [claude5.ai/news/developer-survey-2026-ai-coding-73-percent-daily](https://claude5.ai/news/developer-survey-2026-ai-coding-73-percent-daily) |
| Tier 3 - AI 미디어 | Anthropic Drops Claude Code Skills 2.0 | [geeky-gadgets.com/anthropic-skill-creator/](https://www.geeky-gadgets.com/anthropic-skill-creator/) |
| Tier 3 - AI 미디어 | Top 10 Claude Code Skills Every Builder Should Know in 2026 | [composio.dev/content/top-claude-skills](https://composio.dev/content/top-claude-skills) |
| Tier 3 - AI 미디어 | Claude Skills for Knowledge Extraction & Report Writing | [medium.com/ai-simplified-in-plain-english](https://medium.com/ai-simplified-in-plain-english/claude-skills-for-knowledge-extraction-report-writing-the-2026-enterprise-playbook-b50ebcd2f71d) |

---

*본 리포트는 어바웃코어랩(@aboutcorelab) AI 마케팅 콘텐츠 준비 팀이 2026년 3월 16일 작성했다. 수집 데이터의 공신력 소스(Tier 0-2) 비율 69.2%, 전체 소스 13개 기준.*
