# Shamrock Node-RED — Agent Instructions

> **Last Updated:** 2026-12-10 · **Authoritative runtime truth:** [`STATUS.md`](./STATUS.md) · **Full Agent Guide:** [`.agents/AGENTS.md`](./.agents/AGENTS.md)

@.agents/AGENTS.md

## Critical Rules Summary
1. **Orchestration Only:** Node-RED routes schedules, health probes, and approved relay events between `shamrock-leads`, GAS (`@518` / `V518`), Slack, Twilio, and BlueBubbles. It never owns primary CRM truth or county scraping (`shamrock-leads` owns both; `swfl-arrest-scrapers` is archived).
2. **DocuSeal Boundary:** SignNow is retired. Only staff inside Super CRM (`shamrock-leads`) issue DocuSeal packets; never add direct packet-creation or signing-link-dispatch nodes to `flows.json`.
3. **Fail-Closed Auth & Secrets:** Never hardcode GAS `/exec` URLs or `GAS_API_KEY` into `flows.json`; use environment variables (`GAS_WEBHOOK_URL`, `GAS_API_KEY`, `LEADS_PUBLIC_URL`) and pass `apiKey` in JSON body / query params.
4. **Human-Gated Client Outreach:** Never bypass staff review gates for unapproved SMS/WhatsApp/iMessage blasts.
5. **Canonical Brand Contacts:** `(239) 332-2245` (main), `(727) 295-2245` (Spanish), `(239) 955-0178` (text), `admin@shamrockbailbonds.biz`, `1528 Broadway, Fort Myers, FL 33901`.
