# 🔒 SECURITY.md — PII Handling, Secrets & Compliance

> **This system handles sensitive personal information. Follow these rules without exception.**

---

## Data Classification

### 🔴 Highly Sensitive (PII / Financial)
Data that could identify individuals or expose financial information:

| Data Type | Where It Flows | Storage |
|---|---|---|
| Defendant names and case facts | Wix/Telegram collect → Node-RED relays → `shamrock-leads` | Super CRM. Not SignNow |
| Social Security Numbers (last 4) | Dashboard form → leads / GAS | Not stored as Node-RED truth |
| Dates of birth | Dashboard form → GAS | GAS only |
| Home addresses | Wix intake → GAS | GAS Sheets |
| Phone numbers | Wix, Twilio, forms → GAS | GAS Sheets, Twilio logs |
| Bond amounts | Scrapers, Wix → GAS | GAS Sheets |
| Criminal charges | Scrapers → GAS | GAS Sheets |
| Payment card data | SwipeSimple (external) | **Never touches Node-RED** |
| Mugshots / booking photos | Scraper downloads | GAS Drive |

### 🟡 Internal Sensitive
| Data Type | Where It Flows |
|---|---|
| API keys and tokens | `flows_cred.json`, `settings.js` |
| GAS webhook URLs | Function nodes (should migrate to env vars) |
| Slack channel IDs | Function nodes |
| Agent commission data | GAS → Dashboard |

### 🟢 Non-Sensitive
| Data Type | Where It Flows |
|---|---|
| County names, court locations | Everywhere |
| System status messages | Dashboard, Slack |
| Social media post content | Social Auto-Pilot |

---

## Secrets Management

### Current State

| Secret | Location | Status |
|---|---|---|
| Slack Bot Token | `flows_cred.json` (encrypted) | ✅ Secure |
| Twilio SID/Auth | `flows_cred.json` (encrypted) | ✅ Secure |
| Telegram Bot Token | `flows_cred.json` (encrypted) | ✅ Secure |
| ElevenLabs API Key | `flows_cred.json` (encrypted) | ✅ Secure |
| SignNow API key | Retired. Leave unset | Do not configure |
| GAS webhook | `GAS_WEBHOOK_URL` env. `flows.json` must not contain a hardcoded `/exec` URL | ✅ Required |
| GAS_API_KEY | `.env`. Sent in JSON body or query because GAS drops headers | ✅ Required |
| Node-RED admin password | `settings.js` `adminAuth` | ⚠️ Not configured |

### Rules

1. **NEVER** commit `flows_cred.json` with real credentials to Git
2. **NEVER** put API keys, tokens, or passwords in function node code
3. **ALWAYS** use environment variables or credential nodes for secrets
4. **ALWAYS** add `flows_cred.json` to `.gitignore`
5. **ROTATE** credentials quarterly (see [RUNBOOKS.md](RUNBOOKS.md) RB-010)

### Migrating Hardcoded URLs to Env Vars

```javascript
// BAD — a literal GAS /exec URL inside a function node
// GOOD — from the environment
msg.url = env.get("GAS_WEBHOOK_URL");
```

### GAS Web App URL stability

GAS web apps **do not read HTTP headers**. Node-RED must send `apiKey` in the JSON body (and may also append `?apiKey=` on GET). `X-API-Key` alone is not enough.

Keep `GAS_WEBHOOK_URL` (and any `GAS_*_URL`) pointing at the **same** portal factory `/exec` path.
Re-deploy GAS with `clasp deploy -i <EXISTING_ID>` — do **not** mint a new Web App URL for routine fixes.
If a URL change is unavoidable: **notify the human** so they update **Wix Secrets Manager** (and this env).
Policy: `shamrock-leads/docs/policies/gas-url-policy.md`.

---

## Webhook Security

There are 15 `http in` nodes, not 14. Authentication is `httpNodeMiddleware` in `node_red_data/settings.js`, described in [`APIS.md`](APIS.md). It is a shared-secret compare against `WEBHOOK_HMAC_SECRET` (`x-webhook-secret` or `x-api-key`). Listed provider paths skip it. If the secret is unset, the other paths are allowed through. Do not add a second HMAC snippet that reads `WEBHOOK_SECRET` or `x-signature`; that is not what the server runs.

### IP Allowlisting (Alternative)

For known services, restrict by IP:
| Service | IP Ranges |
|---|---|
| Twilio | [Twilio IP Ranges](https://www.twilio.com/docs/sip-trunking/ip-addresses) |
| Telegram | 149.154.160.0/20, 91.108.4.0/22 |

---

## Node-RED Editor Access

`node_red_data/settings.js` sets `adminAuth` (credentials). Usernames come from `NR_ADMIN_USER` and `NR_VIEWER_USER`. Password hashes come from `NR_ADMIN_HASH` and `NR_VIEWER_HASH`. Set those in the environment before production use. Do not copy a hash into docs or into `flows.json`.

Generate a password hash on the server, then store only the hash in `NR_ADMIN_HASH`:

```bash
node -e "require('bcryptjs').hash('YOUR_PASSWORD', 8).then(h => console.log(h))"
```

---

## Compliance Requirements

### 10DLC (SMS Compliance)
- All outbound SMS through Twilio must be 10DLC registered
- No URL shorteners (carriers block them)
- Include opt-out language: "Reply STOP to unsubscribe"
- Maintain consent records for all recipients

### TCPA (Telephone Consumer Protection Act)
- Must have prior express consent before automated calls/texts
- Maintain a Do Not Call list
- Respect quiet hours (before 8 AM / after 9 PM local time)
- ElevenLabs voice calls must identify as automated

### State Bail Bond Regulations
- Document retention requirements vary by state
- Florida: 5-year minimum document retention
- Signed paperwork is stored by `shamrock-leads` / DocuSeal and Drive. SignNow is retired.

### Data Breach Response
1. **Detect**: Watchdog alerts on unauthorized access patterns
2. **Contain**: Hit PANIC BUTTON to stop all outbound communications
3. **Assess**: Determine what data was accessed
4. **Notify**: State regulatory body within 30 days (Florida: 30 days)
5. **Remediate**: Rotate all credentials, review access logs

---

## .gitignore Requirements

Ensure these are NEVER committed:
```
# Credentials
flows_cred.json
*_cred.json

# Environment files
.env
.env.*

# Node-RED context data (may contain PII)
node_red_data/context/

# Local settings with secrets
node_red_data/settings.js

# OS files
.DS_Store
```

---

## Audit Trail

Currently, there is no centralized audit trail for dashboard actions.

### Recommended: Action Logger
Add a global catch/status node that logs every dashboard form submission to:
1. A Google Sheet (via GAS)
2. A Slack #audit channel
3. Local file (as backup)

Format:
```json
{
    "timestamp": "2026-03-10T19:35:00Z",
    "user": "dashboard",
    "action": "Run Background Check",
    "target": "John Doe",
    "result": "success",
    "ip": "192.168.1.x"
}
```
