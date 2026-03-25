# RestoClaw Technical Design Document

## Table of Contents

1. [Introduction](#1-introduction)
2. [Goals & Non‑Functional Requirements](#2-goals--non-functional-requirements)
3. [Glossary](#3-glossary)
4. [System Architecture](#4-system-architecture)
5. [Component Details](#5-component-details)
6. [Data Flow & Interaction Diagrams](#6-data-flow--interaction-diagrams)
7. [Security Model](#7-security-model)
8. [Deployment & DevOps](#8-deployment--devops)
9. [API Contracts](#9-api-contracts)
10. [Observability & Logging](#10-observability--logging)
11. [Appendix – Mermaid Diagrams](#appendix---mermaid-diagrams)

---

## 1️⃣ Introduction

RestoClaw is an AI side‑kick for restaurant owners that removes inbox overload by delivering concise, actionable email digests 4× per day via the channels owners already use (email, SMS, Google Chat) and enabling a seamless, stateful conversation across those channels.

The MVP (v0.1) consists of:

- A scheduled **Restaurant‑Digest** skill that reads the last _N_ hours of Gmail, categorises and summarises the mail, and dispatches the digest to all enabled channels with a unique **thread‑ID**.
- In‑bound handling (reply, "dive deeper", etc.) that routes to the same agent session, preserving conversation context.
- Execution inside NVIDIA **NemoClaw** OpenShell sandbox with least‑privilege network/FS policies and a human‑approval gate for any outbound action.

Future skills (inventory, POS, review handling, etc.) plug into the same core without modification.

---

## 2️⃣ Goals & Non‑Functional Requirements

| #   | Goal / NFR    | Target | Measurement |
| --- | ------ | ------ | ------ |
| G1  | **Zero cognitive load** – owner never opens a new UI or learns a new app. | All interactions happen via existing channels (email, SMS, Google Chat). | Survey – ≤ 1 click/action per inbox triage. |
| G2  | **Privacy‑first & data sovereignty** – no restaurant data leaves the owner's premises unless explicitly sent via an approved channel. | Data stays on‑prem (or on owner‑managed cloud VM). | Network egress limited to approved domains (see §7). |
| G3  | **Security‑by‑design** – least privilege, token safety, approval for outbound actions. | NemoClaw sandbox + OAuth2 refresh tokens + human‑approval gate. | Pen‑test – no privilege escalation; token leakage – none. |
| G4  | **Reliability** – ≥ 99.9 % digest delivery uptime. | Cron + Gmail Pub/Sub fallback; exponential backoff retries; health‑check auto‑restart. | Monitoring – ≤ 4.38 min downtime/month. |
| G5  | **Extensibility** – add a new skill in ≤ 1 hour dev time. | Standardised skill skeleton, shared memory & tooling. | Internal velocity metric. |
| G6  | **Performance** – digest generation ≤ 30 s per run (including LLM). | Lightweight categorisation + optional local LLM (NVIDIA NIM) on GPU/CPU. | Benchmark – average 22 s on Jetson Orin. |
| G7  | **Observability** – structured logs, metrics, health endpoint. | JSON logs; Prometheus endpoint optional; `/health` returns `{status,last_run,errors}`. | Log inspection – all events traceable. |
| G8  | **Usability** – zero‑config after onboarding. | Wizard creates `.env`, writes default config, guides Google & Twilio setup. | Onboarding time ≤ 10 min for non‑technical user. |

---

## 3️⃣ Glossary

| Term | Definition |
| ------ | ---------- |
| **Agent** | The long‑running OpenClaw process that owns memory, scheduler, skill manager, and channel adapters. |
| **Skill** | A self‑contained Python module implementing `run(*args)` and declaring required tools. |
| **Thread‑ID** | UUID v4 generated per digest dispatch; used to correlate inbound replies with the original context. |
| **NemoClaw** | NVIDIA OpenShell‑based sandbox that enforces network, filesystem, and approval policies around the OpenClaw agent. |
| **OpenClaw** | The core agent framework (memory, scheduler, tools, channel adapters) provided by NVIDIA. |
| **Channel Adapter** | Abstraction for a specific inbound/outbound medium (Gmail, Google Chat, Twilio SMS, etc.). |
| **Approval Gate** | Policy point where NemoClaw intercepts a tool invocation requiring human confirmation before proceeding. |
| **Lookback Window** | Time interval (default 12 h) of email scanned for each digest run. |
| **Prompt Template** | Restaurant‑specific system prompt (`config/restaurant-prompt.md`) that guides the LLM for categorisation/summarisation. |

---

## 4️⃣ System Architecture

```mermaid
flowchart TB
    %% External Systems
    subgraph External[External Systems]
        Gmail[Gmail (IMAP/PubSub)]
        Chat[Google Chat API]
        Twilio[Twilio SMS]
        GCLOUD[Google Cloud PubSub (optional)]
    end

    %% Agent Core
    subgraph Agent[OpenClaw Agent Core (inside NemoClaw)]
        Scheduler[Scheduler (Cron + PubSub fallback)]
        SkillMgr[Skill Manager]
        Memory[Conversation Memory (SQLite/Redis)]
        ChannelMgr[Channel Adapter Manager]
        ToolExecutor[Tool Executor (GmailRead, GmailSearch, ChatSend, TwilioSend, etc.)]
        LLM[LLM Interface (local NIM or remote)]
    end

    %% NemoClaw Sandbox
    subgraph Sandbox[NemoClaw OpenShell Sandbox]
        Policy[Network/FS Policies]
        Approval[Approval Gate]
    end

    %% Skills
    subgraph Skills[Skills (plug‑in)]
        Digest[Restaurant‑Digest Skill]
        Draft[Reply‑Draft Skill (future)]
        Action[Action‑Router Skill (future)]
        TwilioSMS[Twilio‑SMS Channel Skill]
    end

    %% Connections
    Gmail -->|IMAP/PubSub| ToolExecutor
    ToolExecutor -->|Returns email data| Digest
    Chat -->|Inbound/Outbound| ChannelMgr
    Twilio -->|Inbound/Outbound| ChannelMgr
    ChannelMgr -->|Send/Receive| ToolExecutor
    Scheduler -->|Triggers| SkillMgr
    SkillMgr -->|Loads & runs| Digest
    Digest -->|Uses| LLM
    Digest -->|Generates| ThreadID
    Digest -->|Dispatches| ChannelMgr
    ChannelMgr -->|Outbound message (with ThreadID)| External
    External -->|Inbound reply (contains ThreadID)| ChannelMgr
    ChannelMgr -->|Routes to| Memory
    Memory -->|Provides context| SkillMgr
    SkillMgr -->|Invokes| Draft/Action (future)
    Agent -->|Wrapped by| Sandbox
    Sandbox -->|Enforces| Policy
    Sandbox -->|Enforces| Approval
```

_The diagram above shows the high‑level layout: external services communicate with the OpenClaw agent through channel adapters; the agent's skill manager invokes the restaurant‑digest skill, which uses the LLM and tool executor to read email, generate a digest, and dispatch it via the channel manager. All of this runs inside the NemoClaw sandbox, which enforces network/filesystem policies and an approval gate._

---

## 5️⃣ Component Details

| Component | Responsibility | Key Interfaces / APIs | Technology Choices |
| ------ | ------ | ------ | ------ |
| **OpenClaw Agent Core** | Lifecycle, scheduler, skill manager, memory, channel abstraction, tool executor. | `openclaw.agent.Agent` <br> `openclaw.skills.Skill` <br> `openclaw.channels.ChannelAdapter` <br> `openclaw.tools.Tool` | Python 3.12, asyncio, plug‑in via `importlib`, optional vector store (FAISS) for memory. |
| **NemoClaw Sandbox** | OS‑level confinement (seccomp, BPF, namespaces), network & filesystem policies, approval workflow. | `nemoclaw.sandbox.Sandbox` <br> `nemoclaw.policy.PolicyEngine` <br> `nemoclaw.approval.ApprovalGate` | Built on NVIDIA OpenShell; policies defined in YAML (`network.yaml`, `fs.yaml`, `approval.yaml`). |
| **Gmail Tool** | Read/search recent emails, fetch full thread, (future) send/reply/draft. | Uses Google API client libraries (`google-api-python-client`) with OAuth2 refresh token flow. | Scopes: `gmail.readonly` (future `gmail.modify` for send/draft). |
| **Google Chat Adapter** | Receive inbound messages (DM/space) and send outbound via webhook or bot account. | Google Chat API (real‑time webhook) + optional bot service account. | Webhook URL stored in `.env`; verification token. |
| **Twilio SMS Adapter** | Send/receive SMS via Twilio REST API. | Twilio Python helper (`twilio.rest`). | Account SID, Auth Token, From‑Number in `.env`. |
| **Scheduler** | Trigger digest runs at configurable cron times; fallback to Gmail Push/PubSub for near‑real‑time wake‑up. | Cron expression parser; optional PubSub subscription (`projects/<id>/topics/gmail-notify`). | APScheduler or native cron inside container. |
| **Conversation Memory** | Store per‑thread context (summary, full email IDs, user replies) for cross‑channel continuity. | SQLite (file `data/memory.db`) or Redis‑lite; DAO with `get/set/delete(thread_id)`. | Persisted via Docker volume (`nemoclaw_data`). |
| **Skill: restaurant‑digest** | Core MVP skill: fetch, categorise, summarise, dispatch. | Implements `Skill.run(time_of_day: str)`; uses Gmail tool + LLM + prompt template. | Prompt loaded from `config/restaurant-prompt.md`; LLM call via `openclaw.llm.generate()`. |
| **Skill: twilio‑sms (channel)** | Thin wrapper exposing Twilio as a channel adapter. | Inherits `ChannelAdapter`; implements `send()` and `inbound()` callbacks. | No business logic – pure transport. |
| **Config & Secrets** | Runtime configuration, feature toggles, secrets (OAuth JSON, Twilio creds). | YAML (`default.yaml`) + `.env` (loaded via `python-dotenv`). | `.gitignore` blocks `.env`; file‑mode 600. |
| **Observability** | Structured logs, health‑check endpoint, optional local dashboard. | Logging via `structlog`; health endpoint (`/health`) returns JSON status. | Logs written to stdout (Docker captures) + optional file rotate. |

---

## 6️⃣ Data Flow & Interaction Diagrams

### 6.1 Digest Generation & Dispatch (Sequence)

```mermaid
sequenceDiagram
    participant Scheduler as Scheduler
    participant Agent as OpenClaw Agent
    participant SkillMgr as Skill Manager
    participant Digest as restaurant‑digest Skill
    participant GmailTool as Gmail Tool
    participant LLM as LLM (local/nim)
    participant Memory as Conversation Memory
    participant ChannelMgr as Channel Manager
    participant ChatAdapter as Google Chat Adapter
    participant TwilioAdapter as Twilio SMS Adapter
    participant EmailAdapter as Email (SMTP/Sendmail) Adapter
    participant External as Owner (Channels)

    Scheduler->>Agent: Trigger (cron/PubSub) – time=morning
    Agent->>SkillMgr: load & run skill "restaurant‑digest"
    SkillMgr->>Digest: run(time_of_day="morning")
    Digest->>GmailTool: read(last_12h)
    GmailTool-->>Digest: list of EmailMeta (id,snippet,headers)
    Digest->>LLM: prompt + email batch (categorise, summarise)
    LLM-->>Digest: structured sections (category, summary, quote, action)
    Digest->>Memory: store thread‑ID + context
    Digest->>ChannelMgr: dispatch(digest, threadID)
    ChannelMgr->>ChatAdapter: send(digest, threadID)
    ChatAdapter-->>External: deliver digest via Google Chat
    ChannelMgr->>TwilioAdapter: send(digest, threadID)
    TwilioAdapter-->>External: deliver digest via SMS
    ChannelMgr->>EmailAdapter: send(digest, threadID)
    EmailAdapter-->>External: deliver digest via Email
    External->>ChatAdapter: reply (contains threadID)
    ChatAdapter->>ChannelMgr: inbound(payload)
    ChannelMgr->>Memory: retrieve context by threadID
    Memory-->>ChannelMgr: context (summary, email IDs)
    ChannelMgr->>Agent: receive_message(threadID, user_text, channel)
    Agent->>SkillMgr: route to appropriate skill (e.g., draft, action)
    SkillMgr->>Digest or Draft: run with context + user_text
    Digest/Draft->>LLM: generate answer or draft
    LLM-->>Digest/Draft: result
    Digest/Draft->>ChannelMgr: send result (same threadID)
    ChannelMgr->>External: deliver result via same channel
```

### 6.2 Approval Gate Interaction (for outbound actions)

```mermaid
sequenceDiagram
    participant Agent as OpenClaw Agent
    participant Tool as Gmail Send Tool
    participant Sandbox as NemoClaw Sandbox
    participant Approval as Approval Gate
    participant External as Owner (Channel)

    Agent->>Tool: invoke(send_email, payload)
    Tool->>Sandbox: request approval (policy says always)
    Sandbox->>Approval: gate_check(tool, payload)
    Approval->>External: prompt "Approve sending email? (yes/no)"
    External->>Approval: reply "yes"
    Approval->>Sandbox: grant
    Sandbox->>Tool: allow invoke
    Tool->>External: send email via Gmail API
    Tool-->>Agent: success/failure
```

---

## 7️⃣ Security Model

### 7.1 Network Policy (NemoClaw)

| Direction | Allowed Destinations | Reason |
| ------------- | ------ | ------ |
| Egress | `*.googleapis.com:443` | Gmail, Chat, PubSub APIs |
| Egress | `*.twilio.com:443` | Twilio SMS API |
| Egress | `api.nvidia.com:443` | NVIDIA NIM inference (if used) |
| Egress | `time.google.com:443` | NTP (optional) |
| Egress | `*.crashlytics.com:443` | Telemetry (opt‑in) |
| **All other** | **Blocked** | Prevent data exfiltration |

### 7.2 Filesystem Policy

| Path | Access | Reason |
| ------ | ------ | ------ |
| `/home/owner/mail/` (where Gmail tool caches raw MIME) | **Read‑only** | Prevent accidental modification or leakage of raw mail. |
| `/app/data/` (memory DB, logs, config) | **Read/Write** | Needed for runtime state. |
| `/root/.nemoclaw/` (sandbox state) | **Read/Write** (sandbox internal) | Managed by NemoClaw. |
| **All other** | **No Access** | Principle of least privilege. |

### 7.3 Approval Gate

- Configurable via `default.yaml` → `security.human_approval`: `always`, `high_value`, `never`.
- When `always`: NemoClaw intercepts any tool that performs an outbound side‑effect (email send, chat send, SMS send, draft creation, label modification). It posts a request message to the originating channel and waits for a user reply containing `approve` (case‑insensitive) or a timeout (default 5 min).
- When `high_value`: same as above but only for tools whose payload matches regex patterns (`invoice`, `payment`, `transfer`, `refund`).
- When `never`: fully automated (used for internal logging or non‑mutating reads).

### 7.4 Token & Secret Handling

- OAuth2 refresh tokens and Google service‑account JSON are loaded at runtime from `.env` (file‑mode 600).
- No secrets are baked into the Docker image; they are injected via `docker compose --env-file`.
- Tokens are refreshed automatically by the Google API client library; refresh tokens are never logged.

---

## 8️⃣ Deployment & DevOps

### 8.1 Dockerfile (multi‑stage)

```dockerfile
FROM nvidia/cuda:12.4.1-base-ubuntu22.04 AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y \
    python3.12 python3-pip git curl && \
    rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN chmod +x scripts/*.sh

FROM nvidia/cuda:12.4.1-runtime-ubuntu22.04
WORKDIR /app
COPY --from=builder /app /app
ENV PYTHONUNBUFFERED=1
CMD ["nemoclaw", "start", "--config", "/app/config/default.yaml"]
```

### 8.2 docker‑compose.yml

```yaml
version: "3.9"
services:
  restoclaw:
    build: .
    container_name: restoclaw-agent
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - ./config:/app/config:ro
      - ./skills:/app/skills:ro
      - nemoclaw_data:/root/.nemoclaw # sandbox state
      - ./data:/app/data # memory DB, logs
    command: ["nemoclaw", "start", "--config", "/app/config/default.yaml"]
    # Optional healthcheck
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3

volumes:
  nemoclaw_data:
```

### 8.3 CI/CD (GitHub Actions)

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pyright . # static type checking
      - run: pytest -q # unit tests
      - run: docker build -t restoclaw:ci .
```

### 8.4 Release Process

1. Bump version in `VERSION` file (or `README.md` badge).
2. Create GitHub tag `vX.Y.Z`.
3. GitHub Release auto‑generates notes from commits since last tag.
4. Upload built Docker image to GitHub Packages or private registry (optional).

---

## 9️⃣ API Contracts

### 9.1 OpenClaw Skill Interface

```python
from openclaw.skills import Skill
from typing import Any, Dict

class RestaurantDigest(Skill):
    name = "restaurant-digest"
    description = "Generates 4× daily restaurant email summaries"

    async def run(self, time_of_day: str) -> Dict[str, Any]:
        """
        time_of_day: one of "morning","lunch","afternoon","evening"
        Returns a dict with keys:
            - thread_id: str
            - summary: str
            - sections: List[Dict]   # each section = {category, items}
        """
        ...
```

### 9.2 Tool Interface

```python
from openclaw.tools import Tool
from typing import Any

class GmailReadTool(Tool):
    name = "gmail-read"
    description = "Read recent emails from the owner's inbox"
    scopes = ["https://www.googleapis.com/auth/gmail.readonly"]
    async def invoke(self, *, after: str, max_results: int = 50) -> Any:
        """
        after: ISO‑8601 timestamp (e.g., "2025-08-26T00:00:00Z")
        Returns list of dicts: [{id, snippet, headers}]
        """
        ...
```

### 9.3 Channel Adapter Interface

```python
from openclaw.channels import ChannelAdapter
from typing import Optional

class GoogleChatAdapter(ChannelAdapter):
    async def send(self, destination: str, message: str, thread_id: Optional[str] = None) -> str:
        """
        destination: webhook URL or space ID
        Returns: outbound message ID (provider‑specific)
        """
        ...
    async def inbound(self, payload: Dict) -> Dict:
        """
        Normalises inbound chat event to:
            {thread_id: str, user_id: str, text: str, timestamp: iso}
        """
        ...
```

### 9.4 NemoClaw Policy Interface (YAML example)

```yaml
network:
  egress:
    - domain: "*.googleapis.com"
      port: 443
    - domain: "*.twilio.com"
      port: 443
    - domain: "api.nvidia.com"
      port: 443
    - domain: "time.google.com"
      port: 443
filesystem:
  read_only:
    - "/home/owner/mail"
  read_write:
    - "/app/data"
    - "/root/.nemoclaw"
approval:
  mode: "always" # always | high_value | never
  high_value_patterns:
    - "invoice"
    - "payment"
    - "transfer"
    - "refund"
```

---

## 🔟 Observability & Logging

- **Structured Logging** – all logs emitted as JSON via `structlog`. Fields: `timestamp`, `level`, `logger`, `msg`, `thread_id` (if available), `skill_name`, `tool_name`, `duration_ms`.
- **Metrics (optional)** – expose Prometheus endpoint on `:9090/metrics` with counters:
  - `digest_runs_total{status="success|failure"}`
  - `channel_messages_sent_total{channel="email|sms|chat"}`
  - `approval_requests_total{result="granted|denied|timeout"}`
  - `llm_request_latency_seconds`
- **Health Endpoint** – `/health` (served by a lightweight FastAPI instance inside the agent) returns:

```json
{
  "status": "ok",
  "utc_timestamp": "2025-08-27T14:32:10Z",
  "version": "0.1.0",
  "last_digest_run": "2025-08-27T07:00:00Z",
  "last_digest_status": "success",
  "active_skills": ["restaurant-digest"],
  "sandbox": { "network_ok": true, "fs_ok": true, "approval_mode": "always" }
}
```

- **Log Rotation** – `logrotate` config inside container keeps 7 days of logs, compresses old ones.

---

## 📚 Appendix – Mermaid Diagrams (for quick copy‑paste)

### System Architecture (full)

```mermaid
flowchart TB
    %% External
    subgraph External[External Systems]
        Gmail[Gmail (IMAP/PubSub)]
        Chat[Google Chat API]
        Twilio[Twilio SMS]
        PubSub[Google Cloud PubSub (optional)]
    end

    %% Agent Core inside NemoClaw sandbox
    subgraph Agent[OpenClaw Agent Core (inside NemoClaw)]
        Scheduler[Scheduler (Cron + PubSub fallback)]
        SkillMgr[Skill Manager]
        Memory[Conversation Memory]
        ChannelMgr[Channel Manager]
        ToolExecutor[Tool Executor]
        LLM[LLM Interface]
    end

    subgraph Sandbox[NemoClaw OpenShell Sandbox]
        Policy[Network/FS Policies]
        Approval[Approval Gate]
    end

    subgraph Skills[Skills]
        Digest[Restaurant‑Digest Skill]
        Draft[Reply‑Draft Skill (future)]
        Action[Action‑Router Skill (future)]
        TwilioSMS[Twilio‑SMS Channel Skill]
    end

    %% Connections
    Gmail -->|IMAP/PubSub| ToolExecutor
    Chat -->|Inbound/Outbound| ChannelMgr
    Twilio -->|Inbound/Outbound| ChannelMgr
    External.PubSub -->|Push Notification| Scheduler
    Scheduler -->|Triggers| SkillMgr
    SkillMgr -->|Loads/run| Digest
    Digest -->|Uses| LLM
    Digest -->|Generates| ThreadID
    Digest -->|Dispatches| ChannelMgr
    ChannelMgr -->|Outbound (w/ ThreadID)| External
    External -->|Inbound reply (contains ThreadID)| ChannelMgr
    ChannelMgr -->|Routes to| Memory
    Memory -->|Provides context| SkillMgr
    SkillMgr -->|Invokes| Draft/Action (future)
    Agent -->|Wrapped by| Sandbox
    Sandbox -->|Enforces| Policy
    Sandbox -->|Enforces| Approval
```

### Digest Generation & Dispatch Sequence

```mermaid
sequenceDiagram
    participant Sched as Scheduler
    participant Agent as OpenClaw Agent
    participant Skill as Skill Manager
    participant Dig as restaurant‑digest Skill
    participant Gmail as Gmail Tool
    participant LLM as LLM
    participant Mem as Conversation Memory
    participant Chan as Channel Manager
    participant GC as Google Chat Adapter
    participant Tw as Twilio Adapter
    participant Em as Email Adapter
    participant Owner as Owner (Channels)

    Sched->>Agent: Trigger (cron/PubSub) – time=morning
    Agent->>Skill: load/run "restaurant‑digest"
    Skill->>Dig: run(time_of_day="morning")
    Dig->>Gmail: read(last_12h)
    Gmail-->>Dig: email list
    Dig->>LLM: prompt + batch
    LLM-->>Dig: sections (summary,quote,action)
    Dig->>Mem: store threadID+context
    Dig->>Chan: dispatch(digest,threadID)
    Chan->>GC: send(digest,threadID)
    GC-->>Owner: deliver via Chat
    Chan->>Tw: send(digest,threadID)
    Tw-->>Owner: deliver via SMS
    Chan->>Em: send(digest,threadID)
    Em-->>Owner: deliver via Email
    Owner->>GC: reply (contains threadID)
    GC->>Chan: inbound(payload)
    Chan->>Mem: retrieve context by threadID
    Mem-->>Chan: context
    Chan->>Agent: receive_message(threadID,user_text,channel)
    Agent->>Skill: route to appropriate skill
    Skill->>Dig/Draft: run with context+user_text
    Dig/Draft->>LLM: generate answer/draft
    LLM-->>Dig/Draft: result
    Dig/Draft->>Chan: send result (same threadID)
    Chan->>Owner: deliver result via same channel
```

### Approval Gate Interaction

```mermaid
sequenceDiagram
    participant Agent as OpenClaw Agent
    participant Tool as Gmail Send Tool
    participant Sandbox as NemoClaw Sandbox
    participant Approval as Approval Gate
    participant External as Owner (Channel)

    Agent->>Tool: invoke(send_email, payload)
    Tool->>Sandbox: request approval (policy says always)
    Sandbox->>Approval: gate_check(tool, payload)
    Approval->>External: prompt "Approve sending email? (yes/no)"
    External->>Approval: reply "yes"
    Approval->>Sandbox: grant
    Sandbox->>Tool: allow invoke
    Tool->>External: send email via Gmail API
    Tool-->>Agent: success/failure
```
