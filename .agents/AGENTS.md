# 🤖 AGENTS.md — Shamrock Digital Workforce (Node-RED Ops Fabric)

> **Last Updated:** 2026-12-15 · **Authoritative runtime truth:** [`STATUS.md`](../STATUS.md)  
> **The AI agents that operate through Node-RED as their orchestration layer.**

### Ecosystem Guardrails (Non-Negotiable — Read Before Editing Flows)
- **System of record:** `Shamrock2245/shamrock-leads` is the Super CRM. It owns leads, cases, and paperwork state. Node-RED routes; it does not store that truth.
- **Scrapers fail closed:** County scraping belongs to `shamrock-leads`. `Shamrock2245/swfl-arrest-scrapers` is **archived**. The Scraper Control tab is disabled, and the Digital Workforce `Run All Scrapers` exec (local archived-repo command) is node-disabled. Do not turn those back on, do not invent booking rows, and leave a blocked source off until leads has proven that source contract.
- **Signing boundary:** **DocuSeal (`https://sign.shamrockbailbonds.biz`)** is the sole active signing provider, and only staff inside Super CRM issue packets. **SignNow is retired.** There is no SignNow Tracker tab in `flows.json`. Never generate or send signing links from Node-RED.
- **Clerk-of-court cases:** Specced in `shamrock-leads` PR #368. The Court Clerk tab is disabled. Court Email & Reports only relays leads `/api/automation/court-email-scan` plus bond and discharge reports.
- **Clipboard doctrine:** Wix and Telegram only collect and display. Their webhooks in this repo are relays. No business logic and no secrets on those clients.
- **Outreach boundary:** Human-in-the-loop before client outreach. The Closer, Court Clerk, No-Show Escalation, Weather Posting, Risk Mitigation Loop, GAS Scheduler, WhatsApp Campaigns, and Review Harvester tabs are disabled. `scripts/enforce-paused-tabs.js` forces the set in `scripts/paused-outbound-tabs.json` back off at startup.
- **GAS factory auth:** GAS drops HTTP headers. Send `apiKey` in the JSON body (`POST`) or query param (`GET ?apiKey=`). Keep the stable deployment **`@518` / `V518`**. Never mint a new `/exec` URL, and never paste one into `flows.json`. Use `GAS_WEBHOOK_URL`.
- **Canonical contacts:** Main `(239) 332-2245` · Spanish `(727) 295-2245` · Text `(239) 955-0178` · Email `admin@shamrockbailbonds.biz` · HQ `1528 Broadway, Fort Myers, FL 33901`.

---

## Agent Philosophy

Each AI agent is treated as a **Digital Employee** with a defined role, responsibilities, and
performance metrics. Node-RED is their **nervous system** — it routes data to them, triggers
their actions, and feeds their outputs back into the business pipeline.

---

## Active Agents

### 1. 🛎 The Concierge — Front Desk AI
| Field | Value |
|---|---|
| **Role** | 24/7 Client Support & Intake |
| **Channels** | Web Chat, SMS, Telegram, WhatsApp |
| **Node-RED Tab** | Shamrock Automations (Omni-Inbox group) |
| **Skills** | FAQ answering, court date lookups, reassurance messaging, intake capture |
| **Goal** | "Stop the shopping" — capture leads before they call another agency |
| **Data Flow** | `Telegram/WhatsApp webhook → route → GAS or leads`. Wix and Telegram clients only collect and display |
| **Dashboard** | Concierge & Inbox page (`/concierge`) |
| **Status** | Tab **Shamrock Automations** is enabled. This repo does not own the conversation rules |

### 2. 📋 The Clerk — Data Entry Automation
| Field | Value |
|---|---|
| **Role** | Relay only. County scraping and case creation belong to `shamrock-leads` |
| **Channels** | Leads scraper endpoints. Not county websites from this repo |
| **Node-RED Tab** | Scraper Control is **disabled**. Digital Workforce `6 AM Daily Scrape` and `Run All Scrapers` are node-disabled |
| **Skills** | Do not scrape, OCR, or invent a booking here |
| **Goal** | Fail closed. A blocked source stays off |
| **Data Flow** | No live exec path. Do not point a node at `swfl-arrest-scrapers` |
| **Dashboard** | Scraper Control page exists; the tab that dispatches the archived repo is off |
| **Status** | ⏸ **Paused** — not a scraper |

### 3. 📊 The Analyst — Risk Assessment
| Field | Value |
|---|---|
| **Role** | Underwriting & Risk Scoring |
| **Channels** | Dashboard form input |
| **Node-RED Tab** | Shamrock Automations (Underwriting & Risk Analysis group) |
| **Skills** | Flight risk scoring (0-100), charge severity analysis, FTA probability |
| **Goal** | Smart writing — protect the bottom line with data-driven underwriting |
| **Data Flow** | `Indemnitor Scoring Matrix form → Calculate Flight Risk → Slack Alert` |
| **Dashboard** | Indemnitor Scoring Matrix form, Global Forfeiture Alarm |
| **Status** | 🟡 **Partial** — `Calculate Flight Risk` builds a Slack payload, then `→ Analyst` link-out has no wires |

### 4. 🔍 The Investigator — Deep Background Checks
| Field | Value |
|---|---|
| **Role** | TLO / CLEAR / IRB Background Checks |
| **Channels** | Dashboard form input |
| **Node-RED Tab** | Shamrock Automations (Background Investigations + IRB groups) |
| **Skills** | Cross-references background reports, relative discovery, outreach |
| **Goal** | Verify assets and relationships instantly |
| **Data Flow** | `Run Background Check form → Format JSON → GAS Investigator` |
| **Data Flow (IRB)** | `IRB Deep Search form → Fetch IRB → Display Relatives → Trigger Outreach (Twilio + ElevenLabs)` |
| **Dashboard** | Run Background Check form, Red Flag Ledger, IRB Deep Search |
| **Status** | Forms live on the enabled Shamrock Automations tab. Do not treat IRB outreach as permission to skip staff review |

### 5. 📱 The Closer — Follow-Up Automation
| Field | Value |
|---|---|
| **Role** | Lead follow-up relay (not client blasts from this tab) |
| **Channels** | None while the tab is off |
| **Node-RED Tab** | The Closer — **disabled** (`paused-outbound-tabs.json`) |
| **Skills** | Do not send drip SMS or WhatsApp by re-enabling this tab |
| **Goal** | Staff review stays in Super CRM |
| **Data Flow** | Tab is off. Nodes still call GAS `runTheCloser` / drip only if someone enables the tab |
| **Status** | ⏸ **Paused** |

### 6. ⚖️ The Court Clerk — Calendar Management
| Field | Value |
|---|---|
| **Role** | Relay only. Clerk-of-court case tracking is specced in `shamrock-leads` (PR #368) |
| **Channels** | Leads automation HTTP, then Slack. Not a Twilio reminder tab |
| **Node-RED Tab** | The Court Clerk is **disabled**. Enabled relay: Court Email & Reports |
| **Skills** | Do not scrape a court calendar or send reminder SMS from the disabled tab |
| **Goal** | Case state stays in Super CRM |
| **Data Flow** | `15-min inject → POST {LEADS_PUBLIC_URL}/api/automation/court-email-scan → Slack`. Monday bond reports and the daily discharge report use the same leads automation API |
| **Dashboard** | Court widgets on the dashboard are displays, not the case record |
| **Status** | ⏸ **Court Clerk tab paused.** Court Email & Reports tab is enabled as a relay |

### 7. 🏹 The Bounty Hunter — High-Value Lead Tracker
| Field | Value |
|---|---|
| **Role** | Identify and prioritize high-value unposted bonds |
| **Channels** | Dashboard, Slack |
| **Node-RED Tab** | The Bounty Hunter, Shamrock Automations (Bounty Board) |
| **Skills** | Filter bonds >$2,500, rank by amount, alert on premium targets |
| **Goal** | Never miss a big fish |
| **Data Flow** | `Hourly Cron → Fetch Unposted → Filter >$2.5K → Bounty Board + Slack` |
| **Status** | Tab enabled |

### 8. 🐕 The Watchdog — System Health Monitor
| Field | Value |
|---|---|
| **Role** | Infrastructure Monitoring |
| **Channels** | Slack #alerts |
| **Node-RED Tab** | Watchdog |
| **Skills** | API health checks, GAS bridge status, error rate monitoring |
| **Goal** | Immediate alert on any system failure |
| **Data Flow** | `5-min Cron → Check All Endpoints → Alert on Failure` |
| **Status** | Tab enabled |

### 9. 🕵️ The Scout — New Arrest Detection
| Field | Value |
|---|---|
| **Role** | Morning relay of an expansion-county request. Not the scraper |
| **Channels** | GAS action `scrapeExpansionCounties`, then Slack |
| **Node-RED Tab** | The Scout (tab enabled) |
| **Skills** | Forward the county list already in the node. Do not invent arrests when the body is empty or not JSON |
| **Goal** | Fail closed. Blocked counties stay off until `shamrock-leads` proves the source |
| **Data Flow** | `5:00 AM → Build Target List → GAS scrapeExpansionCounties → Parse Results (drops the message when totalNewArrests is 0) → Slack` |
| **Status** | 🟡 **Tab enabled, not a scraper.** Jail truth stays in `shamrock-leads` |

---

## Agent Communication Channels

```
                    ┌─────────────────┐
                    │   Dashboard     │ ◀── Staff interact here
                    │  (ui-forms)     │
                    └────────┬────────┘
                             │
    ┌──────────┬─────────────┼──────────────┬───────────┐
    ▼          ▼             ▼              ▼           ▼
┌────────┐ ┌────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│Telegram│ │WhatsApp│ │  Twilio  │ │ElevenLabs│ │  Slack   │
│  Bot   │ │  API   │ │   SMS    │ │  Voice   │ │  Alerts  │
└────────┘ └────────┘ └──────────┘ └──────────┘ └──────────┘
    │          │             │              │           │
    └──────────┴─────────────┴──────────────┴───────────┘
                             │
                    ┌────────▼────────┐
                    │   Defendants    │
                    │  & Indemnitors  │
                    └─────────────────┘
```

---

## Performance Metrics to Track

| Agent | KPI | Target |
|---|---|---|
| Concierge | FAQ Containment Rate | >70% |
| Clerk | Data Entry Accuracy | >99% |
| Analyst | Risk Score Correlation | >0.7 |
| Investigator | Background Check Speed | <30 seconds |
| Closer | Lead Conversion Rate | >15% |
| Court Clerk | Reminder Delivery Rate | 100% |
| Bounty Hunter | High-Value Capture Rate | >50% |
| Watchdog | Uptime Detection | <5 min to alert |
| Scout | New County Coverage | +2/month |
