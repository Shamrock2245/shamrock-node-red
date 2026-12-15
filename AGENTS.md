# Shamrock Node-RED — Agent Instructions

> **Last Updated:** 2026-12-15 · **Authoritative runtime truth:** [`STATUS.md`](./STATUS.md) · **Full Agent Guide:** [`.agents/AGENTS.md`](./.agents/AGENTS.md)

@.agents/AGENTS.md

## Critical Rules Summary
1. **Orchestration only.** Node-RED routes schedules, health probes, and approved relay events. `Shamrock2245/shamrock-leads` is the Super CRM and the system of record for leads, cases, and paperwork. This repo does not own that truth, and it does not own county scraping (`swfl-arrest-scrapers` is archived). Do not re-enable the disabled `Run All Scrapers` exec or the disabled Scraper Control tab. Scrapers fail closed: no guessed or invented booking rows, and a blocked source stays off until `shamrock-leads` has proven that source contract.
2. **DocuSeal boundary.** SignNow is retired. Only staff inside Super CRM (`shamrock-leads`) issue DocuSeal packets. Never add packet-creation or signing-link-dispatch nodes to `flows.json`. There is no SignNow Tracker tab and no `/signnow-event` or `/intake-pipeline` endpoint in the current flow file.
3. **Clerk-of-court cases.** Case tracking is specced in `shamrock-leads` (PR #368). The Court Clerk tab is disabled (`scripts/paused-outbound-tabs.json`). The enabled Court Email & Reports tab only relays leads automation (`/api/automation/court-email-scan`, bond report, discharge report). It is not the case system of record.
4. **Clipboard doctrine.** Wix and Telegram only collect and display data. Inbound webhooks in this repo (`/wix-intake`, `/intake-start`, `/intake-complete`, `/telegram`, `/webhook/telegram-*`) are relays. Do not put business logic or secrets on those clients. Logic stays server-side in `shamrock-leads`.
5. **Fail-closed auth and secrets.** Never hardcode a GAS `/exec` URL or `GAS_API_KEY` into `flows.json`. Use `GAS_WEBHOOK_URL`, `GAS_API_KEY`, and `LEADS_PUBLIC_URL`. GAS drops HTTP headers, so send `apiKey` in the JSON body or as a query param. The factory version to keep stable is `@518` / `V518`. Do not mint a new `/exec` URL. When `WEBHOOK_HMAC_SECRET` is unset, `settings.js` allows non-provider webhooks through; do not treat that as an authentication design.
6. **Human-gated client outreach.** Do not bypass staff review for unapproved SMS, WhatsApp, or iMessage. Leave the paused outbound tabs disabled: The Closer, The Court Clerk, GAS Scheduler, No-Show Escalation, Weather Posting, Risk Mitigation Loop, plus WhatsApp Campaigns, Review Harvester, and Scraper Control.
7. **Canonical brand contacts.** `(239) 332-2245` (main), `(727) 295-2245` (Spanish), `(239) 955-0178` (text), `admin@shamrockbailbonds.biz`, `1528 Broadway, Fort Myers, FL 33901`.
