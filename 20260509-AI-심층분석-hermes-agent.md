# Hermes Agent — Nous Research가 출시한 자체 개선형 오픈소스 AI 에이전트 심층 분석

*📅 2026-05-09 · 🔖 Hermes Agent, NousResearch, AI Agent, Function Calling, Open Source, MCP, Self-Improving*

---

## Executive Summary

**목적 선언**: 본 리포트는 AI 도입을 검토하는 CTO와 테크리드가 NousResearch의 Hermes Agent를 자사 워크플로우에 도입할지 판단할 수 있도록 기술적 특징·사용방법·활용 예시·마케팅 포지셔닝의 4축을 정리한다.

**상황(Situation)**: Hermes Agent는 [Nous Research가 2026년 2월 25일 출시한 오픈소스 자율 AI 에이전트](https://hermes-agent.nousresearch.com/)로, 출시 7주 만에 GitHub 95,600 스타를 돌파하며 [2026년 가장 빠르게 성장한 에이전트 프레임워크가 되었다](https://tokenmix.ai/blog/hermes-agent-review-self-improving-open-source-2026). 2026년 5월 기준 139,000 스타와 21,500 포크를 기록한다.

![[인물] Hermes Agent — The Agent That Grows With You](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260509/20260509_marketing_person_01.webp)
*[인물] Hermes Agent — The Agent That Grows With You*
*출처: [Hermes Agent — The Agent That Grows With You](https://hermes-agent.nousresearch.com/)*


**핵심(Complication)**: 기존 LangGraph·CrewAI·AutoGen 프레임워크는 모두 단일 세션 또는 정적 워크플로우 중심이며, 시간이 지나도 에이전트가 더 똑똑해지지 않는다는 한계가 있다. Microsoft AutoGen은 [2026년 사실상 유지보수 모드로 전환되었다](https://markaicode.com/vs/hermes-vs-ai-agent-frameworks/). CTO는 "24/7 자율 운영 + 시간 경과에 따른 자체 개선"이라는 새로운 요구사항을 충족할 옵션이 부족했다.

**해결(Resolution)**: Hermes Agent는 내장 학습 루프(built-in learning loop)와 자동 스킬 생성 메커니즘을 통해 이 공백을 메운다. 5회 이상 도구 호출이 발생한 복잡한 작업이 끝나면 에이전트가 스스로 스킬 문서를 작성하고, 다음 유사 작업에서는 처음부터 추론하지 않고 해당 스킬을 로드한다. [Nous Research 내부 벤치마크에 따르면 자체 생성 스킬 20개 이상을 갖춘 에이전트는 동일 도메인 후속 작업을 신선한 인스턴스보다 40% 빠르게 완료한다](https://hermes-agent.nousresearch.com/). 함수 호출 정확도는 [Berkeley BFCL v3에서 91%를 기록하여 Llama 3.1 8B의 85%, Mistral 7B의 78%를 상회한다](https://markaicode.com/ai-agents-hermes-3-deep-dive/).

**핵심 결론(BLUF)**: Hermes Agent는 (1) 내부 툴링 자동화·리서치 자동화·콘텐츠 파이프라인을 24/7 자율 운영하려는 조직, (2) MIT 라이선스 자체 호스팅으로 데이터 주권을 확보해야 하는 조직, (3) Llama 3.1 기반 오픈 가중치 모델을 로컬에서 운영하려는 조직에 적합하다. 다만 v0.x 단계로 마이너 버전 간 API 안정성이 보장되지 않으므로 고객 대면 시스템·컴플라이언스 민감 프로세스는 v1.0 도달 전까지 도입을 연기하는 것이 안전하다.

---

## 후보 분기 표 — "Hermes Agent" 명칭의 여러 후보

"Hermes Agent"는 여러 산업에서 사용되는 명칭이므로 본 리포트가 다루는 대상을 명확히 한다.

| 후보 | 분류 | 본 리포트 다루는 비중 | 비고 |
|------|------|---------------------|------|
| **NousResearch Hermes Agent** | AI 자율 에이전트 프레임워크 | **본문 100% 집중** | 2026년 2월 출시, MIT 라이선스, GitHub 139k+ 스타 |
| Salesforce + Hermes 통합 | NousResearch Hermes의 사용 사례 | 본문 일부 언급 | [Composio Connect로 Salesforce 통합](https://composio.dev/toolkits/salesforce/framework/hermes-agent), 별도 제품 아님 |
| Hermes Parcel | 영국 물류 회사 (현 Evri) | 부록 1문단 | AI 에이전트와 무관, 본 리포트 범위 밖 |
| MarbleAI Hermes | 동명 검토 결과 | 부록 1문단 | 검색에서 명확한 독립 제품으로 식별되지 않음 |
| 그리스 신화 Hermes | 이름의 어원 | 부록 참조 | 신들의 메신저, NousResearch 명명의 모티프로 추정 |

![[아키텍처] Salesforce integration with Hermes](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260509/20260509_marketing_architecture_01.webp)
*[아키텍처] Salesforce integration with Hermes*
*출처: [How to integrate Salesforce with Hermes](https://composio.dev/toolkits/salesforce/framework/hermes-agent)*


**결론**: AI/에이전트 분야에서 "Hermes Agent"는 사실상 [NousResearch가 출시한 자체 개선형 자율 에이전트](https://github.com/nousresearch/hermes-agent)를 지칭한다. 이하 본문은 NousResearch Hermes Agent에 집중한다.

---

## 1. 주요 관심 이슈

| 이슈 | 영향 | CTO 의사결정 포인트 |
|------|------|-------------------|
| 자체 개선 학습 루프 | 시간 경과에 따른 운영 비용 절감 | 도메인 특이성 한계를 어떻게 보완할 것인가 |
| 함수 호출 91% 정확도 | 에이전트 신뢰성 확보 | 깊이 중첩 스키마(3+ 레벨 $ref) 한계는 우회 가능한가 |
| MIT 라이선스 + 오픈 가중치 | 데이터 주권 + 비용 절감 | 자체 호스팅 인프라 운영 역량이 충분한가 |
| v0.x 단계 | API 안정성 미보장 | v1.0 도달까지 6개월 이상 대기 가능한가 |
| 200+ 모델 지원 | 벤더 락인 회피 | 멀티 모델 라우팅으로 40~60% 비용 절감 가능성 |
| 7가지 터미널 백엔드 | 배포 유연성 | Modal·Daytona 서버리스 영속성 활용 시 비용 모델 |

---

## 2. 배경과 현황 — Nous Research와 Hermes 계열의 진화

### 2.1 Nous Research의 정체성

Nous Research는 오픈소스 LLM 커뮤니티에서 가장 활발한 신생 AI 연구소 중 하나다. Ryan Teknium, Jeffrey Quesnelle, Chen Guang을 중심 저자로 하여 [Hermes 3 Technical Report(arXiv:2408.11857)를 2024년 8월 15일 발표했고](https://arxiv.org/abs/2408.11857), Llama 3.1 herd(8B/70B/405B)를 베이스로 한 instruct 및 tool use 모델을 공개했다. 405B 버전은 오픈 가중치 모델 중 여러 공개 벤치마크에서 SOTA를 달성했다.

### 2.2 Hermes 계열의 진화 타임라인

| 시점 | 모델/제품 | 핵심 특징 |
|------|----------|---------|
| 2023~2024 초 | Nous Hermes 13B (Llama, Llama 2 기반) | 일반 용도 instruct 모델 |
| 2024 5월 | Hermes 2 Pro Llama-3 8B | Function Calling + Structured Output 전용 토큰 도입 |
| 2024 8월 | Hermes 3 (8B/70B/405B) | Llama 3.1 베이스, 128K 컨텍스트, 오픈 SOTA |
| 2025 | DeepHermes-3-Llama-3-8B-Preview | 추론 강화 프리뷰 |
| 2026 2월 | **Hermes Agent v0.1** | 자체 개선 학습 루프 + 다중 플랫폼 게이트웨이 |
| 2026 4~5월 | Hermes Agent v0.13 | Tenacity 재시도, 멀티 에이전트 칸반, /goal 명령, 플러그블 프로바이더 |

### 2.3 시장 컨텍스트

[2026년 5월 기준 AI 에이전트 프레임워크 시장은 LangGraph(프로덕션 readiness 우위), CrewAI(개발 속도 우위), AutoGen(유지보수 모드), Hermes Agent(자체 개선·자율성 우위)의 4파전 구도다](https://markaicode.com/vs/hermes-vs-ai-agent-frameworks/). Hermes Agent는 "24/7 클라우드 자율 운영"이라는 빈 영역을 정조준했고, 2개월 만에 GitHub 95,600 스타로 시장의 즉각적 호응을 확인했다.

---

## 3. 심층 분석 (1) — 기술적 특징

### 3.1 모델 베이스와 아키텍처

Hermes Agent는 모델과 에이전트 프레임워크가 분리된 구조다. 모델 계층은 [Hermes 3 Llama-3.1-8B/70B/405B](https://huggingface.co/NousResearch/Hermes-3-Llama-3.1-8B)를 기본 권장하지만, 사용자가 OpenRouter를 통해 200+ 모델, OpenAI, Anthropic, Nous Portal, NVIDIA NIM(Nemotron), Xiaomi MiMo, z.ai/GLM, Kimi/Moonshot, MiniMax, Hugging Face, 자체 엔드포인트 등 어떤 LLM도 백엔드로 사용할 수 있다.

![[인물] We’re on a journey to advance and democratize artificial intelligence through open source and open science.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260509/20260509_marketing_person_02.webp)
*[인물] We’re on a journey to advance and democratize artificial intelligence through open source and open science.*
*출처: [NousResearch/Hermes-3-Llama-3.1-8B · Hugging Face](https://huggingface.co/NousResearch/Hermes-3-Llama-3.1-8B)*


에이전트 프레임워크 자체는 세 계층 아키텍처를 갖는다.

```
BaseEnv (Atropos 기반)
   └─ HermesAgentBaseEnv (Hermes 통합)
         └─ 사용자 정의 환경 (TerminalTestEnv, HermesSweEnv 등)
```

각 환경은 5가지 메서드(setup, get_next_item, format_prompt, compute_reward, evaluate)를 구현하며, 핵심 컴포넌트는 [HermesAgentLoop(128 스레드 풀에서 도구 호출 실행하는 다중 턴 엔진)와 ToolContext(보상 함수에 롤아웃 샌드박스 직접 접근 제공)다](https://hermes-agent.nousresearch.com/docs/developer-guide/environments).

### 3.2 Hermes 3 모델 학습 레시피

Hermes 3 Technical Report에 명시된 학습 레시피는 SFT + DPO 2단계다.

| 항목 | 8B | 70B | 405B |
|------|-----|------|-------|
| GPUs | 48 | 48 | 128 (16 HGX × 8 H100) |
| Batch size | 48 | 48 | 128 |
| Learning rate | 7×10⁻⁶ | 7×10⁻⁶ | 3.5×10⁻⁶ |
| Training time (GPU시간) | 147 | 648 | 2,086 |
| Selected epoch | 4 | 3 | 4 |
| Context length | 128K (131,072) | 128K | 128K |

데이터 믹스는 총 390M 토큰으로 구성된다.

| 카테고리 | 비율 | 토큰 |
|---------|------|------|
| General Instructions | 60.6% | 236M |
| Domain Expert | 12.8% | 50M |
| Math | 6.7% | 26M |
| Roleplaying | 6.1% | 24M |
| Coding | 4.5% | 18M |
| Tool Use, Agentic, RAG | 4.3% | 17M |
| Content Generation | 3.0% | 12M |
| Steering, Alignment | 2.5% | 10M |

DPO는 LoRA(r=32, α=16, dropout 0.05) 어댑터로 적용되었으며, 8B 모델 기준 SFT vs SFT+DPO 비교에서 GPT4All 72.03 → 72.30, AGIEval 40.17 → 41.26, TruthfulQA 56.43 → 58.69, MT-Bench 8.18 → 8.27의 소폭 개선을 보였다(출처: Hermes 3 Technical Report Table 4).

### 3.3 Function Calling / Tool Use 능력

Hermes 3는 ChatML 프롬프트 포맷을 사용하며, 도구 사용은 전용 토큰 `<tools>`, `<tool_call>`, `<tool_response>`로 표현된다([Hugging Face 모델 카드](https://huggingface.co/NousResearch/Hermes-3-Llama-3.1-8B)).

함수 호출 시스템 프롬프트 예시:

```
<|im_start|>system
You are a function calling AI model. You are provided with function 
signatures within <tools></tools> XML tags. You may call one or more 
functions to assist with the user query.
<tools>
{"name": "get_stock_fundamentals", "description": "...", "parameters": {...}}
</tools>
<|im_end|>
```

응답 형식:

```
<|im_start|>assistant
<tool_call>
{"arguments": {"symbol": "TSLA"}, "name": "get_stock_fundamentals"}
</tool_call>
<|im_end|>
```

또한 SCRATCHPAD, REASONING, INNER_MONOLOGUE, PLAN, EXECUTION, REFLECTION, THINKING, SOLUTION, EXPLANATION, UNIT_TEST 등 특수 토큰을 학습에 활용해 추론 과정을 명시적으로 표현하도록 학습되었다(Hermes 3 Technical Report Section 2.1).

### 3.4 자체 개선 학습 루프

Hermes Agent의 가장 차별적인 기술 요소는 **자동 스킬 생성**이다. 동작 방식은 다음과 같다.

1. **트리거**: 5회 이상 도구 호출이 발생한 복잡한 작업이 종료되면 자동 발화.
2. **스킬 문서화**: 에이전트가 (a) 접근 방식, (b) 부딪힌 엣지 케이스, (c) 작업 완료에 필요했던 도메인 지식을 캡처해 스킬 파일로 저장.
3. **포터블**: 스킬 파일은 [agentskills.io 호환 포맷으로 다른 사용자/조직과 공유 가능](https://hermes-agent.nousresearch.com/).
4. **재사용**: 다음 유사 작업 도착 시 처음부터 추론하지 않고 관련 스킬을 로드.
5. **메모리 시스템**: FTS5 기반 크로스 세션 회상 + Honcho 변증법 기반 사용자 모델링으로 누적 학습.

[Nous Research 내부 벤치마크 결과 자체 생성 스킬 20개 이상을 갖춘 에이전트는 동일 도메인 후속 작업을 40% 빠르게 완료한다](https://hermes-agent.nousresearch.com/). 단, 이 개선은 도메인 특이적이며 "GitHub PR 요약"에서 학습한 스킬이 "DB 마이그레이션 계획"으로 전이되지는 않는다는 한계가 명시되어 있다.

### 3.5 멀티 에이전트 지원

병렬 서브에이전트(parallel subagents) 생성을 네이티브로 지원한다. 메인 에이전트는 자체 도구를 갖춘 독립 서브에이전트를 spawn하여 전문 작업을 위임할 수 있고, [v0.13 기준 멀티 에이전트 칸반 보드 UI를 통해 작업 진행 상황을 시각화한다](https://blakecrosley.com/guides/hermes/).

### 3.6 Atropos RL 통합과 벤치마크 환경

Hermes Agent는 [Atropos RL 훈련 프레임워크와 통합되어 세 가지 워크플로우를 지원한다](https://hermes-agent.nousresearch.com/docs/developer-guide/environments).

| 모드 | 명령어 | 용도 |
|------|--------|------|
| evaluate | `evaluate` | 벤치마크 실행 |
| process | `process` | SFT 데이터 생성 (JSONL 출력) |
| serve | `serve` | Atropos API와 연결하여 GRPO 기반 RL 훈련 |

지원 벤치마크는 다음과 같다.

| 벤치마크 | 작업 수 | 평가 시간/비용 | 특징 |
|---------|---------|--------------|------|
| TerminalBench2 | 89개 | 2~4시간 / $50~200 | Docker 샌드박스, 표준 터미널 작업 |
| TBLite (OpenThoughts) | 100개 (Easy 40, Medium 26, Hard 26, Extreme 8) | TB2 대비 2.6~8× 빠름 | TB2와 r=0.911 상관 |
| YC-Bench | 다중 턴 | 로컬 백엔드 지원 | AI 스타트업 CEO 역할, 수백 턴 전략적 일관성 평가 |

---

## 4. 심층 분석 (2) — 사용방법

### 4.1 설치

플랫폼별 한 줄 설치 스크립트를 제공한다([공식 Quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart)).

**Linux/macOS/WSL2/Termux**:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.zshrc   # 또는 ~/.bashrc
```

**Windows (PowerShell)**:

```powershell
irm https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.ps1 | iex
```

### 4.2 의존성

| 분류 | 항목 |
|------|------|
| 필수 | uv (패키지 관리자), Python 3.11+, Node.js, ripgrep, ffmpeg |
| 선택 | 음성 처리(termux 제외), MCP 도구 |
| LLM 요구사항 | **최소 64,000 토큰 컨텍스트 윈도우** |

### 4.3 LLM 프로바이더 설정

대화형 설정:

```bash
hermes model
```

CLI 설정:

```bash
hermes config set model anthropic/claude-opus-4.6
hermes config set OPENROUTER_API_KEY sk-or-...
```

설정값 저장 위치:
- 비밀 정보: `~/.hermes/.env`
- 일반 설정: `~/.hermes/config.yaml`

### 4.4 첫 실행

```bash
hermes            # 클래식 CLI
hermes --tui      # 최신 TUI (권장)
hermes --continue # 마지막 세션 재개
```

### 4.5 주요 명령어

| 명령어 | 기능 |
|--------|------|
| `hermes` | 대화 시작 |
| `hermes model` | LLM 프로바이더 선택 |
| `hermes tools` | 도구 설정 |
| `hermes gateway` | 메시징 게이트웨이 시작 (Telegram/Discord/Slack/WhatsApp/Signal/Email) |
| `hermes setup` | 전체 설정 마법사 |
| `hermes doctor` | 문제 진단 |
| `hermes claw migrate` | OpenClaw에서 마이그레이션 |

### 4.6 Hermes-Function-Calling 단독 사용

[Hermes-Function-Calling 레포](https://github.com/NousResearch/Hermes-Function-Calling)는 Hermes Pro LLM의 function calling을 단독으로 사용하기 위한 코드를 제공한다. 기본 모델은 `NousResearch/Hermes-2-Pro-Llama-3-8B`다.

```bash
git clone https://github.com/NousResearch/Hermes-Function-Calling
cd Hermes-Function-Calling
pip install -r requirements.txt

# Function calling 추론
python functioncall.py --query "I need the current stock price of Tesla (TSLA)"

# JSON Mode 추론
python jsonmode.py --query "Please return a json object to represent Goku..."
```

주요 명령어 인자:

| 인자 | 기본값 | 설명 |
|------|--------|------|
| `--model_path` | NousResearch/Hermes-2-Pro-Llama-3-8B | 모델 폴더 경로 |
| `--chat_template` | chatml | 프롬프트 포맷 |
| `--load_in_4bit` | False | 4bit 로딩 옵션 |
| `--max_depth` | 5 | 최대 재귀 반복 횟수 |

핵심 스크립트는 functions.py(함수·도구 정의), functioncall.py(메인 추론 엔트리), prompter.py(프롬프트 생성), schema.py(Pydantic 모델)로 구성된다. 최근 [LangChain 통합 PR이 머지](https://github.com/NousResearch/Hermes-Function-Calling/pull/45)되어 LangChain 에이전트 내에서 Hermes 도구를 호출 가능하다.

### 4.7 Hermes 3 모델 직접 서빙 (vLLM)

```bash
pip install vllm
vllm serve "NousResearch/Hermes-3-Llama-3.1-8B"

curl -X POST "http://localhost:8000/v1/chat/completions" \
  -H "Content-Type: application/json" \
  --data '{
    "model": "NousResearch/Hermes-3-Llama-3.1-8B",
    "messages": [{"role": "user", "content": "What is the capital of France?"}]
  }'
```

SGLang으로 서빙:

```bash
pip install sglang
python3 -m sglang.launch_server \
    --model-path "NousResearch/Hermes-3-Llama-3.1-8B" \
    --host 0.0.0.0 \
    --port 30000
```

### 4.8 HuggingFace Transformers 직접 호출

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

tokenizer = AutoTokenizer.from_pretrained("NousResearch/Hermes-3-Llama-3.1-8B")
model = AutoModelForCausalLM.from_pretrained("NousResearch/Hermes-3-Llama-3.1-8B")

messages = [
    {"role": "user", "content": "Who are you?"},
]
inputs = tokenizer.apply_chat_template(
    messages,
    add_generation_prompt=True,
    tokenize=True,
    return_dict=True,
    return_tensors="pt",
).to(model.device)

outputs = model.generate(**inputs, max_new_tokens=40)
print(tokenizer.decode(outputs[0][inputs["input_ids"].shape[-1]:]))
```

### 4.9 배포 백엔드 7종

[Hermes Agent는 7가지 터미널 백엔드를 지원한다](https://github.com/nousresearch/hermes-agent).

| 백엔드 | 특징 | 적합 시나리오 |
|--------|------|--------------|
| local | 로컬 머신 직접 실행 | 개발/테스트 |
| Docker | 컨테이너 격리 | 재현 가능 환경 |
| SSH | 원격 서버 실행 | VPS 배포 |
| Singularity | HPC 환경 | 학술/연구 |
| **Modal** | 서버리스 영속성 | 유휴 시간 제로 비용 |
| **Daytona** | 서버리스 영속성 | 유휴 시간 제로 비용 |
| Vercel Sandbox | 엣지 배포 | 짧은 작업, 글로벌 분산 |

Modal과 Daytona는 서버리스 영속성을 제공하여 에이전트 환경이 유휴 시 hibernate되었다가 요청 시 깨어나는 구조를 채택한다. 비용은 활성 시간에만 발생한다.

### 4.10 MCP (Model Context Protocol) 통합

Hermes Agent는 [MCP를 out-of-the-box로 지원한다](https://hermes-agent.nousresearch.com/docs/integrations/providers). MCP는 AI 에이전트가 외부 도구·데이터 소스에 표준 인터페이스로 연결하는 오픈 표준이다. 어떤 MCP 서버에도 연결 가능하며, 68개의 내장 도구를 기본 제공한다.

---

## 5. 심층 분석 (3) — 활용 예시

### 5.1 공식 Use Case 10선

[Nous Research 공식 User Stories](https://hermes-agent.nousresearch.com/docs/user-stories)와 [Hostinger 튜토리얼](https://www.hostinger.com/tutorials/hermes-agent-use-cases)에서 정리된 주요 활용 사례는 다음과 같다.

![[아키텍처] An infographic of Hermes Agent automating system tasks with plain English commands](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260509/20260509_marketing_architecture_02.webp)
*[아키텍처] An infographic of Hermes Agent automating system tasks with plain English commands*
*출처: [Hermes Agent use cases: 10 examples of what you can do](https://www.hostinger.com/tutorials/hermes-agent-use-cases)*


| # | Use Case | 핵심 가치 |
|---|----------|---------|
| 1 | 개인 비서 자동화 (프로젝트 컨텍스트 주 단위 기억) | 컨텍스트 스위칭 비용 절감 |
| 2 | 콘텐츠 파이프라인 (리서치 → 초안 → 검토) | 단일 프롬프트가 다단 워크플로우로 |
| 3 | 병렬 서브에이전트 위임 | 작업 처리량 N배 |
| 4 | 셸 명령 실행 + 서버 관리 (채팅 창에서) | DevOps 진입장벽 하락 |
| 5 | Stripe·Notion·GitHub 외부 API 통합 | 스케줄된 잡 자동화 |
| 6 | 배포 자동화 (과거 배포에서 학습) | 배포 실패 패턴 누적 학습 |
| 7 | 일일 브리핑 + PR 리뷰 + 모니터링 알림 | 정보 푸시 자동화 |
| 8 | 24/7 AI Product Manager | 백로그 관리, 이슈 트리아지 |
| 9 | 리서치 에이전트 (논문 → 요약 → DB) | 지식 증류 자동화 |
| 10 | Salesforce 영업 사이클 자동화 (Composio Connect 경유) | CRM 자동화 |

### 5.2 Hermes 3 벤치마크 점수 — 405B vs Llama 3.1 Instruct 405B

[Hermes 3 Technical Report Table 5의 최종 다운스트림 평가 결과](https://arxiv.org/abs/2408.11857)다(405B는 FP8 양자화로 평가).

| Metric | Hermes 3 405B | Llama 3.1 Instruct 405B | Hermes 3 70B | Llama 3.1 Instruct 70B | Hermes 3 8B | Llama 3.1 Instruct 8B |
|--------|--------------|------------------------|--------------|------------------------|-------------|----------------------|
| AGIEval (0-shot) | **61.84** | 58.60 | **56.18** | 48.26 | **41.26** | 40.49 |
| ARC-C (0-shot) | **69.45** | 66.04 | **65.53** | 63.40 | **58.11** | 55.12 |
| ARC-E (0-shot) | **86.24** | 85.40 | 82.95 | 83.67 | **80.05** | 79.71 |
| BoolQ (0-shot) | 88.93 | **89.52** | **88.04** | 87.76 | **84.95** | 84.01 |
| BBH (3-shot) | 75.37 | **76.25** | 67.82 | **69.24** | **52.94** | 48.83 |
| GPQA (0-shot) | **44.84** | 42.66 | 37.67 | **40.09** | 29.36 | **30.62** |
| Hellaswag (10-shot) | **90.19** | 88.34 | **88.19** | 86.42 | **82.83** | 80.01 |
| IFEval (Strict) | 84.87 | **87.09** | 81.21 | **87.25** | 62.25 | **80.15** |
| MATH Lvl 5 (4-shot) | 30.85 | **35.98** | 20.80 | **29.24** | 7.48 | **8.91** |
| MMLU (5-shot) | 85.02 | **86.14** | 79.09 | **82.27** | 64.79 | **68.05** |
| MMLU-PRO (5-shot) | 54.14 | **63.51** | 47.24 | **52.94** | 32.08 | **35.77** |
| MT-Bench (Avg.) | 8.93 | **9.17** | **8.99** | 8.93 | 8.27 | **8.39** |
| MuSR (0-shot) | **48.26** | 47.58 | **50.67** | 47.08 | **43.52** | 38.23 |
| OpenbookQA (0-shot) | **48.80** | 48.60 | **49.40** | 47.20 | **47.80** | 43.20 |
| PiQA (0-shot) | **85.96** | 84.93 | **84.44** | 83.73 | 80.25 | **81.01** |
| TruthfulQA (MC2 0-shot) | **65.57** | 64.83 | **63.29** | 59.91 | **58.69** | 53.99 |
| Winogrande (5-shot) | 86.27 | **86.82** | 83.19 | **85.00** | 77.74 | **77.90** |

(굵은 글씨가 더 높은 점수)

**해석**: Hermes 3 405B는 일반 추론·세계 지식·진실성(AGIEval, ARC-C, GPQA, Hellaswag, MuSR, TruthfulQA, OpenbookQA, PiQA)에서 Llama 3.1 Instruct 405B를 상회한다. 반면 수학 집약 작업(MATH Lvl 5, MMLU-PRO)과 엄격 지시 따르기(IFEval Strict)에서는 Llama 3.1 Instruct가 유리하다. 이는 Hermes 3가 "neutrally-aligned"되어 사용자 시스템 프롬프트에 충실히 따르도록 학습된 결과로 해석된다(Hermes 3 Technical Report Section 1).

### 5.3 함수 호출 정확도 — Berkeley BFCL v3

[Markaicode가 정리한 2026년 5월 기준 BFCL v3 결과](https://markaicode.com/ai-agents-hermes-3-deep-dive/):

| 모델 | BFCL v3 도구 호출 정확도 |
|------|------------------------|
| **Hermes 3 8B** | **91%** |
| Llama 3.1 8B | 85% |
| Mistral 7B | 78% |

추가 정성 결과로 100회 평가 중 Hermes 3는 94회 유효한 JSON을 생성했고 base Llama는 71회에 그쳤다. ChatML tool-call 포맷은 Q4_K_M 양자화에서도 파싱 오류율 4% 미만을 유지했고, 20+ 턴 동안 tool_call 래퍼 일관성을 보였다(대부분 7B 모델은 8턴에서 포맷 일관성 상실).

### 5.4 로컬 추론 성능

| 환경 | 토큰/초 | VRAM 사용량 |
|------|--------|------------|
| RTX 4090 (Q4_K_M) | 18 tok/s | 5.5GB |
| M2 Max (Q4_K_M) | 11 tok/s | 5.5GB |
| 최소 요구 VRAM | - | 8GB |

[Hermes 3 8B를 Ollama로 실행하면 GPT-4o 백엔드 LangGraph 대비 함수 호출 정확도 3점 이내 + 클라우드 의존성 제로](https://markaicode.com/vs/hermes-vs-ai-agent-frameworks/)를 달성한다.

### 5.5 커뮤니티 사용자 사례

| 사례 | 출처 |
|------|------|
| 24/7 AI Product Manager 구축 | [Userorbit](https://userorbit.com/blog/getting-started-with-hermes-agent) |
| Telegram + LightRAG 통합 + 스킬 생성 | [OnlyTerp/hermes-optimization-guide](https://github.com/OnlyTerp/hermes-optimization-guide) |
| awesome-hermes-agent 큐레이션 (스킬·도구·통합) | [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) |
| 자체 진화 (DSPy + GEPA, ICLR 2026 Oral) | [hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) |

### 5.6 모델 다운로드 통계

[Hermes-3-Llama-3.1-8B는 Hugging Face에서 월 199,566회 다운로드된다](https://huggingface.co/NousResearch/Hermes-3-Llama-3.1-8B). Hermes 3 405B Instruct는 [OpenRouter에서 무료 티어로 제공된다](https://openrouter.ai/nousresearch/hermes-3-llama-3.1-405b:free).

---

## 6. 심층 분석 (4) — 마케팅 포지셔닝

### 6.1 경쟁 프레임워크 비교표

[Markaicode와 OpenAgents의 2026 비교 분석](https://openagents.org/blog/posts/2026-02-23-open-source-ai-agent-frameworks-compared)을 종합한 핵심 비교표다.

| 항목 | Hermes Agent | LangGraph | CrewAI | AutoGen | OpenAI Assistants |
|------|-------------|-----------|--------|---------|------------------|
| **라이선스** | MIT | MIT | MIT | MIT | Proprietary (OpenAI ToS) |
| **모델 베이스** | 모델 무관 (Hermes 3 권장) | 모델 무관 | 모델 무관 | 모델 무관 | OpenAI 모델 전용 |
| **Function Calling 지원** | 91% (BFCL v3, Hermes 3 8B) | 백엔드 모델 의존 | 백엔드 모델 의존 | 백엔드 모델 의존 | OpenAI 네이티브 |
| **멀티 에이전트** | ✅ 병렬 서브에이전트 + 칸반 | ✅ 그래프 노드 | ✅ 역할 기반 팀 | ✅ 대화형 디베이트 | ❌ 단일 어시스턴트 |
| **자체 개선 학습** | ✅ 자동 스킬 생성 (40% 속도 개선) | ❌ | ❌ | ❌ | ❌ (Threads는 단순 메모리) |
| **메모리 아키텍처** | FTS5 + Honcho | LangSmith 체크포인팅 | 기본 메모리 | 기본 메모리 | Threads (제한적) |
| **MCP 지원** | ✅ Out-of-the-box | 부분 지원 | 부분 지원 | 부분 지원 | ❌ |
| **배포 옵션** | 7종 (local/Docker/SSH/Singularity/Modal/Daytona/Vercel) | LangSmith 호스팅 + 자체 | 자체 호스팅 + 클라우드 | 자체 호스팅 | OpenAI 호스팅만 |
| **데모 구축 시간** | 2~5일 | 10~14일 | 2~3일 | 5~7일 | 1~2일 |
| **프로덕션 readiness** | 중 (v0.x) | 높음 | 중 | 중 (유지보수 모드) | 높음 (단, 벤더 락인) |
| **관측성** | 내장 로깅 + Atropos | LangSmith (강력) | 기본 | AG2 향상 | OpenAI Dashboard |
| **장기 자율 운영** | ✅ 핵심 설계 원칙 | ⚠️ 가능하나 비핵심 | ⚠️ 가능하나 비핵심 | ⚠️ 제한적 | ❌ |
| **데이터 주권** | ✅ 완전 자체 호스팅 가능 | ✅ | ✅ | ✅ | ❌ |
| **GitHub 스타 (2026.5)** | 139k+ | (대규모) | (대규모) | (유지보수) | N/A |
| **자체 호스팅 최소 비용** | $5/월 VPS + LLM API | LLM API + 옵션 LangSmith | LLM API | LLM API | OpenAI API only |

(굵은 ✅는 명확한 경쟁 우위)

### 6.2 차별점 — Hermes Agent의 4가지 고유 가치

1. **시간이 자산이 되는 에이전트**: 자체 스킬 생성으로 사용 기간이 길수록 더 효율적이 된다. 다른 프레임워크는 시간이 흘러도 같은 작업에 같은 토큰을 쓴다.
2. **명시적 24/7 자율 설계**: "independent of local devices"가 설계 원칙으로 명시되어 있어, 장기 자율 운영이 부산물이 아니라 핵심 의도다.
3. **6가지 메시징 게이트웨이 통합**: Telegram·Discord·Slack·WhatsApp·Signal·Email·Teams 등 15+ 플랫폼에 게이트웨이 프로세스 1개로 통합된다. 다른 프레임워크는 통합을 직접 작성해야 한다.
4. **모델 자유 + 오픈 가중치 권장**: Hermes 3가 권장 모델이지만 200+ 모델 어디든 백엔드로 사용 가능. 벤더 락인 방지 + 모델 진화에 따른 즉시 업그레이드.

### 6.3 타깃 세그먼트

| 세그먼트 | Hermes Agent 적합도 | 이유 |
|---------|-------------------|------|
| **AI 우선 스타트업 (50명 이하)** | ★★★★★ | MIT 라이선스 + $5/월 VPS + 자체 호스팅. 학습 효과 누적이 가장 큰 이득 |
| **R&D 조직 / 리서치 랩** | ★★★★★ | 리서치 자동화·논문 요약·실험 추적에 자체 학습 효과 직결 |
| **DevOps 팀** | ★★★★☆ | 셸 명령·서버 관리·배포 자동화에 Hermes의 도구 호출 정확도가 적합 |
| **콘텐츠 / 마케팅 팀** | ★★★★☆ | 다단 콘텐츠 파이프라인 자동화. v0.x 안정성 이슈 수용 가능 |
| **엔터프라이즈 IT (1,000명+)** | ★★☆☆☆ | v1.0 전까지 LangGraph + LangSmith가 안전 |
| **금융·의료 컴플라이언스 영역** | ★☆☆☆☆ | 감사 로그 표준화 미흡, v1.0 도달 후 재검토 권장 |

### 6.4 가격 / 라이선스

| 항목 | 정책 |
|------|------|
| Hermes Agent 본체 | **무료 (MIT 라이선스)** |
| Hermes 3 모델 가중치 | **무료 (Llama 3 라이선스)** |
| Hermes-Function-Calling | **무료 (GitHub 공개)** |
| 추가 비용 | LLM 추론 비용 (사용 프로바이더 종속) |
| 자체 호스팅 최소 비용 | $5/월 VPS + 모델 추론 |
| Modal/Daytona 서버리스 | 활성 시간 종량제 (유휴 시 거의 0) |

엔터프라이즈 비용 절감 메커니즘 3가지([Markaicode 분석](https://markaicode.com/how-companies-use-hermes-agent-reduce-costs/)):

1. **멀티 모델 라우팅** — 단순 작업은 저비용 모델, 복잡 작업은 고비용 모델로 라우팅하여 **40~60% 비용 절감**.
2. **지연 스킬 로딩** — 필요한 스킬만 컨텍스트에 로드하여 **요청당 약 18% 토큰 절감**.
3. **MIT 라이선스 자체 호스팅** — 클라우드 의존성 제거.

---

## 7. 전략적 인사이트

### 7.1 CTO를 위한 의사결정 프레임워크

다음 5개 질문에 모두 yes라면 Hermes Agent 도입 가치가 높다.

1. 사용 케이스가 24/7 자율 운영을 요구하는가?
2. 시간 경과에 따른 학습 가치(반복 작업 누적 자동화)가 있는가?
3. 6개월 내 v1.0 도달까지의 API 변경 리스크를 수용 가능한가?
4. 자체 호스팅 인프라 운영 역량(Docker, SSH, 모니터링)이 충분한가?
5. 보안 검토를 통과할 수 있는 격리된 use case가 있는가?

### 7.2 PoC 권장 순서

| 단계 | 기간 | 목표 |
|------|-----|------|
| 1주차 | 환경 구축 | Hermes Agent 설치 + Hermes 3 8B 로컬 서빙 (vLLM) + 첫 대화 |
| 2주차 | 도구 통합 | MCP 서버 1개 연결 (예: GitHub MCP) + 기본 워크플로우 1개 |
| 3주차 | 메시징 게이트웨이 | Slack 또는 Discord 게이트웨이 활성화 + 팀 사용 시작 |
| 4주차 | 스킬 자체 생성 검증 | 5+ 도구 호출 작업 10회 반복 후 스킬 생성 확인 + 재실행 시 속도 측정 |
| 5~6주차 | 멀티 에이전트 | 병렬 서브에이전트로 콘텐츠 파이프라인 또는 리서치 자동화 구축 |
| 7~8주차 | 비용 최적화 | 멀티 모델 라우팅 + 지연 스킬 로딩 + 베이스라인 대비 비용 측정 |

### 7.3 도입 후 KPI 설계

| KPI | 측정 방법 | 목표 |
|-----|---------|------|
| 도구 호출 정확도 | 자체 BFCL 스타일 테스트셋 | 90%+ |
| 스킬 자동 생성 누적 | `~/.hermes/skills/` 카운트 | 도입 6개월 시점 50개+ |
| 동일 도메인 후속 작업 속도 | 첫 실행 vs N+1 실행 토큰 비교 | -40% (Nous 내부 결과 기준) |
| 멀티 모델 라우팅 비용 절감 | 전월 대비 LLM API 비용 | -40~60% |
| 게이트웨이 가동률 | hermes gateway 24/7 uptime | 99%+ |

---

## 8. 리스크와 대응 방안

| 리스크 | 영향 | 대응 방안 |
|--------|------|----------|
| **v0.x API 불안정** | 마이너 버전 간 breaking change | 버전 핀 고정, 자체 fork 운영, v1.0 도달까지 대기 |
| **깊이 중첩 스키마 한계** (3+ 레벨 $ref) | 복잡 엔터프라이즈 스키마 처리 실패 | 70B 또는 405B로 업그레이드 또는 GPT-4o/Claude로 폴백 |
| **도메인 전이 한계** | 학습한 스킬이 다른 도메인으로 전이 안 됨 | 도메인별 별도 인스턴스 운영, 스킬 카탈로그 관리 |
| **모델 추론 비용** | 405B는 여전히 고비용 | 8B 로컬 + 멀티 모델 라우팅으로 단순 작업 처리 |
| **컴플라이언스 미성숙** | 감사 로그·접근 제어 표준화 부족 | 고객 대면·금융·의료 영역은 v1.0 도달 후 재평가 |
| **자체 호스팅 운영 부담** | DevOps 역량 필요 | Modal/Daytona 서버리스 백엔드로 운영 부담 경감 |
| **커뮤니티 의존성** | 핵심 기여자 이탈 시 발전 둔화 | Nous Research 본체가 안정적이며 ICLR 2026 Oral 채택으로 학술적 모멘텀 보유 |
| **추론 능력 한계** | "Hermes 3 doesn't reason better than Llama 3.1" | 추론은 Plan-Execute 패턴으로 외부 추론 모델(o1, Claude)에 위임 |

---

## 9. 전망 — 6~12개월 시나리오

| 시나리오 | 확률 | 시그널 |
|---------|------|--------|
| **v1.0 도달 + 엔터프라이즈 채택 가속** | 높음 | ICLR 2026 Oral, GitHub 139k+ 스타, 활발한 PR/커뮤니티 |
| **Hermes 4 출시 + 더 강한 추론** | 중간 | 이미 Hermes-4.3-36B가 Hugging Face에 등장 |
| **Microsoft/Google 진영 자체 개선 에이전트 출시** | 중간 | AutoGen 유지보수 모드 + Microsoft Agent Framework 강화 흐름 |
| **MCP 표준화 가속 + 도구 생태계 확장** | 높음 | 68개 내장 도구 + agentskills.io 큐레이션 활성화 |
| **추론·자율 모델과의 컴포지션 패턴 정착** | 높음 | Hermes(도구 호출) + o1/Claude(추론) 분업 패턴 확산 |

---

## 10. 결론 + Call to Action

Hermes Agent는 "시간이 흐를수록 더 똑똑해지는 24/7 자율 AI 에이전트"라는 명확한 영역을 점유했다. MIT 라이선스, 91% 함수 호출 정확도, 7가지 배포 백엔드, 자동 스킬 생성, 200+ 모델 호환이라는 조합은 2026년 5월 기준 어떤 경쟁 프레임워크도 동시에 갖추지 못한 차별 자산이다. 다만 v0.x 단계의 API 불안정성과 도메인 전이 한계, 깊이 중첩 스키마 처리 한계는 도입 시 명확히 인지해야 한다.

**CTO·테크리드를 위한 즉시 실행 액션**:

1. **이번 주**: `curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash`로 개발자 1명 PoC 환경 구축. 64K+ 컨텍스트 LLM 프로바이더 1개 연결.
2. **이번 달**: 사내 반복 작업(예: PR 리뷰 요약, 일일 리서치 브리핑) 1개를 Hermes Agent로 이관 후 4주간 스킬 생성 누적 측정.
3. **3개월 내**: 멀티 모델 라우팅 + 지연 스킬 로딩 적용. 베이스라인 대비 LLM 비용 절감률을 정량화.
4. **6개월 내**: v1.0 도달 시점 평가 후 엔터프라이즈 핵심 워크플로우 1개에 정식 도입 여부 결정.

**참고 자원**:
- 공식 사이트: [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/)
- GitHub: [NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)
- Hermes 3 Technical Report: [arXiv:2408.11857](https://arxiv.org/abs/2408.11857)
- Hermes-Function-Calling: [GitHub](https://github.com/NousResearch/Hermes-Function-Calling)
- Hugging Face 모델: [NousResearch/Hermes-3-Llama-3.1-8B](https://huggingface.co/NousResearch/Hermes-3-Llama-3.1-8B)
- 자체 진화 연구: [hermes-agent-self-evolution (ICLR 2026 Oral)](https://github.com/NousResearch/hermes-agent-self-evolution)

---

## 부록 A — 동명 후보 보충 정보

### A.1 Hermes Parcel (Evri)

영국의 물류 회사로, AI 에이전트 또는 LLM과는 무관하다. 2022년 Evri로 리브랜딩되었으며 본 리포트의 범위에서 제외된다.

### A.2 MarbleAI Hermes

검색 시점에 명확한 독립 제품으로 식별되지 않았다. AI/에이전트 분야에서 "Hermes Agent"는 사실상 NousResearch 제품을 지칭하는 것으로 결론지었다.

### A.3 Salesforce + Hermes 통합

Salesforce 자체가 만든 별도 Hermes 제품이 아니라, [Composio Connect를 통해 NousResearch Hermes Agent가 Salesforce에 통합되는 사용 사례](https://composio.dev/toolkits/salesforce/framework/hermes-agent)다. Salesforce 통합 시 Hermes는 opportunity 클로닝, 제품 추가, 영업 사이클 관리 등을 자동화할 수 있다.

### A.4 그리스 신화 Hermes

신들의 메신저 역할을 하는 그리스 신으로, NousResearch가 모델·에이전트 명명에 사용한 모티프로 추정된다(공식 문서에 명시는 없음). 본 리포트와 무관.

---

## 부록 B — Q&A (예상 질문)

**Q1. Hermes Agent v0.x를 프로덕션에 쓸 수 있는가?**
A. 사용 사례에 따라 다르다. 내부 툴링·리서치·콘텐츠 파이프라인은 적합. 고객 대면·컴플라이언스 민감 영역은 v1.0 도달까지 대기 권장.

**Q2. Hermes 3 8B와 405B 중 무엇을 써야 하나?**
A. 도구 호출 워크플로우는 8B로 충분하다(BFCL v3 91%). 405B는 일반 추론·세계 지식이 필요한 작업에서 가치 발생.

**Q3. LangGraph와 Hermes Agent 중 무엇을 선택해야 하나?**
A. 사이클·분기 로직·LangSmith 관측성이 필요하면 LangGraph. 24/7 자율 운영·시간 경과에 따른 자체 개선이 핵심이면 Hermes Agent. 두 프레임워크는 공존 가능하다.

**Q4. 자체 개선 효과는 정말 40%인가?**
A. Nous Research 내부 벤치마크 기준이며 동일 도메인 후속 작업에 한정된다. 도메인 전이는 되지 않는다는 점을 명확히 인지해야 한다.

**Q5. Hermes Agent 도입의 실제 비용은?**
A. 본체는 MIT 라이선스로 무료. LLM 추론 비용만 발생하며 멀티 모델 라우팅으로 40~60% 절감 가능. 자체 호스팅 최소 비용은 $5/월 VPS.

**Q6. AutoGen이 유지보수 모드라면 Hermes Agent로 마이그레이션할 가치가 있나?**
A. AutoGen이 사실상 신규 기능 개발 중단 상태이므로 신규 프로젝트는 Hermes Agent 또는 LangGraph로 시작하는 것이 합리적이다. 기존 AutoGen 자산은 v1.0 도달 시점에 마이그레이션 검토 권장.

**Q7. MCP가 정말 표준이 되고 있나?**
A. Anthropic이 공개한 MCP는 2026년 들어 OpenAI·Google 진영도 부분 채택하면서 사실상의 표준으로 자리잡고 있다. Hermes Agent의 out-of-the-box MCP 지원은 즉각적인 도구 생태계 확장을 의미한다.

**Q8. 한국어 워크플로우 지원은?**
A. Hermes 3는 다국어 능력을 갖추지만 한국어 특화 학습은 명시되어 있지 않다. 한국어 작업은 Hermes 3 405B 또는 GPT-4o/Claude를 백엔드로 사용하는 패턴을 권장한다.

<!-- nav-start -->
---

← [이전 2026-05-04](<20260504-AI-심층분석-claude-code-dev-team-agentic-product>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-05-09](<20260509-AI-심층분석-hermes-agent-seoul-meet>) →
<!-- nav-end -->
