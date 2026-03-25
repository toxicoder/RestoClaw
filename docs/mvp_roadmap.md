# RestoClaw MVP Roadmap – Email Digest & Conversational Follow‑Up

**Goal:** Deliver a usable, privacy‑first AI side‑kick that reads the restaurant owner’s inbox, creates concise digests 4× per day, and lets the owner continue the conversation in any channel (email, SMS, Google Chat).

---

## 📅 Timeline (8 weeks total)

| Week  | Milestone                                   | Primary Deliverable                                                                                                                                            | Success Criteria                                                                                                                                         |
| ----- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **Foundations**                             | Repo skeleton, Dockerfile, basic NemoClaw/OpenClaw install, logging, CI, config scaffolding.                                                                   | `docker compose up -d` starts a healthy agent that responds to `/health`.                                                                                |
| **2** | **Core Skill – Digest Generation**          | `restaurant-digest` skill skeleton, Gmail read tool, LLM‑based categorisation & summarisation pipeline.                                                        | Agent can generate a digest from a test mailbox and log it (no delivery yet).                                                                            |
| **3** | **Multi‑Channel Dispatch**                  | Channel adapters for Email, Google Chat, Twilio SMS; dispatcher that attaches a UUID `thread-id` to each outbound message.                                     | Digest arrives in all three enabled channels when triggered manually.                                                                                    |
| **4** | **Scheduler & Fallback**                    | Cron‑based scheduler (07:00, 12:00, 16:00, 21:00) + Gmail Pub/Sub push fallback.                                                                               | Digest is sent automatically at each scheduled time; if Pub/Sub is mis‑configured, cron still works.                                                     |
| **5** | **Conversation Memory & Thread‑ID Routing** | SQLite‑based conversation memory keyed by `thread-id`; inbound handler that extracts `thread-id` and restores context.                                         | Reply in any channel continues the same conversation (agent remembers prior digest and prior replies).                                                   |
| **6** | **NemoClaw Sandbox & Approval Gate**        | Apply network/FS policies; set approval gate to `always` for any outbound send/action.                                                                         | No outbound message leaves the sandbox without an explicit “approve” from the owner.                                                                     |
| **7** | **End‑to‑End MVP Test**                     | Full flow: scheduled digest → inbound reply (“dive into …”) → agent fetches original email → returns summary/quote → optional draft request → approval → send. | End‑to‑end latency < 2 min; all data stays on‑prem; logs show correct routing and approvals.                                                             |
| **8** | **Release & Documentation**                 | Tag `v0.1.0`, release notes, updated `ROADMAP.md`, one‑click installer script, basic usage guide.                                                              | Users can clone repo, run `./scripts/install.sh && ./scripts/onboard.sh && docker compose up -d` and receive a digest within the first scheduled window. |

---

## 🗂️ Detailed Task Breakdown (GitHub‑ready)

### Milestone: Foundations (Week 1)

- `#01 Init repo & baseline files`
- `#02 Add config skeletons & .env.example`
- `#03 Dockerfile + docker‑compose + CI workflow`
- `#04 Install NemoClaw + OpenClaw (scripts)`
- `#05 Create interactive onboarding script`
- `#06 Implement structured logging & health endpoint`
- `#07 Setup docs folder & GitHub issue templates`
- `#08 Push baseline & tag v0.0.0`

### Milestone: Email Digest MVP – Core Skill (Week 2)

- `#09 Create restaurant‑digest skill skeleton`
- `#10 Implement Gmail read/search tool`
- `#11 Build categorization + summarization pipeline` (LLM prompt, fallback rule‑based categorization)
- `#12 Unit test digest generation (mocked LLM)`

### Milestone: Multi‑Channel Dispatch (Week 3)

- `#13 Implement thread‑ID based memory store` (SQLite DAO)
- `#14 Implement multi‑channel dispatcher with thread‑ID` (email, sms, google_chat)
- `#15 Complete Google Chat inbound/outbound` (webhook/FastAPI)
- `#16 Complete Twilio inbound/outbound` (Twilio webhook)
- `#17 Unit test channel dispatch (all three channels receive a message)`

### Milestone: Scheduler & Fallback (Week 4)

- `#18 Add schedule entries (cron strings) to config/default.yaml`
- `#19 Integrate APScheduler (or native cron) to invoke skill per time‑of‑day`
- `#20 Set up Gmail Pub/Sub push notification (topic/subscription) as fallback`
- `#21 Integration test: trigger cron & PubSub paths, verify dispatch`

### Milestone: Conversation Memory & Thread‑ID Routing (Week 5)

- `#22 Wire conversation memory into agent (load/store per thread‑id)`
- `#23 Implement inbound handler for Email, Google Chat, Twilio that extracts thread‑id`
- `#24 Unit test cross‑channel continuity (send digest, reply in SMS, reply in email, verify context)`

### Milestone: NemoClaw Sandbox & Approval Gate (Week 6)

- `#25 Run `nemoclaw onboard` to generate default sandbox policies`
- `#26 Verify network policy: allow *.googleapis.com, *.twilio.com, api.nvidia.com`
- `#27 Verify FS policy: read‑only on mail storage, read‑write on app data`
- `#28 Set approval gate to “always” in config/default.yaml`
- `#29 Test approval gate: send digest, request action, verify prompt appears, approve → action proceeds`

### Milestone: End‑to‑End MVP Test (Week 7)

- `#30 Spin up test Gmail account (throw‑away or test workspace)`
- `#31 Trigger morning digest manually (`nemoclaw run-skill restaurant-digest --time morning`)`
- `#32 Verify digest arrives in all three enabled channels`
- `#33 Reply in Google Chat: “What was the vendor email about?” → agent fetches email, returns summary+quote`
- `#34 Reply via SMS: “Draft a reply accepting the new price.” → agent creates draft, asks for approval`
- `#35 Approve via email: “send” → agent sends email via Gmail tool`
- `#36 Measure end‑to‑end latency (< 2 min) and log metrics`

### Milestone: Release & Documentation (Week 8)

- `#37 Bump version to v0.1.0 (README badge or VERSION file)`
- `#38 Create GitHub Release v0.1.0 with release notes`
- `#39 Update ROADMAP.md to show completed milestone`
- `#40 Add docs/release-notes/v0.1.0.md`
- `#41 Create one‑click installer script (scripts/install-all.sh)`
- `#42 Post launch announcement in Discussions`

---

## 📈 Visual Snapshot (Mermaid Gantt – optional)

```mermaid
gantt
    title RestoClaw MVP – Email Digest & Conversation (8‑week plan)
    dateFormat  YYYY-MM-DD
    excludes    weekends

    section Foundations
    Repo & Config          :a1, 2025-08-27, 7d
    Docker & CI            :a2, after a1, 5d
    Core Install           :a3, after a2, 4d
    Onboarding Wizard      :a4, after a3, 3d
    Logging & Health       :a5, after a4, 2d
    Docs & Templates       :a6, after a5, 2d
    Initial Tag            :a7, after a6, 1d

    section Core Digest Skill
    Skill Skeleton         :b1, after a7, 3d
    Gmail Tool             :b2, after b1, 4d
    Digest Logic           :b3, after b2, 5d
    Digest Unit Test       :b4, after b3, 2d

    section Multi‑Channel Dispatch
    Memory Store           :c1, after b4, 2d
    Dispatcher             :c2, after c1, 3d
    Google Chat Adapter    :c3, after c2, 3d
    Twilio SMS Adapter     :c4, after c3, 3d
    Channel Tests          :c5, after c4, 2d

    section Scheduler & Fallback
    Cron Entries           :d1, after c5, 2d
    APScheduler Integration:d2, after d1, 2d
    PubSub Fallback        :d3, after d2, 2d
    Scheduler Tests        :d4, after d3, 2d

    section Conversation Memory
    Memory Wire            :e1, after d4, 2d
    Inbound Handler        :e2, after e1, 3d
    Cross‑Channel Test     :e3, after e2, 3d

    section Security & Approval
    NemoClaw Onboard       :f1, after e3, 2d
    Policy Verify          :f2, after f1, 2d
    Approval Gate Config   :f3, after f2, 1d
    Approval Gate Test     :f4, after f3, 2d

    section End‑to‑End Test
    Test Setup             :g1, after f4, 2d
    Digest Trigger         :g2, after g1, 1d
    Multi‑Channel Verify   :g3, after g2, 1d
    Chat Dive‑In           :g4, after g3, 1d
    SMS Draft Request      :g5, after g4, 1d
    Email Approve & Send   :g6, after g5, 1d
    Latency & Logging      :g7, after g6, 1d

    section Release
    Version Bump           :h1, after g7, 1d
    GitHub Release         :h2, after h1, 1d
    Roadmap Update         :h3, after h2, 1d
    Release Notes          :h4, after h3, 1d
    Installer Script       :h5, after h4, 1d
    Announcement           :h6, after h5, 1d
```

---

## 🎯 Definition of Done for the MVP

- **Feature completeness**: 4× daily digests, cross‑channel conversation with full context.
- **Privacy**: No restaurant data leaves the host unless explicitly sent via an approved channel (network/FS policies enforced).
- **Security**: All outbound actions require explicit owner approval (`always` mode).
- **Reliability**: Cron + Pub/Sub fallback guarantees delivery; health‑check restarts container on failure.
- **Usability**: After a single onboarding run (`./scripts/onboard.sh`) the owner never needs to leave their existing inbox/chat apps.
- **Observability**: Structured JSON logs, `/health` endpoint, and basic metrics (digest latency, approval counts).

When all the above items are checked off, tag the release `v0.1.0` and announce the MVP as ready for real‑world restaurant owners.
