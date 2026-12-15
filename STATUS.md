# Shamrock Node-RED — True Status

> **Last verified:** 2026-12-15 against `node_red_data/flows.json`, `node_red_data/settings.js`, `scripts/paused-outbound-tabs.json`, and `.github/workflows/validate-flows.yml` / `deploy-flows.yml`  
> **Repo:** `Shamrock2245/shamrock-node-red`  
> **Role:** Visual orchestration for Shamrock (schedules, webhooks, health). Not the system of record  
> **Runtime in this repo:** `docker-compose.yml` service `shamrock-nr` (container `shamrock-node-red`), host port `1880`. This compose file has no `ops` profile  
> **System of record:** `Shamrock2245/shamrock-leads` (leads, cases, paperwork). Prod checklist: `shamrock-leads/docs/ECOSYSTEM_PROD_CHECKLIST.md` §P1.5

---

## What this is

**Node-RED routes, schedules, and glues.** `shamrock-leads` is the Super CRM and the system of record for leads, cases, and paperwork. Business rules live there, server-side. Wix (`shamrock-bail-portal-site`) and Telegram (`shamrock-telegram-app`) only collect and display: no business logic and no secrets on those clients. GAS `@518` / `V518` is the Apps Script factory this repo calls through `GAS_WEBHOOK_URL`. Node-RED does not own county scraping.

| Analogy | Shamrock |
|---------|----------|
| Visual flows / cron / webhooks | **shamrock-node-red** (this repo) |
| CRM, cases, paperwork, scrapers | `shamrock-leads` |
| Public site (collect and display) | `shamrock-bail-portal-site` |
| School LMS | `shamrock-bail-school` |
| Telegram mini-apps (collect and display) | `shamrock-telegram-app` |

---

## Typical responsibilities (from README / docs)

- HTTP webhooks in and out (shared-secret gate in `settings.js` when `WEBHOOK_HMAC_SECRET` is set; provider paths listed there skip it)
- Crons on **enabled** tabs only (reminders, reports, health / Watchdog, leads automation sweeps)
- Staff-gated outreach relays (paused outbound tabs stay off)
- Ops dashboard pages (FlowFuse / Node-RED dashboard): 12 `ui-page` nodes
- Bridges that call GAS and `shamrock-leads` without owning their data

---

## Boundaries

| Do | Don’t |
|----|--------|
| Wire schedules and approved relays | Store leads, cases, or paperwork state (that is `shamrock-leads`) |
| Call GAS / leads HTTP APIs with env-backed URLs and `apiKey` | Issue a DocuSeal packet or a signing link |
| Leave disabled scraper and outreach tabs off | Dispatch `swfl-arrest-scrapers` or invent a booking |
| Fail closed when `GAS_WEBHOOK_URL` or `GAS_API_KEY` is missing | Commit live credentials into flow JSON |
| Treat Wix and Telegram payloads as collected input | Put business logic or secrets on those clients |

---

## Ecosystem

`shamrock-leads` is the system of record. This repo plus portal, school, and telegram-app are the other active surfaces. Wix and Telegram collect and display only.

Clerk-of-court case tracking is specced in `shamrock-leads` PR #368. The Court Clerk tab in this repo is disabled. Court Email & Reports only relays leads automation.

County scrapers fail closed inside `shamrock-leads`. `swfl-arrest-scrapers` is archived. This repo's Scraper Control tab is disabled, and the Digital Workforce `Run All Scrapers` exec is node-disabled.

Local docs: `docs/OVERVIEW.md`, `docs/SYSTEM.md`, `docs/INTEGRATIONS.md`, `docs/SCHEDULING.md`. Where those files disagree with this status, this file wins.

## Runtime inventory (2026-12-15)

`node_red_data/flows.json`: **1167** nodes, **36** tabs (**27** enabled, **9** disabled), **402** function nodes, **209** `http request` nodes, **98** inject nodes (**71** on enabled tabs), **15** `http in` nodes, **12** `ui-page`, **35** `ui-group`, **27** `ui-template`, **11** subflows. No function node is empty or only `return msg;`.

**Enabled tabs:** Shamrock Automations, The Digital Workforce (Advanced), Social Auto-Pilot, Morning Briefing, The Bounty Hunter, Watchdog, Payment Reminders, Revenue Snapshot, The Scout, Staff Performance, Bond Renewal Reminders, Repeat Offender Alerts, BlueBubbles iMessage Router, FindMy Tracker, Speed-to-Contact (iMessage), Paperwork Chase (iMessage), Court Email & Reports, Dashboard Brand & Command, Lead Qualification Engine, Bond Lifecycle Manager, OSINT Intelligence, Ops Digest Pack, Workflow Kit (Bus & Log), Public Site Monitors, iMessage & Tunnel Watchdog, First Appearance Auto-CRM Watcher, Morning Prospecting Call List.

**Disabled tabs:** The Court Clerk, The Closer, GAS Scheduler, WhatsApp Campaigns, Review Harvester, No-Show Escalation, Weather Posting, Scraper Control, Risk Mitigation Loop.

`scripts/paused-outbound-tabs.json` forces off: Risk Mitigation Loop, The Closer, No-Show Escalation, The Court Clerk, GAS Scheduler, Weather Posting. `start.sh` applies that file before boot.

**Not in `flows.json`:** Intake Pipeline tab, SignNow Tracker / Paperwork DocuSeal Tracker tab, `/signnow-event`, `/intake-pipeline`.

**Node-disabled on an enabled tab:** `6 AM Daily Scrape` and `Run All Scrapers` (command still names the archived scraper repo). Leave them disabled.

**Scout** (enabled) posts GAS action `scrapeExpansionCounties` at 05:00. That is a relay. It must not invent arrests. Jail truth and fail-closed source contracts stay in `shamrock-leads`.

**Workflows:** `Validate Node-RED Flows` (`.github/workflows/validate-flows.yml`) runs `scripts/validate_flows.py`, `scripts/check_paused_tabs.py`, unit tests, a Docker build, and an entrypoint boot test. `Deploy Node-RED Flows` (`.github/workflows/deploy-flows.yml`) runs on pushes to `main` that change `node_red_data/flows.json`, `settings.js`, or `package.json`, and on `workflow_dispatch`.

Rows below are a changelog. If a row says a tab is live and the inventory above says that tab is off or gone, the inventory wins.

## Fail-closed release (2026-08-16)

Commit `16f9572` was deployed through **Deploy Node-RED Flows** run `31976445036`. The legacy e-sign tracker tab, direct signing-link/reminder nodes, and legacy provider runtime configuration were removed from the active `flows.json`; no active Node-RED path can create a legacy packet or send a legacy signing link.

> **Operator route:** Use Super CRM for a validated Match → BondCase → explicit surety → assigned POA → staff-approved DocuSeal packet. Do not create or send a signing link from Node-RED; the required staff workflow smoke remains open.

All former hardcoded factory URLs and the executable GAS API-key fallback in `flows.json` were replaced with environment-backed settings. The deployed flow fails closed when `GAS_WEBHOOK_URL` or `GAS_API_KEY` is absent; it does not invent or substitute an endpoint.

## Factory auth body (2026-08-21)

GAS web apps do not receive HTTP headers. Scheduler, dashboard, and lifecycle jobs now send `apiKey` in the JSON body (and GET `?apiKey=`). Watchdog uses public `?action=health`. Sync VPS `flows.json` after pull.

## Recent changes (July 2026)

| Area | Status |
|------|--------|
| `docs/INTEGRATIONS.md` — Section 10: Shamrock Telegram App added | ✅ |
| `docs/INTEGRATIONS.md` — Section 11: Surety-Aware Data Flow cross-repo reference added | ✅ |
| Canonical `surety_id` routing documented (`osi` / `palmetto`) | ✅ |
| Super-admin identity: `admin@shamrockbailbonds.biz` full admin ecosystem-wide | ✅ |
| Lead Qualification Engine + Bond Lifecycle Manager tabs are enabled. Risk Mitigation Loop is **disabled** (forced off) | see inventory |
| Leads `POST /api/automation/*` sweeps for Node-RED (GAS_API_KEY) | ✅ |
| `deploy_lifecycle_automations.py` + `docs/SUPER_ADMIN.md` | ✅ |

**Repos in this stack:** `shamrock-leads` (system of record), `shamrock-bail-portal-site`, `shamrock-bail-school`, `shamrock-node-red`, `shamrock-telegram-app`.

| OSINT Intelligence + Ops Digest Node-RED tabs (`osint_ops_flows.json`) | ✅ |

| FlowFuse Dashboard Command Center (Shamrock emerald theme + logo) | ✅ |
| Public Site Monitors tab (FA/embeds/home read-only probes) | ✅ 2026-08-06 |
| GAS factory GET/POST jobs send `apiKey` in JSON body; factory to keep stable is **`@518` (`V518`)** via `GAS_WEBHOOK_URL` (do not mint a new `/exec`) | ✅ 2026-12-10 (sync VPS flows after pull) |
| Legacy `swfl-arrest-scrapers` repo **archived** — primary county scrapers & Super CRM / DocuSeal run inside `shamrock-leads` | ✅ 2026-12-07 |

| Workflow Kit subflows + Automation Builder page | ✅ |
| Morning Prospecting Call List (07:30 ET staff Slack TOP 3) | ✅ pack `morning_prospecting_flows.json` |
