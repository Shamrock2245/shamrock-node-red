# 🍀 Shamrock Node-RED — Central Nervous System

> **The automation engine powering the most modern bail bond agency in the country.**

[![Node-RED](https://img.shields.io/badge/Node--RED-v4+-red?logo=nodered)](https://nodered.org)
[![Dashboard](https://img.shields.io/badge/Dashboard-FlowFuse_v1.30-blue)](https://dashboard.flowfuse.com)
[![Status](https://img.shields.io/badge/Status-🟢_Operational-brightgreen)]()

---

## True status

See **[`STATUS.md`](./STATUS.md)**. Counts below were checked against `node_red_data/flows.json` on 2026-12-15.

This repo is the visual orchestration layer: flows, crons, and webhooks among GAS, `shamrock-leads`, Twilio, Slack, Telegram, and health checks. **`shamrock-leads` is the Super CRM and the system of record** for leads, cases, and paperwork. This repo is not that UI, and it is not the Bail School LMS (`shamrock-bail-school`). Wix and Telegram only collect and display; they do not hold business logic or secrets. SignNow is retired. DocuSeal packets are staff-issued inside Super CRM.

---

## What This Is

This is the **Node-RED instance** for Shamrock Bail Bonds. It routes work. It does not own CRM, case, or jail data.

- **Routes** events among Wix, Google Apps Script, Twilio, Slack, Telegram, leads, and ElevenLabs. DocuSeal stays inside `shamrock-leads`. SignNow is retired.
- **Hosts** nine named agent tabs (Concierge, Clerk, Analyst, Investigator, Closer, Court Clerk, Bounty Hunter, Watchdog, Scout). The Closer and Court Clerk tabs are disabled. The Clerk scraper exec is disabled. See [`.agents/AGENTS.md`](.agents/AGENTS.md).
- **Serves** 12 dashboard pages (`ui-page`) and 35 groups.
- **Defines** 98 inject nodes (71 of them sit on enabled tabs). The 6 AM scraper inject is disabled.
- **Exposes** 15 `http in` endpoints. `settings.js` checks a shared secret (`x-webhook-secret` or `x-api-key` against `WEBHOOK_HMAC_SECRET`) except on the provider paths listed in that file. If the secret is unset, those other webhooks are allowed through.
- **Relays** staff-approved outreach. It does not blast SMS, WhatsApp, or iMessage on its own.
- **Can** call MongoDB from two nodes. Arrest and case records live in `shamrock-leads`.

---

## Quick Start

```bash
cd /path/to/shamrock-node-red

# Start Node-RED (recommended)
./start.sh

# Or start with ngrok for webhooks
./start.sh --ngrok

# Access the editor
open http://localhost:1880

# Access the dashboard
open http://localhost:1880/dashboard
```

### Environment Setup
Copy `.env.example` to `.env` and configure all required variables:
```bash
cp .env.example .env
# Edit .env with your credentials:
# - GAS_WEBHOOK_URL, GAS_API_KEY
# - SLACK_BOT_TOKEN
# - TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN
# - MONGODB_URI
# - WEBHOOK_HMAC_SECRET
# - LEADS_PUBLIC_URL / SHAMROCK_DASHBOARD_URL → https://leads.shamrockbailbonds.biz
```

## Flow validation and deploy

Pull requests and pushes to `main` run **Validate Node-RED Flows** (`scripts/validate_flows.py`). Deploy stays a separate workflow, `.github/workflows/deploy-flows.yml`. It starts on its own when a push to `main` changes `node_red_data/flows.json`, `node_red_data/settings.js`, or `node_red_data/package.json`, and when someone runs it by hand (`workflow_dispatch`).

To make a failing validation hold production back, pick one of these later:

1. **Required check.** In the ruleset or branch protection rule for `main`, require the status check `Validate Node-RED Flows / Validate flows` before merging. A pull request that fails validation cannot land, so the push that starts deploy has already passed the check.
2. **Make deploy wait.** In `.github/workflows/deploy-flows.yml`, run `python3 scripts/validate_flows.py` inside the existing validate job and fail that job when the script fails. The deploy job already needs that validate job, so a bad flow never ships. This also covers a manual deploy and a direct push to `main`.

---

## Documentation Index

| Document | Purpose |
|---|---|
| [OVERVIEW.md](docs/OVERVIEW.md) | Ecosystem map. `shamrock-leads` is the system of record |
| [SYSTEM.md](docs/SYSTEM.md) | Architecture. Tab inventory is STATUS.md |
| [AGENTS.md](.agents/AGENTS.md) | Nine named roles. Closer, Court Clerk, and the scraper exec are paused |
| [INTEGRATIONS.md](docs/INTEGRATIONS.md) | External services — GAS, Twilio, Slack, Telegram, DocuSeal (SignNow retired), ElevenLabs |
| [APIS.md](docs/APIS.md) | HTTP endpoints, webhooks, rate limits, security |
| [CAPABILITIES.md](docs/CAPABILITIES.md) | Feature inventory — 40+ capabilities by business function |
| [FLOWS.md](docs/FLOWS.md) | Detailed reference for every flow tab |
| [TASKS.md](docs/TASKS.md) | Prioritized backlog with effort estimates |
| [SCHEDULING.md](docs/SCHEDULING.md) | Older timetable. Disabled tabs in that file are not running |
| [SECURITY.md](docs/SECURITY.md) | PII handling, secrets management, compliance |
| [DEVELOPMENT.md](docs/DEVELOPMENT.md) | Developer & AI agent onboarding, conventions, deployment guide |
| [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common issues and fixes |
| [RUNBOOKS.md](docs/RUNBOOKS.md) | Step-by-step operational procedures |
| [Dashboard Capabilities](docs/dashboard-capabilities.md) | All 25 dashboard capabilities — implementation status |

---

## System Architecture

```
  ┌─────────┐  ┌─────────┐  ┌──────────┐  ┌──────────────┐
  │   Wix   │  │ Twilio  │  │Telegram  │  │ shamrock-    │
  │ collect │  │SMS/WA   │  │ collect  │  │ leads (SoR)  │
  └────┬────┘  └────┬────┘  └────┬─────┘  └──────┬───────┘
       │            │            │               │
       └────────────┴────────────┴───────┬───────┘
                                         │
                               ┌─────────▼────────┐
                               │    NODE-RED       │
                               │  36 tabs (27 on)  │
                               │  1167 nodes       │
                               │  98 injects       │
                               │  15 http-in       │
                               └───┬──────────┬────┘
                                   │          │
                    ┌──────────────┘          └─────────────┐
                    │                                       │
               ┌────▼────┐  ┌──────────┐  ┌──────────┐  ┌───▼───────┐
               │  GAS    │  │  Slack   │  │ Eleven   │  │ Dashboard │
               │ @518    │  │          │  │  Labs    │  │ 12 pages  │
               └─────────┘  └──────────┘  └──────────┘  └───────────┘
```

DocuSeal is not a Node-RED peer. Staff issue packets in Super CRM. County jails are not scraped from this repo.

---

## Flow Tabs at a Glance

Verified from `node_red_data/flows.json` on 2026-12-15. `disabled: true` on the tab is off. There is no Intake Pipeline tab and no SignNow / DocuSeal tracker tab.

| Tab | Status | Key function |
|---|---|---|
| Shamrock Automations | On | Dashboard forms and ops relays |
| The Digital Workforce (Advanced) | On | Inbound webhooks. 6 AM scrape exec is node-disabled |
| Social Auto-Pilot | On | Social post crons |
| Morning Briefing | On | Daily Slack ops summary |
| The Bounty Hunter | On | High-value bond relay |
| Watchdog | On | Health checks |
| Payment Reminders | On | Payment reminder cron (kept enabled) |
| Revenue Snapshot | On | Daily revenue summary |
| The Scout | On | 5 AM GAS `scrapeExpansionCounties` relay. Not the scraper |
| Staff Performance | On | Weekly performance report |
| Bond Renewal Reminders | On | Renewal check (kept enabled) |
| Repeat Offender Alerts | On | Repeat-offender relay |
| BlueBubbles iMessage Router | On | iMessage webhook relay (kept enabled) |
| FindMy Tracker | On | FindMy poll via leads |
| Speed-to-Contact (iMessage) | On | Arrest webhook relay (kept enabled) |
| Paperwork Chase (iMessage) | On | Pending-paperwork chase via leads. Does not issue DocuSeal |
| Court Email & Reports | On | Leads court-email scan and bond/discharge reports |
| Dashboard Brand & Command | On | Dashboard theme and command center |
| Lead Qualification Engine | On | Leads qualification sweep |
| Bond Lifecycle Manager | On | Lifecycle sweep |
| OSINT Intelligence | On | OSINT pack |
| Ops Digest Pack | On | Ops digest |
| Workflow Kit (Bus & Log) | On | Subflow kit and Automation Builder |
| Public Site Monitors | On | Read-only public site probes |
| iMessage & Tunnel Watchdog | On | iMessage health |
| First Appearance Auto-CRM Watcher | On | Re-check unset bond amounts via leads |
| Morning Prospecting Call List | On | 07:30 ET staff Slack call list |
| The Court Clerk | Off | Forced off. Case tracking is `shamrock-leads` PR #368 |
| The Closer | Off | Forced off. No client drip from this tab |
| GAS Scheduler | Off | Forced off. 16 GAS jobs are not running from this tab |
| WhatsApp Campaigns | Off | Outbound drip |
| Review Harvester | Off | Review solicitation |
| No-Show Escalation | Off | Forced off |
| Weather Posting | Off | Forced off |
| Scraper Control | Off | Would dispatch archived `swfl-arrest-scrapers` |
| Risk Mitigation Loop | Off | Forced off |

---

## Super Admin

`admin@shamrockbailbonds.biz` is full admin across portal, school, and leads.  
See **[`docs/SUPER_ADMIN.md`](docs/SUPER_ADMIN.md)**.

Lifecycle automation deploy:

```bash
python3 deploy_lifecycle_automations.py
# or live: python3 deploy_lifecycle_automations.py --deploy
```

---

## Key Rules

1. **Node-RED routes. `shamrock-leads` decides.** Leads, cases, paperwork, and county scraping live there. GAS `@518` / `V518` is the script factory this repo calls through `GAS_WEBHOOK_URL`.
2. **Secrets in `.env`, never in function nodes.** Use `env.get()` or credential nodes. Do not hardcode a GAS `/exec` URL.
3. **Every HTTP request needs error handling.** Global catch paths post to Slack, with the throttle already in the formatters.
4. **Webhook gate is `httpNodeMiddleware` in `settings.js`.** It is a shared-secret compare, and listed provider paths skip it. An empty `WEBHOOK_HMAC_SECRET` lets the other paths through.
5. **Dashboard forms need `options`.** Empty options make an invalid node.
6. **Shutdown awareness.** Prep functions check `global.get('SYSTEM_SHUTDOWN')` before firing.
7. **Paused tabs stay paused.** `start.sh` runs `scripts/enforce-paused-tabs.js`. Do not re-enable them to "finish" a flow.

---

## Summary Stats

| Metric | Value |
|--------|-------|
| Flow tabs | 36 (27 enabled, 9 disabled) |
| Total nodes | 1167 |
| Function nodes | 402 |
| HTTP request nodes | 209 |
| Inject nodes | 98 (71 on enabled tabs) |
| `http in` endpoints | 15 |
| Dashboard pages | 12 |
| Dashboard groups | 35 |
| UI templates | 27 |
| Subflows | 11 |
| Stub functions (`return msg;` or empty) | 0 |

---

## Repo Structure

```
shamrock-node-red/
├── README.md                    # This file — project overview & doc index
├── .agents/                     # 🤖 AI agent configuration
│   ├── AGENTS.md                # Digital workforce directory (9 agents)
│   └── workflows/               # Agent workflow definitions
│       └── start-node-red.md    # Node-RED startup workflow
├── docs/                        # 📚 All reference documentation
│   ├── SYSTEM.md                # Architecture & tech stack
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
│   ├── dashboard-capabilities.md
│   └── images/                  # Diagrams and visual assets
├── node_red_data/               # ⚡ Node-RED userDir (THE RUNTIME)
│   ├── flows.json               # Master flow definitions (1167 nodes, 36 tabs)
│   ├── flows_cred.json          # Encrypted credentials (DO NOT COMMIT)
│   ├── settings.js              # Server configuration
│   ├── package.json             # Dashboard + contrib nodes
│   └── context/                 # Persistent flow context
├── start.sh                     # One-command startup script
├── docker-compose.yml           # Docker deployment config
├── .env.example                 # Environment variable template
└── .gitignore
```

---

## Related Repos

| Repo | Purpose |
|---|---|
| [shamrock-leads](https://github.com/Shamrock2245/shamrock-leads) | Super CRM. System of record for leads, cases, and paperwork. County scrapers live here and fail closed |
| [shamrock-bail-portal-site](https://github.com/Shamrock2245/shamrock-bail-portal-site) | Wix site. Collect and display only |
| [shamrock-telegram-app](https://github.com/Shamrock2245/shamrock-telegram-app) | Telegram mini-apps. Collect and display only |
| [shamrock-bail-school](https://github.com/Shamrock2245/shamrock-bail-school) | Bail School LMS |
| **shamrock-node-red** (this repo) | Visual orchestration only |

---

*Checked against `flows.json` on 2026-12-15.*
