# AgentScope — Kiến trúc và Mục tiêu (Redesigned)

> Tài liệu này vẽ lại (redesign) kiến trúc và mục tiêu của **AgentScope** dựa trên
> [roadmap chính thức](https://github.com/agentscope-ai/agentscope/blob/main/docs/roadmap.md)
> và tổng quan repo. Mục đích: biểu diễn trực quan các thành phần cốt lõi,
> mối quan hệ giữa các module, và định hướng phát triển của framework.

---

## 1. Tầm nhìn (Vision)

AgentScope hướng tới việc thiết lập **Agent-Oriented Programming (AOP)** —
một *paradigm lập trình mới* cho thế hệ ứng dụng LLM-powered tiếp theo.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   "Agent-Oriented Programming as a new paradigm"            │
│                                                             │
│   ┌───────────┐   ┌───────────┐   ┌───────────┐             │
│   │  Simple   │   │Production │   │Extensible │             │
│   │ (5 phút)  │──▶│   Ready   │──▶│ Ecosystem │             │
│   └───────────┘   └───────────┘   └───────────┘             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Ba trụ cột cốt lõi:**
1. **Đơn giản** – "Start building your agents in 5 minutes".
2. **Production-ready** – không chỉ là prototype, sẵn sàng triển khai thực tế.
3. **Mở rộng** – tích hợp hệ sinh thái A2A, A2UI, MCP, RL.

---

## 2. Kiến trúc tổng thể (Architecture Overview)

```
╔══════════════════════════════════════════════════════════════════════════╗
║                        AGENTSCOPE  FRAMEWORK                             ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║   ┌──────────────────────── APPLICATION LAYER ──────────────────────┐    ║
║   │   Voice Agent │ Deep Research │ Browser-Use │ Realtime Agent    │    ║
║   └──────────────────────────────────────────────────────────────────┘   ║
║                                   │                                      ║
║   ┌─────────────────────── AGENT / ORCHESTRATION ───────────────────┐    ║
║   │  ReActAgent   │   Plan Module   │   MsgHub    │  Sequential     │    ║
║   │  (reasoning)  │  (orchestration)│(multi-agent)│   Pipelines     │    ║
║   └──────────────────────────────────────────────────────────────────┘   ║
║                                   │                                      ║
║   ┌────────────────── CAPABILITY / RUNTIME LAYER ───────────────────┐    ║
║   │   Toolkit │  MCP  │ Agent Skill │ Memory │ RAG │ Structured Out │    ║
║   └──────────────────────────────────────────────────────────────────┘   ║
║                                   │                                      ║
║   ┌────────────────────── MODEL / IO LAYER ─────────────────────────┐    ║
║   │  Chat Models (DashScope, OpenAI, …) │ TTS │ Multimodal │ Format │    ║
║   └──────────────────────────────────────────────────────────────────┘   ║
║                                   │                                      ║
║   ┌───────────────── INFRASTRUCTURE / OBSERVABILITY ────────────────┐    ║
║   │  Studio │ OpenTelemetry │ Session │ SQLite │ Sandbox │ Deploy  │    ║
║   └──────────────────────────────────────────────────────────────────┘   ║
║                                                                          ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## 3. Các module chính (Core Modules)

### 3.1. Agent Layer

```
                      ┌─────────────────────┐
                      │      AgentBase      │
                      └──────────┬──────────┘
                                 │
        ┌────────────────┬───────┴────────┬─────────────────┐
        ▼                ▼                ▼                 ▼
 ┌──────────────┐ ┌─────────────┐ ┌───────────────┐ ┌──────────────┐
 │  ReActAgent  │ │ Voice Agent │ │ Deep Research │ │ Browser-Use  │
 │  reason+tool │ │ TTS/realtime│ │    Agent      │ │    Agent     │
 └──────────────┘ └─────────────┘ └───────────────┘ └──────────────┘
```

- **ReActAgent**: vòng lặp `Reason → Act → Observe` kết hợp tool-use.
- **Voice Agent / Realtime Voice Agent**: tương tác thoại, streaming, interrupt.
- **Deep Research Agent**: autonomous research, đa bước.
- **Browser-Use Agent**: thao tác trình duyệt.

### 3.2. Message & Pipeline

```
  ┌──────┐   Msg    ┌────────┐   Msg    ┌──────┐
  │Agent │ ───────▶ │ MsgHub │ ───────▶ │Agent │
  └──────┘          └────────┘          └──────┘
                       │  ▲
                       ▼  │
                  Sequential Pipeline
                  (dynamic participants)
```

- **Msg object** – chuẩn hoá giao tiếp giữa các agent.
- **MsgHub** – điều phối hội thoại đa-agent, cho phép thêm/bớt participant động.
- **Sequential Pipeline** – lắp ghép chuỗi xử lý tuyến tính.

### 3.3. Capability Layer

```
 ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐
 │   Toolkit   │  │     MCP     │  │ Agent Skill  │  │   Memory    │
 │ sync/async/ │  │ Model Ctx   │  │  (Anthropic) │  │ InMemory /  │
 │  streaming  │  │  Protocol   │  │              │  │  ReMe / LT  │
 └─────────────┘  └─────────────┘  └──────────────┘  └─────────────┘
        │                │                │                │
        └────────────────┴────────────────┴────────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │   ReAct Reasoning Loop   │
                    └──────────────────────────┘
```

- **Toolkit**: đăng ký, quản lý tool (code exec, shell, …) — sync / async / streaming.
- **MCP** (Model Context Protocol): cấu phần tool động dưới dạng *local callable*.
- **Agent Skill**: tích hợp skill dạng Anthropic Agent Skill.
- **Memory**: `InMemoryMemory` (ngắn hạn) + **ReMe** (dài hạn) + *memory compression*.
- **RAG** và **Structured Output** bổ trợ năng lực truy hồi và cấu trúc hoá.

### 3.4. Model Layer

```
  ┌────────────────┐    ┌────────────────┐    ┌────────────────┐
  │  Chat Models   │    │  TTS Models    │    │  Multimodal    │
  │ DashScope/...  │    │ OpenAI/Google/ │    │ (non-realtime  │
  │                │    │ Azure/11Labs   │    │  & realtime)   │
  └────────┬───────┘    └────────┬───────┘    └────────┬───────┘
           │                     │                     │
           └─────────────────────┼─────────────────────┘
                                 ▼
                    ┌──────────────────────────┐
                    │      Formatter Layer     │
                    │ DashScopeChatFormatter,… │
                    └──────────────────────────┘
```

Formatter pattern cho phép chuyển đổi linh hoạt giữa các API provider.

### 3.5. Infrastructure & Observability

```
 ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
 │    Studio    │  │ OpenTelemetry│  │   Session    │  │   Sandbox    │
 │ visual debug │  │   tracing    │  │   (SQLite)   │  │  code exec   │
 └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
        │                 │                 │                 │
        └─────────────────┴─────────────────┴─────────────────┘
                                 ▼
                  ┌────────────────────────────┐
                  │  Deployment: Local / K8s / │
                  │     Serverless Cloud       │
                  └────────────────────────────┘
```

- **AgentScope Studio**: debug trực quan.
- **OTel**: tracing/metric production.
- **Session + SQLite**: lưu trữ trạng thái dài hạn.
- **Sandbox**: thực thi code/shell an toàn.
- **Deploy**: code-first, hỗ trợ cloud & Kubernetes.

---

## 4. Mục tiêu & Roadmap (Goals & Roadmap — từ 01/2026)

```
┌──────────────────────────────────────────────────────────────────┐
│                          ROADMAP 2026                            │
└──────────────────────────────────────────────────────────────────┘

 ①  VOICE AGENT  (ưu tiên cao nhất)
    ┌────────────┐     ┌──────────────┐     ┌─────────────────┐
    │ Phase 1:   │ ──▶ │ Phase 2:     │ ──▶ │ Phase 3:        │
    │ TTS models │     │ Multimodal   │     │ Realtime MM     │
    │ unified    │     │ (non-RT) +   │     │ streaming +     │
    │ base class │     │ ReAct + tool │     │ interrupt +     │
    │            │     │ + multiagent │     │ production-grade│
    └────────────┘     └──────────────┘     └─────────────────┘

 ②  AGENT SKILL
    └─ Giải pháp tích hợp skill production-ready.

 ③  ECOSYSTEM
    ├─ A2UI  — Agent ↔ User Interface
    └─ A2A   — Agent ↔ Agent communication

 ④  AGENTIC RL
    ├─ Tinker backend (tuning)
    ├─ Tận dụng dữ liệu lịch sử
    └─ Evaluation module nâng cấp

 ⑤  CODE QUALITY
    └─ Liên tục cải thiện maintainability và chuẩn hoá.
```

### Milestone đã hoàn thành — **AgentScope v1.0.0**

| Hạng mục           | Chi tiết                                               |
| ------------------ | ------------------------------------------------------ |
| Tools / MCP        | sync / async / streaming, composability                |
| Memory             | short-term, long-term, compression                     |
| ReAct Agent        | reasoning + tool-use mạnh mẽ                           |
| Studio             | visual debugging                                       |
| Benchmarking       | ACEBench, evaluation framework                         |
| Deployment         | session management, sandbox execution                  |
| RL Integration     | Trinity-RFT                                            |

---

## 5. Luồng hoạt động điển hình (End-to-End Flow)

```
   USER
     │  (text / voice / multimodal)
     ▼
 ┌────────────┐    Msg    ┌────────────────┐
 │  Frontend  │ ────────▶ │  Agent (ReAct) │
 │  (A2UI)    │           │  reason loop   │
 └────────────┘           └───────┬────────┘
                                  │
           ┌──────────────────────┼────────────────────────┐
           ▼                      ▼                        ▼
    ┌────────────┐         ┌────────────┐           ┌────────────┐
    │  Toolkit   │         │   Memory   │           │   Model    │
    │ MCP/Skill  │         │  + RAG     │           │  (LLM/TTS) │
    └─────┬──────┘         └─────┬──────┘           └─────┬──────┘
          │                      │                        │
          └──────────────────────┼────────────────────────┘
                                 ▼
                        ┌────────────────┐
                        │  Msg response  │───▶ Studio / OTel (observe)
                        └───────┬────────┘
                                ▼
                              USER
```

---

## 6. Nguyên tắc thiết kế (Design Principles)

1. **Code-first** — agent là code, có thể version, test, deploy như phần mềm thông thường.
2. **Composable** — mọi thành phần (tool, model, memory, agent) đều pluggable.
3. **Observable** — OTel tracing là "first-class citizen".
4. **Multi-modal by default** — văn bản, hình ảnh, âm thanh, real-time.
5. **Open ecosystem** — MCP, A2A, A2UI, Agent Skill ⇒ tương tác chuẩn mở.

---

## Tham khảo

- Roadmap: <https://github.com/agentscope-ai/agentscope/blob/main/docs/roadmap.md>
- Repository: <https://github.com/agentscope-ai/agentscope>
