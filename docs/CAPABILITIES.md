# ⚡ CAPABILITIES.md — What the Node-RED System Can Do

> **Feature notes below. Enablement is [`STATUS.md`](../STATUS.md), checked 2026-12-15.**  
> A row that says Live for a disabled tab is wrong. Those rows are corrected here. Rows left as Live were not re-proven in production; the tab or endpoint they name still exists.

---

## 🔍 Lead Generation & Intake

| Capability | Implementation | Status |
|---|---|---|
| Jail roster scraping | Disabled `Run All Scrapers` exec and disabled Scraper Control tab. Scraping is `shamrock-leads`, fail closed | ⏸ Not this repo |
| New arrest relay | The Scout tab, 5 AM, GAS `scrapeExpansionCounties`. Does not invent rows | Relay only |
| High-value bond filtering (>$2,500) | Bounty Hunter tab (enabled) | Tab enabled |
| Wix intake form processing | `/wix-intake` webhook | ✅ Live |
| Magic link generation for indemnitors | Dashboard form → GAS URL builder → SMS | ✅ Live |
| Telegram bot chat intake | `/webhook/telegram-bot` | ✅ Live |
| WhatsApp inbound message handling | `/whatsapp` webhook | ✅ Live |
| Lead follow-up automation (The Closer) | Closer tab is disabled | ⏸ Off |

## 📋 Case Management

| Capability | Implementation | Status |
|---|---|---|
| Court date monitoring | Court Clerk tab is disabled. Case tracking is `shamrock-leads` PR #368 | ⏸ Off |
| Court reminder SMS from Court Clerk | That tab is disabled. Do not send from it | ⏸ Off |
| Court email and official reports | Court Email & Reports tab → leads `/api/automation/court-email-scan`, bond report, discharge report | Relay |
| Court reminder manual override | Ops Center form → Twilio + WhatsApp | ✅ Live |
| Court documents generation | Dashboard form → GAS webhook | ✅ Live |
| Walk-Out Watch enrollment | Dashboard form → Watch list | ✅ Live |
| Auto Check-In install/run | Dashboard buttons → GAS (weekly Monday 10 AM) | ✅ Live |
| DocuSeal packet issue | Staff only, inside `shamrock-leads`. No tracker tab in this repo | Not Node-RED |
| SignNow events | Retired. No `/signnow-event` endpoint | Retired |

## 🔎 Investigations

| Capability | Implementation | Status |
|---|---|---|
| TLO/CLEAR background checks | Dashboard form → GAS Investigator | ✅ Live |
| IRB relative discovery | IRB Deep Search → Parse → Display (SOC-2 secure) | ✅ Live |
| 5-channel outreach to relatives | IRB → SMS + WhatsApp + Telegram + Email + Voice | ✅ Live |
| Red Flag Ledger display | Dashboard template (red alert theme) | ✅ Live |

## 📊 Risk & Underwriting

| Capability | Implementation | Status |
|---|---|---|
| Flight risk scoring (0-100) | Indemnitor Scoring Matrix → Calculate | ✅ Live |
| Charge severity analysis | Within flight risk calc | ✅ Live |
| FTA probability estimation | Within flight risk calc | ✅ Live |
| Global forfeiture alarm | Dashboard text widget | ✅ Live |

## 💰 Revenue & Payments

| Capability | Implementation | Status |
|---|---|---|
| Revenue snapshot (daily) | Revenue Snapshot tab, 6 PM cron | ✅ Live |
| Payment reminder automation | Payment Reminders tab, 9 AM cron | ✅ Live |
| Payment reconciliation install/run | Dashboard buttons → GAS (3-day/1-day/due-day reminders) | ✅ Live |
| Overdue payment notices | GAS → SMS + WhatsApp (grace: 3 days, collections: 30 days) | ✅ Live |
| Send to Collections warning | Ops Center form → stern SMS | ✅ Live |
| Commission report generation (1099) | Dashboard button → GAS (sub-agent breakdown, $600 threshold) | ✅ Live |
| Liability report generation | Dashboard button → GAS (grouped by county, active + forfeited) | ✅ Live |
| Void/Discharge reconciliation | Dashboard button → GAS (30-day lookback, mismatch flagging) | ✅ Live |
| Live funnel drop-off visualization | Dashboard chart | ✅ Live |

## 📱 Communications (5-Channel Hub)

| Capability | Implementation | Status |
|---|---|---|
| Slack alert routing (Block Kit) | All tabs → Slack API | ✅ Live |
| SMS dispatch (Twilio) | Multiple tabs + IRB outreach | ✅ Live |
| WhatsApp dispatch (Twilio) | IRB outreach + Payment reminders | ✅ Live |
| WhatsApp drip campaigns | WhatsApp Campaigns tab | ⏸ Awaiting 10DLC |
| Telegram bot conversations | Digital Workforce tab + IRB outreach | ✅ Live |
| Email dispatch (GAS bridge) | IRB outreach + onboarding | ✅ Live |
| ElevenLabs AI voice calls (Shannon) | IRB outreach, Dashboard dialer | ✅ Live |
| Morning briefing (Slack) | Morning Briefing tab, 7 AM cron | ✅ Live |

## 🛡 Operations & DevOps

| Capability | Implementation | Status |
|---|---|---|
| System health monitoring (5-min) | Watchdog tab (ngrok + GAS + Wix) | ✅ Live |
| AI Auto-Pilot toggle | Command & Control switch → global + Slack | ✅ Live |
| PANIC BUTTON (emergency shutdown) | Command & Control button → global + Slack | ✅ Live |
| Scraper health matrix | Dashboard table (auto-refresh 120s) | ✅ Live |
| Hydration logs feed | Dashboard template (cyan theme) | ✅ Live |
| Error alerting to Slack | Catch nodes + error functions | ✅ Live |
| No-show escalation | No-Show Escalation tab | ⏸ Off |
| Staff performance reports | Staff Performance tab, Fri 5 PM cron | ✅ Live |
| Data hydration logs | Dashboard template (cyan dev-ops theme) | ✅ Live |

## 📣 Marketing & Social

| Capability | Implementation | Status |
|---|---|---|
| Automated social media posting (3x/day) | Social Auto-Pilot tab | ✅ Live |
| Weather-based social content | Weather Posting tab | ⏸ Off |
| Google review solicitation | Review Harvester tab | ⏸ Off |

---

## Dashboard pages

Names and paths from `ui-page` nodes:

| Page | Path |
|---|---|
| Command Center | `/home` |
| Booking Radar | `/radar` |
| Concierge & Inbox | `/concierge` |
| Risk & Underwriting | `/analyst` |
| Revenue & Closing | `/revenue` |
| Infrastructure | `/infrastructure` |
| Agency Mgmt | `/management` |
| Reporting Ops | `/operations` |
| Ops Tools | `/ops-center` |
| Scraper Control | `/scraper-control` |
| Automation Builder | `/workflows` |
| Errors | `/errors` |

---

## Summary

Live counts are in [`STATUS.md`](../STATUS.md): 36 tabs (27 enabled), 1167 nodes, 15 `http in` endpoints, 12 dashboard pages, 35 groups. Nine tabs are disabled, not one.
