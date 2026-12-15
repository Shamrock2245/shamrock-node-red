# 🏗 SYSTEM.md — Shamrock Node-RED Architecture

> **Last Updated**: 2026-12-15
> **Owner**: Shamrock Bail Bonds — Digital Operations

---

## Role of Node-RED

Node-RED **routes**. `shamrock-leads` is the Super CRM and the system of record for leads, cases, and paperwork. County scraping lives there and fails closed (`swfl-arrest-scrapers` is archived). Wix and Telegram only collect and display.

Checked against `node_red_data/flows.json` on 2026-12-15:

1. **Receives** the 15 `http in` routes listed in [`APIS.md`](APIS.md). There is no SignNow webhook.
2. **Calls** GAS through `GAS_WEBHOOK_URL` (`@518` / `V518`) and calls `shamrock-leads` automation routes. It does not own those systems.
3. **Posts** alerts to Slack and relays staff-approved Twilio / iMessage / ElevenLabs work. The Closer, Court Clerk, WhatsApp Campaigns, Review Harvester, No-Show Escalation, Weather Posting, GAS Scheduler, Scraper Control, and Risk Mitigation Loop tabs are disabled.
4. **Serves** 12 dashboard pages (`ui-page`) and 35 groups.
5. **Schedules** 98 inject nodes, 71 of them on enabled tabs. The 6 AM scraper inject is node-disabled.

Full tab list: [`STATUS.md`](../STATUS.md).

---

## Tech Stack

| Component | Technology | Version |
|---|---|---|
| Runtime | Node-RED | v4+ |
| Dashboard | @flowfuse/node-red-dashboard | 1.30.2 |
| Themes | @node-red-contrib-themes/theme-collection | 4.1.1 |
| Slack | node-red-contrib-slack | 2.1.0 |
| Telegram | node-red-contrib-telegrambot | 17.1.0 |
| Twilio | node-red-node-twilio | 0.1.0 |
| OS | macOS (local dev) | — |
| Port | localhost:1880 | — |
| Dashboard | localhost:1880/dashboard | — |

---

## Data Directory Layout

```
shamrock-node-red/
├── README.md                    # Project overview & doc index
├── .agents/                     # 🤖 AI agent configuration
│   ├── AGENTS.md                # Digital workforce directory
│   └── workflows/               # Agent workflow definitions
├── docs/                        # 📚 Reference documentation
│   ├── SYSTEM.md                # This file — architecture reference
│   ├── OVERVIEW.md              # Big picture ecosystem map
│   ├── FLOWS.md                 # Flow tab deep dive
│   ├── INTEGRATIONS.md          # External services
│   ├── APIS.md                  # HTTP endpoints & webhooks
│   ├── CAPABILITIES.md          # Feature inventory
│   ├── SCHEDULING.md            # Cron schedule bible
│   ├── SECURITY.md              # PII, secrets, compliance
│   ├── DEVELOPMENT.md           # Developer & AI onboarding
│   ├── TROUBLESHOOTING.md       # Common issues & fixes
│   ├── RUNBOOKS.md              # Operational procedures
│   ├── TASKS.md                 # Prioritized backlog
│   └── images/                  # Diagrams and visual assets
├── node_red_data/               # ⚡ Node-RED userDir (THE RUNTIME)
│   ├── flows.json               # Master flow definitions (1167 nodes, 36 tabs)
│   ├── flows_cred.json          # Encrypted credentials (DO NOT COMMIT)
│   ├── settings.js              # Server config (auth, ports, context stores)
│   ├── package.json             # Installed node modules
│   └── context/                 # Persistent flow/global context data
├── start.sh                     # One-command startup script
├── docker-compose.yml           # Docker deployment config
└── .env.example                 # Environment variable template
```

---

## Environment & Secrets

All secrets are stored in Node-RED's credentials file (`flows_cred.json`) and/or settings.js environment variables.

| Secret | Used By | Storage |
|---|---|---|
| Slack Bot Token | Slack alerts, slash commands | `flows_cred.json` |
| Twilio SID/Auth | SMS, WhatsApp, voice | `flows_cred.json` |
| Telegram Bot Token | Chat bot, conversation handler | `flows_cred.json` |
| GAS webhook | All GAS calls | `GAS_WEBHOOK_URL` env. Not hardcoded in `flows.json` |
| GAS API key | JSON body / query `apiKey` | `GAS_API_KEY` env |
| SignNow API key | Retired | Leave unset. DocuSeal is staff-issued in `shamrock-leads` |
| ElevenLabs API Key | Voice AI calls | `flows_cred.json` |
| OpenAI API Key | AI processing | `flows_cred.json` (via GAS) |

> ⚠️ **Rule**: Never hardcode API keys in function nodes. Use `env.get()` or credential nodes.

---

## How to Start Node-RED

From the repo root:

```bash
./start.sh
```

That script installs missing userDir nodes, runs `scripts/enforce-paused-tabs.js`, and starts Node-RED with `node_red_data` as the user directory.

Dashboard: `http://localhost:1880/dashboard`  
Editor: `http://localhost:1880` (login is `adminAuth` in `node_red_data/settings.js`)

## Flow architecture

36 tabs (27 enabled, 9 disabled). The disabled set and the node counts are in [`STATUS.md`](../STATUS.md). Do not treat a March 2026 tab list as current. These tabs are **not** in `flows.json`:

- SignNow Tracker / Paperwork DocuSeal Tracker
- Intake Pipeline
