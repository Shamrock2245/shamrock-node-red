# 🌐 APIS.md — HTTP Endpoints & Webhooks

> **Inbound routes below match `http in` nodes in `node_red_data/flows.json` on 2026-12-15.**  
> There is no `/signnow-event` and no `/intake-pipeline`.

---

## Inbound Webhooks (Node-RED Receives)

| Method | Endpoint | Tab | Purpose |
|---|---|---|---|
| POST | `/wix-intake` | Shamrock Automations | Wix intake relay. Wix only collects and displays |
| POST | `/api/scraper/webhook` | Shamrock Automations | Scraper callback relay. Do not invent rows |
| POST | `/intake-start` | The Digital Workforce (Advanced) | Intake started |
| POST | `/intake-complete` | The Digital Workforce (Advanced) | Intake completed. Does not create a signing packet |
| POST | `/whatsapp` | The Digital Workforce (Advanced) | Inbound WhatsApp |
| POST | `/telegram` | The Digital Workforce (Advanced) | Inbound Telegram |
| POST | `/webhook/scout` | The Digital Workforce (Advanced) | Arrest webhook relay |
| POST | `/webhook/telegram-bot` | The Digital Workforce (Advanced) | Telegram bot |
| POST | `/webhook/telegram-conversation` | The Digital Workforce (Advanced) | Telegram conversation |
| POST | `/webhook/elevenlabs-status` | The Digital Workforce (Advanced) | Voice call status |
| POST | `/webhook/telegram-miniapp` | The Digital Workforce (Advanced) | Mini-app payload. Client collects and displays only |
| POST | `/webhook/scraper-results` | The Digital Workforce (Advanced) | Scraper result push. Fail closed |
| POST | `/webhook/bluebubbles` | BlueBubbles iMessage Router | BlueBubbles events |
| POST | `/internal/bb-send` | BlueBubbles iMessage Router | Internal iMessage send |
| POST | `/webhook/speed-to-contact` | Speed-to-Contact (iMessage) | New-arrest contact relay |

### Webhook authentication

`node_red_data/settings.js` `httpNodeMiddleware` runs on every `http in` request.

When `WEBHOOK_HMAC_SECRET` is set, the middleware accepts the request if `x-webhook-secret` or `x-api-key` matches that secret (shared-secret compare, not an HMAC signature). These paths skip the check: `/whatsapp`, `/telegram`, `/webhook/telegram-bot`, `/webhook/telegram-conversation`, `/webhook/telegram-miniapp`, `/webhook/elevenlabs-status`, `/webhook/bluebubbles`.

When `WEBHOOK_HMAC_SECRET` is empty, the middleware logs a warning and allows the other paths through.

---

## Outbound API Calls (Node-RED Sends)

GAS calls use `GAS_WEBHOOK_URL` from the environment (`@518` / `V518`). Do not hardcode an `/exec` URL. Send `apiKey` in the JSON body or query string. If the env var is missing, resolvers skip the call.

Leads calls use `LEADS_PUBLIC_URL` (fallback `DASHBOARD_PUBLIC_URL` / `LEADS_URL`), including:

| Path | Tab |
|---|---|
| `POST /api/automation/court-email-scan` | Court Email & Reports |
| `POST /api/automation/bond-report` | Court Email & Reports |
| `POST /api/automation/discharge-report` | Court Email & Reports |
| `POST /api/automation/lead-qualification` | Morning Prospecting Call List |

Clerk-of-court case state is specced in `shamrock-leads` PR #368. These routes are relays.

DocuSeal packets are not created from Node-RED. SignNow outbound actions are retired.

### Slack API

| Target | URL | Method | Purpose |
|---|---|---|---|
| chat.postMessage | `https://slack.com/api/chat.postMessage` | POST | Slack alerts |

### Twilio API

| Target | URL | Method | Purpose |
|---|---|---|---|
| Messages | `https://api.twilio.com/2010-04-01/Accounts/{SID}/Messages` | POST | SMS. WhatsApp uses the same endpoint with a `whatsapp:` address. Client blasts stay staff-gated |

### ElevenLabs API

Voice calls use the ElevenLabs API from nodes that already exist. Do not add a new client-facing blast.

---

## Dashboard

| URL | Purpose |
|---|---|
| `http://localhost:1880/dashboard` | Dashboard UI (12 pages; paths include `/home`, `/radar`, `/concierge`, `/workflows`) |
| `http://localhost:1880/` | Node-RED editor (`adminAuth` in `settings.js`) |

Editor admin routes such as `/flows` require that login. Do not document them as open.

---

## Rate limits

Twilio, Slack, GAS, ElevenLabs, and Telegram each enforce their own limits. This repo does not record a measured calls-per-day figure. Size new crons against the provider's current quota, not against an old estimate in this file.
