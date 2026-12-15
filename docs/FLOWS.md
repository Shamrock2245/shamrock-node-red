# 📑 FLOWS.md — Detailed Flow Tab Reference

> **Narrative below was written 2026-03-17 and is not the runtime inventory.**  
> **Current tabs, enablement, and counts:** [`STATUS.md`](../STATUS.md) (verified 2026-12-15 against `flows.json`).  
> Where this file names a tab or endpoint that STATUS says is disabled or absent, STATUS wins.

Absent from `flows.json`: **SignNow Tracker**, **Intake Pipeline**, `/signnow-event`, `/intake-pipeline`.

Disabled tabs: The Court Clerk, The Closer, GAS Scheduler, WhatsApp Campaigns, Review Harvester, No-Show Escalation, Weather Posting, Scraper Control, Risk Mitigation Loop.

Node-disabled on The Digital Workforce: **6 AM Daily Scrape** and **Run All Scrapers** (the command still points at archived `swfl-arrest-scrapers`). Do not enable them. Scrapers fail closed in `shamrock-leads`.

Clerk-of-court case tracking is specced in `shamrock-leads` PR #368. The enabled court path is **Court Email & Reports**, which relays leads automation. It is not the case record.

---

## Tab 1: Shamrock Automations (Main Dashboard)

**Purpose**: The ops command center. Houses the dashboard, scraper controls, investigation forms, reporting buttons, and 12 auto-refreshing data displays.
**Node count**: 209
**Completeness**: ✅ 100%

### Data Flows

#### Scraper Pipeline
```
Force Scrape Lee County (button) ──→ Prepare Scrape Payload ──→ POST GAS Webhook
Trigger Scrape (button) ──→ GAS Scraper API ──→ Response debug
Webhook: /api/scraper/webhook ──→ Format Scrape Alert ──→ POST to Slack
⏱ Feed Scraper Health Matrix (120s) ──→ Build Scraper Health Data ──→ Dashboard table
```

#### IRB Deep Search & 5-Channel Outreach ✅
```
IRB Deep Search (form)
  ├── First Name, Last Name, DOB, State, City
  └──→ Fetch & Parse IRB Hits ──→ Display Relatives (template)
                                      ↓
                              Trigger Outreach (button)
                                      ↓
                  Channel Select: [SMS] [WhatsApp] [Telegram] [Email] [Voice]
                                      ↓
         ┌──────────┬──────────┬──────────┬──────────┐
         ↓          ↓          ↓          ↓          ↓
    Twilio SMS  WhatsApp WA  Telegram   GAS Email  ElevenLabs
      POST       POST        Bot API    Bridge      Call POST
         └──────────┴──────────┴──────────┴──────────┘
                              ↓
                    Outreach Status Panel (dark glassmorphism)
```

#### Agency Management Buttons (All Production-Hardened ✅)
```
[Button] ──→ [Hardened Payload Func] ──→ [GAS HTTP Request] ──→ [Slack Result]

All buttons have: shutdown check, GAS URL validation, timestamped payloads, detailed params.

Buttons:
  ✅ Void/Discharge Recon (30-day lookback, auto-flag mismatches)
  ✅ Generate Commissions / 1099 (sub-agent breakdown, $600 threshold)
  ✅ Generate Liability Report (group by county, active + forfeited)
  ✅ Install/Run Court Reminders (7/3/1/0 day schedule, quiet hours 9PM-8AM)
  ✅ Install/Run Check-Ins (weekly Monday 10 AM, escalate after 2 missed)
  ✅ Install/Run Payment Recon (3-day reminders, 3-day grace, 30-day collections)
```

#### Auto-Refreshing Data Displays (All Wired ✅)
All 12 displays have: inject timer → builder function → styled template
```
⏱ 120s  → Build Scraper Health Matrix Data  → Scraper Health Matrix (table)
⏱ 30s   → Build Shamrock's Leads Data       → Bounty Board (gold theme 🏆)
⏱ 30s   → Build Live Chat Feed Data         → Omni-Inbox (blue theme 💬)
⏱ 60s   → Build Red Flag Ledger Data        → Red Flag Ledger (red theme 🚩)
⏱ 60s   → signing-pipeline template (historical). No SignNow Tracker tab
⏱ 120s  → Build Hydration Logs Data         → Data Hydration (cyan theme 💧)
⏱ 300s  → Build Court Events Data           → Court Dates (green theme ⚖️)
⏱ 60s   → Build Revenue Snapshot Data       → Revenue Chart
⏱ 60s   → Build Live Funnel Drops Data      → Funnel Chart
⏱ 3600s → Build Global Forfeiture Data      → Forfeiture Alarm
⏱ 150s  → Build GAS Bridge Status Data      → Bridge Status
⏱ 60s   → Build OpenAI Usage Data           → OpenAI Gauge
```

---

## Tab 2: The Digital Workforce (Advanced)

**Purpose**: Webhook router. Receives all inbound events and dispatches to GAS for processing.
**Node count**: 77
**Completeness**: ✅ 100%

### Webhook Routes
```
/intake-start        ──→ Mark Pending (global context) ──→ Update dashboard
/intake-complete     ──→ Mark Complete ──→ forward to GAS / leads (no SignNow packet from this repo)
/whatsapp            ──→ Trigger GAS (Twilio) ──→ AI Conversation Handler
/telegram            ──→ Trigger GAS (Telegram) ──→ AI Conversation Handler
/webhook/scout       ──→ Filter Bounty > $2,500 ──→ Bounty Board + Slack
/webhook/telegram-bot        ──→ Route Bot Update ──→ Forward to GAS (Bot)
/webhook/telegram-conversation ──→ Process Conversation ──→ GAS Conversation
/webhook/elevenlabs-status   ──→ Process Voice Call Status ──→ Log + Slack
/webhook/telegram-miniapp    ──→ Process MiniApp Data ──→ GAS MiniApp
/webhook/scraper-results     ──→ Process Scraper Results ──→ Log to GAS + Dashboard

6 AM Daily Scrape is **node-disabled**. Do not wire it to `swfl-arrest-scrapers`.
Set Globals on Start (once) ──→ Configure Global Vars (all URLs, keys set)
```

---

## Tab 3: GAS Scheduler — DISABLED

The tab is disabled and `paused-outbound-tabs.json` forces it off. The 16 tasks below do not run.

**Purpose**: Master cron scheduler for all GAS backend tasks.
**Node count**: 103
**Completeness**: ✅ 100%

### 16 Scheduled GAS Tasks
Each follows: `Inject (timer) → Hardened Prep Function → HTTP POST to GAS → Result Handler → Slack Log`

| Task | Interval | GAS Action |
|---|---|---|
| Auto Posting Engine | 6h | `runAutoPostingEngine` |
| Concierge Queue | 5m | `processConciergeQueue` |
| Score & Sync | 30m | `scoreAndSyncQualifiedRows` |
| Poll Wix Intake | 2m | `pollWixIntakeQueue` |
| Refresh Google Tokens | 45m | `refreshGoogleTokens` |
| TG Court Reminders | 1h | `TG_processCourtDateReminders` |
| Check for Changes | 10m | `checkForChanges` |
| Refresh Long-Lived Tokens | 12h | `refreshLongLivedTokens` |
| Repeat Offender Scan | 4h | `runDailyRepeatOffenderScan` |
| Risk Intelligence | 2h | `runRiskIntelligenceLoop` |
| Daily Court Reminders | 24h | `processDailyCourtReminders` |
| Weekly Payment Progress | 168h | `TG_processWeeklyPaymentProgress` |
| Retry Failed Posts | 1h | `retryFailedPosts` |
| Automated Check-Ins | 24h | `sendAutomatedCheckIns` |
| Court Date Proximity | 6h | `checkCourtDateProximity` |
| Reconcile Payment Plans | 24h | `reconcilePaymentPlans` |

---

## Older specialized tabs

Headings below that do not say DISABLED or NOT IN flows.json may still describe an enabled tab. Confirm in [`STATUS.md`](../STATUS.md) before treating a cron as running.

### Social Auto-Pilot (13 nodes)
Three daily crons (8 AM, 2 PM, 8 PM) → Fetch content from GAS → OpenAI generation → Post to platforms → Log to Slack

### The Court Clerk — DISABLED
Tab is off. Case tracking is `shamrock-leads` PR #368. Do not send Twilio reminders from this tab. Enabled relay: Court Email & Reports → `POST /api/automation/court-email-scan` on `LEADS_PUBLIC_URL`.

### The Closer — DISABLED
Tab is off (`paused-outbound-tabs.json`). Do not send client drips by enabling it.

### Morning Briefing (12 nodes)
7 AM cron → GAS Briefing API (arrests, intakes, revenue, compliance) → System Health Check → Combine → Format Block Kit → POST to Slack #ops

### The Bounty Hunter (15 nodes)
Hourly cron → Fetch unposted bonds (Lee, Collier, Charlotte) → Filter >$2,500 → Lead scoring → Hot/Warm split → POST to Slack #alerts

### Watchdog (13 nodes)
5-min cron → Check ngrok (localhost:4040/api/tunnels) → Check GAS (healthCheck) → Check Wix (HEAD shamrockbailbonds.biz) → Collect → Evaluate → Alert if degraded

### WhatsApp Campaigns — DISABLED
Outbound drip tab is off.

### SignNow Tracker — NOT IN flows.json
SignNow is retired. DocuSeal packets are staff-issued in `shamrock-leads`. There is no paperwork-tracker tab to rename.

### Review Harvester — DISABLED
10 AM cron → Fetch bonds posted in last 48h → Filter eligible (exclude already reviewed) → Send review solicitation SMS → Slack report

### Payment Reminders (13 nodes) ✅ ENABLED
9 AM cron → Fetch upcoming payments (3 days ahead + overdue) → Send reminders via SMS + WhatsApp → Slack report

### No-Show Escalation — DISABLED
Forced off in `paused-outbound-tabs.json`.

### Intake Pipeline — NOT IN flows.json
Do not recreate a path that creates a signing packet or sends a signing link.

### Revenue Snapshot (11 nodes)
6 PM cron → Fetch daily revenue from GAS (SwipeSimple) → Calculate stats (today vs yesterday + projections) → Format → POST to Slack

### The Scout (enabled relay, not a scraper)
5:00 AM cron → `scrapeExpansionCounties` via `GAS_WEBHOOK_URL` → parse → Slack. Zero new arrests drops the message. Do not invent bookings. Source contracts live in `shamrock-leads` and fail closed.

### Staff Performance (11 nodes)
Friday 5 PM cron → Fetch weekly stats (bonds written, revenue, response time, satisfaction) → Build leaderboard → Format → POST to Slack

### Weather Posting — DISABLED
Forced off.

### Bond Renewal Reminders (nodes)
Daily 8 AM cron → GAS `checkBondRenewals` → Filter bonds approaching renewal date → Send SMS reminders via Twilio → POST summary to Slack #ops

### Scraper Control — DISABLED
This tab dispatched GitHub Actions on archived `swfl-arrest-scrapers`. Leave it off. Do not add counties here.

---

## Tabs 23-26: BlueBubbles & iMessage Integration (NEW — May 2026)

> These tabs connect Node-RED directly to the ShamrockLeads Python dashboard (`https://leads.shamrockbailbonds.biz`) and the BlueBubbles iMessage server. All outbound iMessages go through the dashboard's `/api/imessage/send` endpoint. The dashboard URL is `SHAMROCK_DASHBOARD_URL`. Machine auth is the `X-API-Key` header set from `GAS_API_KEY` (same value as the dashboard's `GAS_API_KEY`), with `LEADS_INTERNAL_TOKEN` / `INTERNAL_API_TOKEN` as alternates. `SHAMROCK_DASHBOARD_API_KEY` is only a legacy alias and has no default.

### BlueBubbles iMessage Router (22 nodes)
```
POST /webhook/bluebubbles  ──→ ACK 200 (immediate)
                           ──→ BB Event Router (classify: new-message, status-update, other)
                                    ↓ new-message
                           Classify Inbound (check_in | intake_inquiry | geo_inquiry | general)
                                    ├──→ Log to Slack #leads (intake_inquiry only)
                                    └──→ Forward only when BB_INBOUND_FORWARD_TO_DASHBOARD=true
                                         (default off; dashboard already receives BlueBubbles.
                                          Same message GUID forwarded at most once per 24h.)

POST /internal/bb-send     ──→ Prep BB Send ──→ Dashboard /api/imessage/send ──→ Result
```

### FindMy Tracker (12 nodes)
```
⏰ Every 15 Min ──→ GET /api/imessage/findmy?refresh=true (dashboard)
                ──→ Process Locations (Lee County bounds check)
                        ├── All in county → debug log
                        └── Breach detected → Format Alert → POST Slack #alerts
```
Lee County bounding box: lat 26.30–26.80, lon -82.30 to -81.50

### Speed-to-Contact (iMessage) (14 nodes)
```
POST /webhook/speed-to-contact (triggered by Scout on new arrest)
    ──→ ACK 200 (immediate)
    ──→ Prep Outreach (build message with geo-link)
    ──→ Try iMessage via BB ──→ Check Result
            ├── Success → Log to Slack #leads
            └── Fail    → Twilio SMS Fallback → Log to Slack #leads
```

### Paperwork Chase (iMessage) (15 nodes)
```
⏰ Every 2 Hours ──→ GET /api/paperwork/pending (dashboard)
                ──→ Process List (determine escalation by age)
                        0-4h old  → iMessage reminder (BB)
                        4-8h old  → SMS reminder (Twilio via BB fallback)
                        8h+ old   → ElevenLabs voice call escalation
                ──→ Send Reminders Loop (respects 2h cooldown per contact)
```
