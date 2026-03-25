# RestoClaw - Project Context

> **AI Sidekick for Restaurant Owners**
> _Concise, actionable email digests delivered 4× per day via email, SMS, Google Chat - with seamless conversation continuity._

---

## 1. Project Identity & Purpose

- **Project Name**: RestoClaw
- **Goal**: Remove inbox overload for restaurant owners by delivering concise, actionable email digests and enabling seamless conversation across existing channels (email, SMS, Google Chat)
- **Core Value**: Zero cognitive load - owners never open Gmail or learn a new app
- **Architecture Pattern**: Modular skill-based platform with a shared agent core, memory, and channel layer

### Vision Statement

RestoClaw is an AI sidekick that transforms restaurant operations by:

- Converting overwhelming email inboxes into concise, actionable digests
- Enabling conversation continuity across email, SMS, and Google Chat
- Providing a extensible skill platform that evolves into a full Restaurant Operating System

---

## 2. Technical Environment (Immortal Context)

This project runs in a Docker container with NVIDIA GPU support:

| Component           | Value                                      |
| :------------------ | :----------------------------------------- |
| **OS**              | Ubuntu 24.04 (Multi-Arch: x86_64, ARM64)   |
| **Python**          | 3.12                                       |
| **GPU**             | NVIDIA CUDA 12.4.1 (Jetson Orin supported) |
| **Shell**           | Zsh + Oh My Zsh                            |
| **Agent Framework** | NVIDIA OpenClaw (Python SDK)               |
| **Sandbox**         | NVIDIA NemoClaw OpenShell                  |
| **Code Style**      | 4-space indentation, Prettier formatted    |
| **AI Constraints**  | Copilot & VS Code AI fully disabled        |

### Container Environment

- **Base Image**: `nvidia/cuda:12.4.1-runtime-ubuntu22.04`
- **Runtime**: Python 3.12 with asyncio
- **Storage**: Docker volumes (`nemoclaw_data`, `./data`)
- **Networking**: Restricted egress to approved domains only

---

## 3. Toolchain & AI Capabilities (MCP)

You have access to the following tools via Model Context Protocol:

| Tool Category     | Available Tools                               | Usage                                |
| :---------------- | :-------------------------------------------- | :----------------------------------- |
| **Filesystem**    | `read_file`, `list_directory`, `search_files` | Auto-approved for project navigation |
| **Search**        | `brave_web_search`, `brave_local_search`      | Web research, documentation lookup   |
| **Documentation** | `context7`                                    | Version-specific library docs        |
| **GitHub**        | Full PR/issue/repository management           | Issue tracking, code review          |
| **Playwright**    | Browser automation                            | UI testing, scraping                 |

### OpenClaw SDK Capabilities

- **Skill Interface**: Async Python skills with standardized `run()` method
- **Tool Interface**: Pluggable tools for external APIs (Gmail, Twilio, etc.)
- **Channel Adapter Interface**: Support for email, SMS, Google Chat, Slack, WhatsApp
- **Memory Store**: SQLite/Redis-based conversation threading
- **LLM Interface**: NVIDIA NIM or remote API support

---

## 4. Architecture & Directory Map

```
RestoClaw/
├── .devcontainer/          # Dev container configuration
├── mcp/                    # MCP server configurations
│   ├── config.example.json
│   └── README.md
├── docs/                   # Project documentation
│   ├── technical_design_doc.md
│   ├── roadmap.md
│   └── integrations/       # Individual integration guides
├── skills/                 # Skill modules (plug-in system)
│   ├── restaurant-digest/  # MVP skill
│   ├── reply-draft/
│   ├── inventory-check/
│   └── __init__.py
├── config/                 # Configuration files
│   ├── default.yaml
│   └── restaurant-prompt.md
├── scripts/                # Automation scripts
│   ├── install.sh
│   └── onboard.sh
├── data/                   # Runtime data (memory.db, logs)
├── src/                    # Source code
│   ├── logging.py
│   └── agent/
├── tests/                  # Unit and integration tests
├── Dockerfile              # Multi-stage build
├── docker-compose.yml      # Service definition
├── requirements.txt        # Python dependencies
├── .env.example           # Environment template
├── .gitignore             # Git ignore rules
├── PROJECT_CONTEXT.md     # This file - AI agent context
└── README.md              # User-facing docs
```

### Key Directories Explained

| Directory  | Purpose                                                          |
| :--------- | :--------------------------------------------------------------- |
| `skills/`  | Isolated skill modules implementing the OpenClaw Skill interface |
| `config/`  | YAML configuration and prompt templates                          |
| `data/`    | SQLite memory database, logs, runtime state                      |
| `scripts/` | Installation, onboarding, backup scripts                         |
| `mcp/`     | Model Context Protocol server configurations                     |

---

## 5. Core Concepts & Terminology

| Term                | Definition                                                                                            |
| :------------------ | :---------------------------------------------------------------------------------------------------- |
| **Agent**           | Long-running OpenClaw process managing memory, scheduler, skill manager, and channel adapters         |
| **Skill**           | Self-contained Python module implementing `run(*args)` - e.g., `restaurant-digest`, `inventory-check` |
| **Thread-ID**       | UUID v4 per digest dispatch; correlates inbound replies with original context                         |
| **NemoClaw**        | NVIDIA OpenShell sandbox enforcing network/FS policies and human approval gate                        |
| **OpenClaw**        | NVIDIA's core agent framework (memory, scheduler, tools, channel adapters)                            |
| **Channel Adapter** | Abstraction for inbound/outbound medium (Gmail, Google Chat, Twilio SMS)                              |
| **Approval Gate**   | Policy point intercepting outbound actions requiring human confirmation                               |
| **Lookback Window** | Time interval (default 12h) for email scanning per digest run                                         |
| **Prompt Template** | Restaurant-specific system prompt guiding LLM categorisation/summarisation                            |

---

## 6. Workflow Rules

### Secret Management

- **Never commit secrets** - `.env` is gitignored
- Use `.env.example` as template with placeholder values
- OAuth tokens stored in `.env` with file mode 600
- Secrets injected via `docker compose --env-file`

### Coding Standards

- **Language**: Python 3.12 with async/await
- **Indentation**: 4 spaces (Prettier enforced)
- **Line Length**: Maximum 80 characters
- **Type Hints**: Required for all public interfaces
- **Imports**: Standard library → External → Internal → Relative

### Task Protocol

1. **Search first**: Use `search_files` to understand current implementations
2. **Read existing code**: Avoid duplicate work or style mismatches
3. **Test before commit**: Run `pytest` and `pyright`
4. **Format**: Run Prettier before committing
5. **Document**: Add docstrings for all public functions

### Security Protocol

1. **Approvals required** for any outbound actions (email send, SMS send, etc.)
2. **Network restricted** to approved domains only
3. **Filesystem restricted** - read-only on `/home/owner/mail/`
4. **Token rotation** handled automatically by Google API client

---

## 7. System Architecture Overview

### High-Level Architecture

```mermaid
flowchart TB
    subgraph ExternalSystems["External Systems"]
        direction TB
        Gmail["Gmail"]
        GoogleChat["Google Chat"]
        TwilioSMS["Twilio SMS"]

        GmailSub["  - IMAP   - PubSub"]
        GoogleChatSub["  - Webhook   - Bot Account"]
        TwilioSub["  - REST API   - Webhook"]

        Gmail --> GmailSub
        GoogleChat --> GoogleChatSub
        TwilioSMS --> TwilioSub
    end

    subgraph NemoClawSandbox["NemoClaw Sandbox (OpenClaw Agent)"]
        direction TB
        SkillManager["Skill Manager"]

        subgraph Skills["Skills"]
            RestaurantDigest["restaurant-digest skill"]
        end

        subgraph Components["Core Components"]
            ConversationMemory["Conversation Memory (SQLite)"]
            ChannelAdapters["Channel Adapters"]
            Tools["Tools (Gmail, Twilio, etc.)"]
            LLMInterface["LLM Interface (NVIDIA NIM)"]
        end

        SkillManager --> Skills
        SkillManager --> Components
    end

    ExternalSystems -.->|Webhooks/API| NemoClawSandbox
```

### Data Flow: Digest Generation

```mermaid
flowchart TD
    Scheduler[Scheduler cron PubSub trigger]
    SkillManager[Skill Manager load restaurant-digest]
    DigestSkill[Digest Skill run time_of_day: morning]
    GmailTool[Gmail Tool read last_12h]
    LLM[LLM categorise summarise]
    Memory[Memory store thread-ID context]
    ChannelManager[Channel Manager dispatch threadID]

    GoogleChat[Google Chat send]
    Twilio[Twilio send]
    Email[Email send]

    Scheduler --> SkillManager
    SkillManager --> DigestSkill
    DigestSkill --> GmailTool
    GmailTool --> LLM
    LLM --> Memory
    Memory --> ChannelManager
    ChannelManager --> GoogleChat
    ChannelManager --> Twilio
    ChannelManager --> Email
```

### Thread Correlation Flow

```mermaid
flowchart TD
    UserReply["User Reply with threadID"]
    ChannelAdapter["Channel Adapter inbound(payload)"]
    Memory["Memory retrieve context by threadID"]
    SkillManager["Skill Manager route to appropriate skill"]
    Skill["Skill generate response with context"]
    ChannelManager["Channel Manager send result"]
    UserResponse["User receives response"]

    UserReply --> ChannelAdapter
    ChannelAdapter --> Memory
    Memory --> SkillManager
    SkillManager --> Skill
    Skill --> ChannelManager
    ChannelManager --> UserResponse
```

---

## 8. Current Project State

### Development Phase

- **Current Version**: v0.0 (Foundations) → v0.1 (MVP) in progress
- **Status**: Repository bootstrap + configuration scaffolding phase
- **Milestone**: v0.1 - Email Digest MVP (3-week sprint)

### Completed (v0.0 Foundations)

- [ ] GitHub repository initialisation
- [ ] `.gitignore` configuration
- [ ] `LICENSE` (MIT)
- [ ] `README.md` placeholder
- [ ] Branch protection enabled
- [ ] `config/default.yaml` skeleton
- [ ] `config/restaurant-prompt.md` template
- [ ] `.env.example` with variables
- [ ] Dockerfile (CUDA base)
- [ ] `docker-compose.yml` service definition
- [ ] `requirements.txt` (PyYAML, twilio, google-api-python-client)
- [ ] GitHub Actions CI workflow
- [ ] NemoClaw installation scripts
- [ ] Interactive onboarding wizard
- [ ] Structured logging configuration
- [ ] Health endpoint (`/health`)
- [ ] Documentation folder structure
- [ ] GitHub issue templates
- [ ] Initial commit & v0.0.0 tag

### In Progress (v0.1 MVP)

- [ ] Restaurant-digest skill skeleton
- [ ] Gmail read/search tool implementation
- [ ] Thread-ID based memory store
- [ ] Categorisation + summarisation pipeline
- [ ] Multi-channel dispatcher
- [ ] Google Chat adapter (inbound/outbound)
- [ ] Twilio SMS adapter (inbound/outbound)
- [ ] Cron scheduler + PubSub fallback
- [ ] NemoClaw network/FS policies
- [ ] Human approval gate
- [ ] End-to-end test scenario
- [ ] Release v0.1.0

### Pending (Future Milestones)

- **v0.2** - Auto-Reply Drafting (4 weeks)
- **v0.3** - Inventory + Supplier Ordering (8 weeks)
- **v0.4** - POS Sync & Sales Brief (8 weeks)
- **v0.5** - Review Monitoring (8 weeks)
- **v1.0** - Full Restaurant OS (16 weeks)

---

## 9. API Contracts & Interfaces

### OpenClaw Skill Interface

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

### OpenClaw Tool Interface

```python
from openclaw.tools import Tool
from typing import Any

class GmailReadTool(Tool):
    name = "gmail-read"
    description = "Read recent emails from the owner's inbox"
    scopes = ["https://www.googleapis.com/auth/gmail.readonly"]

    async def invoke(self, *, after: str, max_results: int = 50) -> Any:
        """
        after: ISO-8601 timestamp (e.g., "2025-08-26T00:00:00Z")
        Returns list of dicts: [{id, snippet, headers}]
        """
        ...
```

### OpenClaw Channel Adapter Interface

```python
from openclaw.channels import ChannelAdapter
from typing import Optional

class GoogleChatAdapter(ChannelAdapter):
    async def send(self, destination: str, message: str, thread_id: Optional[str] = None) -> str:
        """
        destination: webhook URL or space ID
        Returns: outbound message ID (provider-specific)
        """
        ...

    async def inbound(self, payload: Dict) -> Dict:
        """
        Normalises inbound chat event to:
            {thread_id: str, user_id: str, text: str, timestamp: iso}
        """
        ...
```

---

## 10. Security Model

### Network Policy (NemoClaw)

| Direction | Allowed Destinations    | Reason                    |
| :-------- | :---------------------- | :------------------------ |
| Egress    | `*.googleapis.com:443`  | Gmail, Chat, PubSub APIs  |
| Egress    | `*.twilio.com:443`      | Twilio SMS API            |
| Egress    | `api.nvidia.com:443`    | NVIDIA NIM inference      |
| Egress    | `time.google.com:443`   | NTP (optional)            |
| Egress    | `*.crashlytics.com:443` | Telemetry (opt-in)        |
| All other | **Blocked**             | Prevent data exfiltration |

### Filesystem Policy

| Path                | Access                        | Reason                           |
| :------------------ | :---------------------------- | :------------------------------- |
| `/home/owner/mail/` | Read-only                     | Prevent modification of raw mail |
| `/app/data/`        | Read/Write                    | Memory DB, logs, config          |
| `/root/.nemoclaw/`  | Read/Write (sandbox internal) | NemoClaw state                   |
| All other           | No Access                     | Principle of least privilege     |

### Approval Gate Modes

| Mode         | Behavior                                                                                     |
| :----------- | :------------------------------------------------------------------------------------------- |
| `always`     | All outbound actions require human approval                                                  |
| `high_value` | Only actions matching patterns (`invoice`, `payment`, `transfer`, `refund`) require approval |
| `never`      | Fully automated (used for internal logging)                                                  |

---

## 11. Observability & Logging

### Structured Log Format

```json
{
  "timestamp": "2025-08-27T14:32:10.123Z",
  "level": "INFO",
  "logger": "skill.restaurant-digest",
  "msg": "Digest dispatch complete",
  "thread_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "skill_name": "restaurant-digest",
  "tool_name": "gmail-read",
  "duration_ms": 1250
}
```

### Health Endpoint (`/health`)

```json
{
  "status": "ok",
  "utc_timestamp": "2025-08-27T14:32:10Z",
  "version": "0.1.0",
  "last_digest_run": "2025-08-27T07:00:00Z",
  "last_digest_status": "success",
  "active_skills": ["restaurant-digest"],
  "sandbox": {
    "network_ok": true,
    "fs_ok": true,
    "approval_mode": "always"
  }
}
```

### Prometheus Metrics (optional)

```prometheus
digest_runs_total{status="success"} 42
digest_runs_total{status="failure"} 3
channel_messages_sent_total{channel="email"} 45
channel_messages_sent_total{channel="sms"} 12
channel_messages_sent_total{channel="chat"} 33
approval_requests_total{result="granted"} 40
approval_requests_total{result="denied"} 2
approval_requests_total{result="timeout"} 3
llm_request_latency_seconds{quantile="0.5"} 2.3
llm_request_latency_seconds{quantile="0.9"} 4.1
llm_request_latency_seconds{quantile="0.99"} 5.8
```

---

## 12. Configuration Reference

### `.env` Variables (required)

```bash
# Google Cloud
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
GOOGLE_OAUTH_REFRESH_TOKEN=ya29.a0AfBByC...

# Twilio
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_PHONE_NUMBER=+1234567890

# Google Chat
GOOGLE_CHAT_WEBHOOK=https://chat.googleapis.com/v1/spaces/...

# Application
LOG_LEVEL=INFO
APPROVAL_GATE_MODE=always
LOOKBACK_WINDOW_HOURS=12
```

### `config/default.yaml`

```yaml
restaurant:
  name: "My Restaurant"
  prompt_file: "config/restaurant-prompt.md"

channels:
  email:
    enabled: true
    smtp_server: smtp.gmail.com
    from_address: owner@restaurant.com
  google_chat:
    enabled: true
    webhook_url: "${GOOGLE_CHAT_WEBHOOK}"
  sms:
    enabled: true
    from_number: "${TWILIO_PHONE_NUMBER}"

schedule:
  morning: "0 8 * * *" # 8:00 AM
  lunch: "0 12 * * *" # 12:00 PM
  afternoon: "0 16 * * *" # 4:00 PM
  evening: "0 20 * * *" # 8:00 PM

digest:
  max_emails: 50
  lookback_hours: 12

security:
  human_approval: always
  high_value_patterns:
    - "invoice"
    - "payment"
    - "transfer"
    - "refund"
```

---

## 13. Development Workflow

### Quick Start

```bash
# Clone repository
git clone https://github.com/your-org/restoclaw.git
cd restoclaw

# Setup environment
cp .env.example .env
# Edit .env with your credentials

# Build and run
docker compose build
docker compose up -d

# Check health
curl http://localhost:8080/health
```

### Development Commands

```bash
# Run tests
pytest -q

# Type checking
pyright .

# Lint
flake8 src/

# Format
prettier --write "**/*.{py,md,yaml,yml}"

# Docker operations
docker compose up -d       # Start
docker compose down        # Stop
docker compose logs -f     # Stream logs
docker compose exec restoclaw python -c "print('Hello')"  # Run command
```

### CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pyright .
      - run: pytest -q
      - run: docker build -t restoclaw:ci .
```

---

## 14. Success Metrics

| Metric                          | Target      | Measurement                  |
| :------------------------------ | :---------- | :--------------------------- |
| **Digest Delivery Uptime**      | ≥99.9%      | ≤4.38 min downtime/month     |
| **Digest Generation Time**      | ≤30 seconds | Including LLM inference      |
| **Cross-Channel Reply Latency** | ≤30 seconds | User reply → agent answer    |
| **Skill Addition Time**         | ≤1 hour     | New skill development        |
| **Onboarding Time**             | ≤10 minutes | For non-technical users      |
| **Approval Gate Accuracy**      | 100%        | Zero unsent outbound actions |

---

## 15. Troubleshooting

### Common Issues

| Problem                       | Solution                                                            |
| :---------------------------- | :------------------------------------------------------------------ |
| **Digest not sending**        | Check `docker compose logs restoclaw`, verify Gmail API credentials |
| **Approval gate timeout**     | Reply "approve" in the originating channel, check network egress    |
| **LLM slow/inaccurate**       | Ensure NVIDIA NIM is running, check GPU resources                   |
| **Memory corruption**         | Run `PRAGMA integrity_check`, restore from backup                   |
| **SMS costs exceeding limit** | Set `max_sms_per_day` in config, enable alerts                      |

### Debugging Commands

```bash
# View agent logs
docker compose logs -f restoclaw

# Check health endpoint
docker compose exec restoclaw curl localhost:8080/health

# Access SQLite memory database
docker compose exec restoclaw sqlite3 /app/data/memory.db

# Re-run skill manually
docker compose exec restoclaw python -m skills.restaurant-digest run morning
```

---

## 16. Roadmap Progress

| Milestone                     | Status         | Target Date |
| :---------------------------- | :------------- | :---------- |
| v0.0 - Foundations            | 🔄 In Progress | Week 1      |
| v0.1 - Email Digest MVP       | ⏳ Not Started | Week 4      |
| v0.2 - Auto-Reply Drafting    | 📅 Scheduled   | Week 8      |
| v0.3 - Inventory + Ordering   | 📅 Scheduled   | Week 16     |
| v0.4 - POS Sync & Sales Brief | 📅 Scheduled   | Week 24     |
| v0.5 - Review Monitoring      | 📅 Scheduled   | Week 32     |
| v1.0 - Full Restaurant OS     | 📅 Scheduled   | Week 48     |

### Next Steps (v0.1 MVP)

1. Create `skills/restaurant-digest/` skeleton
2. Implement `GmailReadTool` for email fetching
3. Build thread-ID based memory store
4. Develop categorisation + summarisation pipeline
5. Implement multi-channel dispatcher
6. Complete Google Chat adapter
7. Complete Twilio SMS adapter
8. Configure cron scheduler + PubSub fallback
9. Apply NemoClaw network/FS policies
10. Run end-to-end test scenario

---

## 17. Quick Reference

### Critical Files

| File                           | Purpose                                        |
| :----------------------------- | :--------------------------------------------- |
| `PROJECT_CONTEXT.md`           | This file - AI agent context and documentation |
| `docs/technical_design_doc.md` | Complete technical specifications              |
| `docs/roadmap.md`              | Development timeline and milestones            |
| `config/default.yaml`          | Runtime configuration                          |
| `config/restaurant-prompt.md`  | LLM prompt template for digest                 |
| `.env.example`                 | Environment variable template                  |
| `requirements.txt`             | Python dependencies                            |

### Essential URLs

| URL                            | Purpose                   |
| :----------------------------- | :------------------------ |
| `/health`                      | Health check endpoint     |
| `http://localhost:8080/health` | Docker health check       |
| `/reviews`                     | Optional review dashboard |

### Key Skills

| Skill               | Purpose                              | Priority |
| :------------------ | :----------------------------------- | :------- |
| `restaurant-digest` | Email categorisation + summarisation | MVP      |
| `reply-draft`       | AI-generated reply drafts            | v0.2     |
| `inventory-check`   | Stock level monitoring               | v0.3     |
| `supplier-order`    | Purchase order creation              | v0.3     |
| `pos-sync`          | POS data integration                 | v0.4     |
| `sales-brief`       | Daily sales summary                  | v0.4     |
| `review-scraper`    | Review platform monitoring           | v0.5     |
| `sentiment`         | Review sentiment analysis            | v0.5     |
| `staff-schedule`    | Shift scheduling                     | v1.0     |
| `reservations`      | Reservation management               | v1.0     |
| `marketing`         | Campaign automation                  | v1.0     |

---

**Last Updated**: March 24, 2026
**Version**: 0.0.0 (Foundations)
**Next Release**: v0.1.0 (Email Digest MVP)
