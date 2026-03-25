# RestoClaw 🧑‍🍳🦀

[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE)

![restoclaw thin banner](static/images/restoclaw_thin_banner.jpg)

> **AI side‑kick for restaurant owners** – removes inbox overload by delivering concise, actionable email digests 4× per day via the channels owners already use (email, SMS, Google Chat), with seamless conversational follow‑up.

[**View Full Roadmap →**](docs/roadmap.md)

---

## 🎯 MVP Overview (v0.1)

RestoClaw's first release delivers a complete email digest system with cross‑channel conversational follow‑up – all while keeping data private and on‑premises.

### What It Does

| Feature                      | Description                                                                                                                               |
| :--------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **4× Daily Digests**         | Automatically scans your Gmail inbox every morning, noon, afternoon, and evening. Creates concise summaries of the most important emails. |
| **Multi‑Channel Delivery**   | Send digests to email, SMS (Twilio), and Google Chat. Choose which channels to use.                                                       |
| **Conversational Follow‑Up** | Reply to any digest message in any channel. The AI remembers context and can "dive deeper" into specific emails.                          |
| **Privacy‑First**            | No data leaves your premises unless explicitly sent via an approved channel. Runs inside a secure NVIDIA NemoClaw sandbox.                |
| **Human Approval Gate**      | All outbound actions (email sends, SMS, chat messages) require explicit approval for security.                                            |

### How It Works

```mermaid
flowchart LR
    subgraph Input[Gmail]
        A[Incoming Email]
    end

    subgraph RestoClaw[RestoClaw Agent]
        B[Read Emails]
        C[Categorize & Summarize]
        D[Generate Digest]
    end

    subgraph Channels[Channels]
        E[Email]
        F[Google Chat]
        G[Twilio SMS]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G

    subgraph Output[Owner Channels]
        E2[Owner Reads]
        F2[Reply in Chat]
        G2[Reply via SMS]
    end

    E --> E2
    F --> F2
    G --> G2

    F2 --> D
    G2 --> D

    style RestoClaw fill:#4a90d9,stroke:#333,stroke-width:2px
    style RestoClaw color:#fff
```

1. **Digest Generation** – Every 3 hours, RestoClaw reads your Gmail, categorizes emails, and summarizes key points using an LLM.
2. **Multi‑Channel Dispatch** – Sends the digest to your chosen channels (email, SMS, Google Chat) with a unique thread‑ID.
3. **Conversational Context** – When you reply in any channel, RestoClaw uses the thread‑ID to restore context and continue the conversation.
4. **Approval Gate** – Any outbound action (e.g., drafting a reply) triggers a human approval request before sending.

---

## 📧 MVP Features Deep Dive

### 1. 4× Daily Email Digest

RestoClaw automatically scans your inbox four times per day:

| Time                  | Description                              |
| :-------------------- | :--------------------------------------- |
| **Morning** (07:00)   | Summarizes previous evening's emails     |
| **Lunch** (12:00)     | Summarizes morning's emails              |
| **Afternoon** (16:00) | Summarizes early afternoon emails        |
| **Evening** (21:00)   | Summarizes late afternoon/evening emails |

**Digest contents:**

- Restaurant name and digest time label
- Categorized emails (Vendor, Customer, Staff, System)
- 1‑sentence summary per email
- Important quote (exact text from email)
- Suggested action

### 2. Multi‑Channel Delivery

Choose which channels receive digests:

#### Email

Delivered to your primary email address. Includes the full digest in the body.

#### Google Chat

Delivered to your chosen Google Chat room or direct message. Supports interactive messages (buttons, cards).

#### Twilio SMS

Short SMS versions for critical alerts only. Configurable via `.env`.

### 3. Conversational Follow‑Up

**Reply in any channel** to continue the conversation:

```
+---------------------------------------------------+
|  Google Chat Conversation                       |
+---------------------------------------------------+
|  You:         What was the vendor email about?  |
|                                                 |
|  RestoClaw:   The vendor email from Sysco about |
|               pricing changes included:         |
|                 * Quote: "We'll need to        |
|                   increase prices by 8%         |
|                   effective next month"         |
|                 * Context: Raw material costs   |
|                   rising industry-wide          |
|                 * Suggested: Discuss with       |
|                   accounting before approving   |
|                                                 |
|                 [View Full Email] [Ask About     |
|                                 Pricing]        |
+---------------------------------------------------+
```

**Ask for drafts:**

```
+---------------------------------------------------+
|  SMS Conversation                                |
+---------------------------------------------------+
|  You:         Draft a reply accepting the new   |
|               price                             |
|                                                 |
|  RestoClaw:   [Draft created - awaiting         |
|               approval]                         |
|               Approve? (yes/no)                 |
+---------------------------------------------------+
```

**Thread‑ID System:**

- Every outbound message includes a unique UUID
- Replies containing this ID restore conversation context
- Works across email, SMS, and Google Chat

### 4. NemoClaw Sandbox Security

RestoClaw runs inside an NVIDIA NemoClaw OpenShell sandbox with:

| Policy         | Description                                                                      |
| :------------- | :------------------------------------------------------------------------------- |
| **Network**    | Only allows connections to: `*.googleapis.com`, `*.twilio.com`, `api.nvidia.com` |
| **Filesystem** | Read‑only on email storage, read/write on app data                               |
| **Approval**   | All outbound actions require explicit owner approval                             |

**Approval flow:**

```
+---------------------------------------------------+
|  Human Approval Gate                             |
+---------------------------------------------------+
|                                                 |
|  1. RestoClaw wants to send an email            |
|                                                 |
|  2. Owner receives approval prompt in:          |
|     * Email                                     |
|     * Google Chat                               |
|     * SMS (Twilio)                              |
|                                                 |
|  3. Owner replies: "approve" or "yes"           |
|                                                 |
|  4. Email is sent successfully!                 |
|                                                 |
+---------------------------------------------------+
```

### 5. Configuration & Onboarding

After running `./scripts/onboard.sh`, your `.env` contains:

```bash
# Restaurant info
RESTAURANT_NAME="My Restaurant"
RESTAURANT_EMAIL="owner@myrestaurant.com"

# Google OAuth (Gmail API)
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REFRESH_TOKEN=...

# Twilio (optional)
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=+1234567890

# Schedule (cron format)
DIGEST_MORNING="0 7 * * *"
DIGEST_LUNCH="0 12 * * *"
DIGEST_AFTERNOON="0 16 * * *"
DIGEST_EVENING="0 21 * * *"
```

### 6. Conversation Memory

RestoClaw stores conversation context in SQLite:

```sql
CREATE TABLE threads (
  thread_id TEXT PRIMARY KEY,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  context JSONB
);
```

**Features:**

- Persists across restarts
- Links outbound messages to original digest
- Stores reply history per thread

---

## 🏗️ Architecture Overview

See the [Technical Design Document](docs/technical_design_doc.md) for detailed architecture:

```mermaid
flowchart TD
    subgraph External[External Systems]
        direction TB
        Gmail[ Gmail ]
        GoogleChat[ Google Chat ]
        Twilio[ Twilio ]
        PubSub[ PubSub ]
    end

    subgraph ChannelAdapters[Channel Adapters]
        direction TB
        GmailAdapter[Gmail Adapter]
        ChatAdapter[Chat Adapter]
        TwilioAdapter[Twilio Adapter]
        PubSubAdapter[PubSub Adapter]
    end

    subgraph ChannelManager[Channel Manager]
        Dispatch[Dispatch messages]
        Correlate[Correlate inbound]
    end

    subgraph SkillManager[Skill Manager]
        RestaurantDigest[restaurant-digest]
        ReplyDraft[reply-draft future]
    end

    subgraph AgentCore[OpenClaw Agent Core]
        Scheduler[Scheduler]
        ConversationMemory[Conversation Memory]
        ToolExecutor[Tool Executor]
    end

    subgraph NemoClaw[NVIDIA NemoClaw]
        NetworkPolicy[Network Policy]
        FSPolicy[FS Policy]
        ApprovalGate[Approval Gate]
    end

    %% External Systems to Channel Adapters
    Gmail --> GmailAdapter
    GoogleChat --> ChatAdapter
    Twilio --> TwilioAdapter
    PubSub --> PubSubAdapter

    %% Channel Adapters to Channel Manager
    GmailAdapter --> ChannelManager
    ChatAdapter --> ChannelManager
    TwilioAdapter --> ChannelManager
    PubSubAdapter --> ChannelManager

    %% Channel Manager to Skill Manager
    ChannelManager --> SkillManager

    %% Skill Manager to Agent Core
    SkillManager --> AgentCore

    %% Agent Core to NemoClaw
    AgentCore --> NemoClaw

    style External fill:#e1f5ff,stroke:#333,color:#000
    style ChannelAdapters fill:#fff3e0,stroke:#333,color:#000
    style ChannelManager fill:#e8f5e9,stroke:#333,color:#000
    style SkillManager fill:#f3e5f5,stroke:#333,color:#000
    style AgentCore fill:#eceff1,stroke:#333,color:#000
    style NemoClaw fill:#ffebee,stroke:#333,color:#000
```

See the [Technical Design Document](docs/technical_design_doc.md) for:

- Component details
- Data flow diagrams
- API contracts
- Security model
- Deployment & DevOps

---

## 🛠️ Configuration

### Environment Variables

| Variable               | Required | Description                                          |
| :--------------------- | :------- | :--------------------------------------------------- |
| `RESTAURANT_NAME`      | Yes      | Your restaurant's name (appears in digest headers)   |
| `RESTAURANT_EMAIL`     | Yes      | Your primary email address for digests               |
| `GOOGLE_CLIENT_ID`     | Yes      | OAuth client ID from Google Cloud Console            |
| `GOOGLE_CLIENT_SECRET` | Yes      | OAuth client secret                                  |
| `GOOGLE_REFRESH_TOKEN` | Yes      | OAuth refresh token (generated during onboarding)    |
| `TWILIO_ACCOUNT_SID`   | Optional | Twilio Account SID for SMS                           |
| `TWILIO_AUTH_TOKEN`    | Optional | Twilio auth token                                    |
| `TWILIO_PHONE_NUMBER`  | Optional | Twilio phone number (e.g., `+1234567890`)            |
| `GOOGLE_CHAT_WEBHOOK`  | Optional | Google Chat webhook URL for chat integration         |
| `LLM_MODEL`            | No       | LLM model name (default: `mistral-7b-instruct-v0.2`) |
| `LOOKBACK_HOURS`       | No       | Hours of email to scan (default: `12`)               |

### Skill Configuration

Create `config/restaurant-prompt.md` to customize LLM behavior:

```markdown
You are RestoClaw, an AI assistant for {{restaurant_name}}.

Your task: Read the following emails and create a concise digest.

Format each email with:

1. Category: [Vendor|Customer|Staff|System|Other]
2. Summary: One-sentence summary
3. Quote: Any important quoted text
4. Action: Suggested action if applicable
```

---

## 📊 Roadmap

### Current Status: v0.1 MVP (Complete)

| Feature                                   | Status |
| :---------------------------------------- | :----- |
| 4× daily email digests                    | ✅     |
| Multi-channel delivery (email, SMS, chat) | ✅     |
| Cross-channel conversational follow-up    | ✅     |
| Thread-ID context preservation            | ✅     |
| NemoClaw sandbox with approval gate       | ✅     |
| Structured logging & health endpoint      | ✅     |

### Next Releases

| Version | Feature                                | Target                         |
| :------ | :------------------------------------- | :----------------------------- |
| v0.2    | Auto‑reply drafting with approval      | See [Roadmap](docs/roadmap.md) |
| v0.3    | Inventory tracking + supplier ordering | See [Roadmap](docs/roadmap.md) |
| v0.4    | POS sync & daily sales brief           | See [Roadmap](docs/roadmap.md) |
| v0.5    | Review monitoring & response           | See [Roadmap](docs/roadmap.md) |
| v1.0    | Full Restaurant OS                     | See [Roadmap](docs/roadmap.md) |

**Full roadmap available at:** [docs/roadmap.md](docs/roadmap.md)

---

## 📁 Project Structure

```
RestoClaw/
├── README.md                   # This file
├── docs/
│   ├── technical_design_doc.md # Architecture, API contracts, security
│   ├── roadmap.md              # Full development roadmap
│   └── mvp_roadmap.md          # MVP release schedule
├── scripts/
│   ├── install.sh              # One-click installation
│   └── onboard.sh              # Interactive configuration wizard
├── config/
│   ├── default.yaml            # Default configuration
│   └── restaurant-prompt.md    # LLM prompt template
├── skills/
│   ├── restaurant-digest/      # Main MVP skill
│   │   ├── __init__.py
│   │   ├── main.py
│   │   └── prompt.py
│   └── twilio-sms/             # SMS channel adapter
├── .env.example                # Environment variable template
├── .gitignore
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

---

## 🔐 Security & Privacy

### What RestoClaw Never Does

- ❌ Sends raw emails to third parties
- ❌ Stores credentials in the cloud
- ❌ Sends messages without explicit approval
- ❌ Exports data from your premises

### Data Flow

1. Gmail emails are read via OAuth2 ( scopes: `gmail.readonly`, future: `gmail.modify`)
2. LLM processing happens locally (NVIDIA NIM) or on your cloud VM
3. Outbound messages are only sent after human approval
4. Conversation memory is stored locally (SQLite file)

### Network Policies (NemoClaw)

- ✅ `*.googleapis.com:443` - Gmail & Google Chat APIs
- ✅ `*.twilio.com:443` - SMS API
- ✅ `api.nvidia.com:443` - NVIDIA NIM LLM (optional)
- ❌ All other outbound connections blocked

---

## 📝 Configuration Examples

### Minimal `.env` (Email only)

```bash
RESTAURANT_NAME="My Restaurant"
RESTAURANT_EMAIL="owner@myrestaurant.com"
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REFRESH_TOKEN=your_refresh_token
```

### Full `.env` (All channels)

```bash
RESTAURANT_NAME="My Restaurant"
RESTAURANT_EMAIL="owner@myrestaurant.com"

# Google OAuth
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REFRESH_TOKEN=your_refresh_token

# Twilio (SMS)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# Google Chat
GOOGLE_CHAT_WEBHOOK=https://chat.googleapis.com/v1/spaces/.../messages

# Schedule
DIGEST_MORNING="0 7 * * *"
DIGEST_LUNCH="0 12 * * *"
DIGEST_AFTERNOON="0 16 * * *"
DIGEST_EVENING="0 21 * * *"
```

---

## 🐛 Troubleshooting

### Common Issues

**Digest not arriving?**

```bash
# Check if container is running
docker compose ps

# View logs
docker compose logs restaurant-digest

# Test Gmail connection
docker compose exec restaurant-digest \
  python -c "import skills.restaurant_digest.gmail_tool; print('Gmail OK')"
```

**Approval not working?**

- Ensure `security.human_approval` is set to `always` in `config/default.yaml`
- Check that approval gateway is enabled in NemoClaw policy

**LLM slow?**

- Use a GPU for local NIM inference
- Consider using a smaller model

---

## 🤝 Contributing

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) (TBD) for:

- Development setup
- Adding new skills
- Testing guidelines
- Code style

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/toxicoder/RestoClaw/issues)
- **Discussions:** [GitHub Discussions](https://github.com/toxicoder/RestoClaw/discussions)
- **License:** MIT - See [LICENSE](LICENSE) file

---

## 🙏 Acknowledgments

- Powered by [NVIDIA NemoClaw](https://github.com/NVIDIA/NemoClaw) sandbox
- Built on [OpenClaw](https://github.com/openclaw) agent framework
- Uses [NVIDIA NIM](https://build.nvidia.com/) for LLM inference

---

## Support My Projects

If you find this repository helpful and would like to support its development, consider making a donation:

### GitHub Sponsors

[![Sponsor](https://img.shields.io/badge/Sponsor-%23EA4AAA?style=for-the-badge&logo=github)](https://github.com/sponsors/toxicoder)

### Buy Me a Coffee

<a href="https://www.buymeacoffee.com/toxicoder" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="41" width="174">
</a>

### PayPal

[![PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/donate/?hosted_button_id=LSHNL8YLSU3W6)

### Ko-fi

<a href="https://ko-fi.com/toxicoder" target="_blank">
    <img src="https://storage.ko-fi.com/cdn/kofi3.png" alt="Ko-fi" height="41" width="174">
</a>

### Coinbase

[![Donate via Coinbase](https://img.shields.io/badge/Donate%20via-Coinbase-0052FF?style=for-the-badge&logo=coinbase&logoColor=white)](https://commerce.coinbase.com/checkout/e07dc140-d9f7-4818-b999-fdb4f894bab7)

Your support helps maintain and improve this collection of development tools and templates. Thank you for contributing to open source!

---

> restoclaw — giving restaurateurs their time back, one digest at a time 🧑‍🍳🦀
