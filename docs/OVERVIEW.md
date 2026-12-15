# 🗺 OVERVIEW.md — The Big Picture

> **Map of what this repo is allowed to touch. Runtime tabs: [`STATUS.md`](../STATUS.md).**  
> `shamrock-leads` is the system of record for leads, cases, and paperwork.

---

## Ecosystem

Node-RED routes. It does not own CRM, cases, or jail rosters.

### What's connected

| System | Direction | What flows |
|---|---|---|
| **Wix** | → Node-RED | Collected intake only. No business logic and no secrets on the client |
| **shamrock-leads** | ← → Node-RED | System of record. Automation relays, paperwork state, scrapers (fail closed) |
| **Google Apps Script** | ← Node-RED | Factory jobs via `GAS_WEBHOOK_URL` (`@518` / `V518`). Not the CRM |
| **Twilio** | ← Node-RED | Staff-gated SMS / WhatsApp. Campaign and closer tabs are off |
| **Slack** | ← Node-RED | Ops alerts and digests |
| **Telegram** | ← → Node-RED | Collect and display. Webhooks are relays |
| **DocuSeal** | staff in leads only | Not issued from Node-RED. SignNow is retired |
| **ElevenLabs** | ← Node-RED | Voice nodes that already exist |
| **County jails** | not this repo | Scraping is `shamrock-leads`. Scraper Control and the 6 AM exec are off |

---

## Intake and paperwork

Paperwork state lives in `shamrock-leads`. Staff issue DocuSeal there after Match → BondCase → surety → POA. Node-RED must not create a packet or send a signing link. SignNow is retired. The old 8-step picture that ended in a SignNow packet is not the current path.

Clerk-of-court case tracking is specced in `shamrock-leads` PR #368. This repo's Court Clerk tab is disabled. Court Email & Reports only relays leads.

Wix collects the public form. Telegram collects chat and mini-app input. Neither client holds the rules.

### Defendant vs. Indemnitor — Who's Who

```
┌─────────────────────────────────────────────────────────┐
│  DEFENDANT (the person in jail)                         │
│                                                         │
│  ┌──────────┬─────────┬──────────┬───────────┐          │
│  │  Name    │  DOB    │ Charges  │Bond Amount│          │
│  └──────────┴─────────┴──────────┴───────────┘          │
│  ┌──────────┬─────────┬──────────┐                      │
│  │Court Date│ Booking#│ Mugshot  │                      │
│  └──────────┴─────────┴──────────┘                      │
│                        ▲                                │
│                        │ "Guaranteed By"                │
│                        ▼                                │
│  INDEMNITOR (the co-signer paying the premium)          │
│                                                         │
│  ┌──────────┬─────────┬──────────┬───────────┐          │
│  │  Name    │  Phone  │  Email   │  Address  │          │
│  └──────────┴─────────┴──────────┴───────────┘          │
│  ┌────────────┬───────────┬────────────┐                │
│  │Relationship│Employment │  Income    │                │
│  └────────────┴───────────┴────────────┘                │
└─────────────────────────────────────────────────────────┘
```

Packet templates are staff-issued DocuSeal documents inside `shamrock-leads`. This repo does not keep a SignNow document list, and it does not generate those packets.

---

## Schedules

Do not use the old "39 tasks / SignNow every 30 min" cycle. GAS Scheduler, Court Clerk, Closer, WhatsApp Campaigns, Weather Posting, and the 6 AM scraper inject are off. The enabled schedule is the inject nodes on enabled tabs. See [`STATUS.md`](../STATUS.md) and [`SCHEDULING.md`](SCHEDULING.md).

Watchdog's tab is enabled. A 5-minute health inject on that tab is not a promise that every upstream API is healthy.

---

## 🧑‍💼 Digital Workforce at a Glance

```
┌──────────────────────────────────────────────────────────────────┐
│                    THE DIGITAL WORKFORCE                         │
│                                                                  │
│  🛎 Concierge    📋 Clerk      📊 Analyst    🔍 Investigator     │
│  "Front Desk"   "Data Entry"  "Underwriter" "Background Check"  │
│  Chat/SMS/WA    Scrapers      Risk Scoring   TLO/IRB/CLEAR      │
│                                                                  │
│  📱 Closer      ⚖️ Court Clerk  🏹 Bounty Hunter  🐕 Watchdog   │
│  "Follow-Up"   "Calendar"    "Big Fish"      "Health Monitor"   │
│  Drip SMS/WA   Court Dates   >$2.5K Bonds    5-min Checks       │
│                                                                  │
│  🕵️ Scout                                                        │
│  "Expansion"                                                     │
│  New Counties                                                    │
└──────────────────────────────────────────────────────────────────┘
```

Each agent has a dedicated Node-RED tab with its own triggers, processing logic, and output channels. See [AGENTS.md](../.agents/AGENTS.md) for full details.

---

## 📊 Dashboard Pages

```
┌─────────────────────────────────────────────────────────────┐
│                 OPERATIONS DASHBOARD                         │
│                 http://localhost:1880/dashboard               │
│                                                              │
│  Page 1: Operations Radar                                    │
│  ├── Booking Radar (live arrests, scraper controls)          │
│  └── Clerical Operations (county scrape buttons)             │
│                                                              │
│  Page 2: The Concierge (Ops)                                 │
│  ├── Omni-Inbox (chat feed, conversation view)               │
│  └── AI Ops & Controls (AI toggle, FAQ containment)          │
│                                                              │
│  Page 3: The Analyst (Risk Ops)                              │
│  ├── Background Investigations (search forms, IRB)           │
│  └── Underwriting & Risk Analysis (scoring, red flags)       │
│                                                              │
│  Page 4: Revenue & Closing Ops                               │
│  ├── Sales Funnel & Metrics (charts, revenue)                │
│  └── Packet display only. DocuSeal is issued in shamrock-leads     │
│                                                              │
│  Page 5: DevOps & Infrastructure                             │
│  ├── System Health (gauges, GAS bridge status)               │
│  └── DevOps Command Center (ElevenLabs dialer, PANIC)        │
│                                                              │
│  Page 6: Agency Management                                   │
│  ├── Automated Reporting (liability, commission, recon)      │
│  └── Client & Payment Operations (reminders, check-ins)      │
│                                                              │
│  Page 7: Operations                                          │
│  ├── Court Filings Generator (court docs, override)          │
│  └── AI Automation Control (walk-out watch, auto check-in)   │
└─────────────────────────────────────────────────────────────┘
```

---

## 📐 Data Flow Patterns

### Pattern 1: Cron → GAS → Slack
Most automated tasks follow this pattern:
```
⏰ Cron Trigger → 📝 Prepare Payload (function) → 🌐 POST to GAS → 📊 Format Result → 📣 POST to Slack
```

### Pattern 2: Webhook → Process → Alert
Inbound events from external services:
```
📡 HTTP Webhook → 🔍 Validate/Parse → 📝 Process (function) → 📣 Slack Alert + 🌐 GAS Update
```

### Pattern 3: Form → API → Dashboard
Dashboard form interactions:
```
📋 Dashboard Form → 📝 Format Payload → 🌐 API Call (GAS/Twilio/11Labs) → 📊 Update Dashboard Widget
```

### Pattern 4: Scraper → Filter → Outreach
Proactive lead generation:
```
⏰ Cron → 🖥 exec: Run Scraper → 🔍 Filter Results → 📱 SMS/WhatsApp Outreach → 📣 Slack Alert
```

---

## Quick Links

| Resource | URL |
|---|---|
| Node-RED Editor | http://localhost:1880 |
| Operations Dashboard | http://localhost:1880/dashboard |
| GitHub Repo | https://github.com/Shamrock2245/shamrock-node-red |
| Portal Site Repo | https://github.com/Shamrock2245/shamrock-bail-portal-site |
| Full Doc Index | [README.md](../README.md) |
