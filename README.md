# Production n8n v3 Workflow Templates (Sanitized Showcase)

![n8n v3.4.4](https://img.shields.io/badge/n8n-v3.4.4_pinned-EA4B71?style=flat-square)
![Task Runners v3.4.4](https://img.shields.io/badge/runners-v3.4.4_external-1F6FEB?style=flat-square)
![Zero PII](https://img.shields.io/badge/sanitized-zero_PII_%7C_empty_pinData-2EA043?style=flat-square)
![Modern v3 Nodes](https://img.shields.io/badge/nodes-modern_v3_only-6E40C9?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

Four sanitized, import-ready **n8n v3** reference workflows built by **Enes Demirtas (Zenith Lab, Turkey — `UTC+3`)**. Every template uses current v3 node versions, native n8n Credentials (`N8N_BLOCK_ENV_ACCESS_IN_NODE=true`), idempotent upserts, and a reusable global `Error Trigger` handler with secret redaction.

---

## Included Workflows

| # | File | Workflow Name | Total Nodes | Executable | Sticky Notes | Disabled Optional Nodes | Primary Patterns |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **00** | `workflows/00-global-error-handler-v3.json` | `[SYS] Global Error Handler & DLQ — v3.0` | **7** | `5` | `2` | `2` (SMTP Email, DLQ Sheet) | `Error Trigger`, regex token redaction, severity routing |
| **01** | `workflows/01-public-maps-to-sheets-v3.json` | `[DATA] Public Maps Directory to Google Sheets (Idempotent) — v3.0` | **13** | `10` | `3` | `1` (Weekly Schedule Trigger) | SerpApi pagination, `maxPages` cap, `Wait` pacing, `place_id` upsert |
| **02** | `workflows/02-ai-lead-triage-crm-v3.json` | `[LEADS] Webhook AI Lead Triage & CRM Upsert — v3.0` | **21** | `17` | `4` | `0` | Fast `200 OK` ACK, OpenAI `gpt-4o-mini` strict `json_schema`, `$runIndex` backoff, EU AI Act Art. 50 tag |
| **03** | `workflows/03-zapier-migration-order-sync-v3.json` | `[MIGRATION] Order Sync w/ Shadow Parallel Mode — v3.0` | **25** | `21` | `4` | `0` | `shadow` / `live` cutover switch, FNV-1a parity checksum, `Idempotency-Key` header, `4xx` fail-fast |

---

## Architecture Overviews

### `00` — Global Error Handler & DLQ (`7` nodes: `5` executable + `2` sticky notes)

```text
[Error Trigger] --> [Code: Format & Redact Error]
                      |--> [Slack: Send Ops Alert]          (enabled, retry 3x / 3s)
                      |--> [Email: Fallback Ops Alert]      (disabled by default, retry 3x / 3s)
                      +--> [Google Sheets: Append DLQ Row]  (disabled by default, tab: error_dlq)
```

- Scrubs inline secrets (`api_key`, `token`, `secret`, `password`) and `Bearer` headers before alerting (`1000`-char cap).
- Classifies severity into `AUTH_ACTION_REQUIRED` (`401`/`403`/`invalid_grant`/`unauthorized`), `RATE_LIMIT` (`429`/`rate limit`), or `ERROR`.
- Configured with `saveDataErrorExecution: "all"` and `saveDataSuccessExecution: "none"` to keep execution logs lean.

### `01` — Public Maps Directory → Google Sheets (`13` nodes: `10` executable + `3` sticky notes)

```text
[Manual Trigger] / [Schedule Trigger (weekly, disabled)]
   --> [Set: Search Config (maxPages=5, minRating=4.5, paceDelaySeconds=2)]
   --> [HTTP: Fetch SerpApi Maps Page (httpQueryAuth, retry 3x / 5s)]
         |-- Path A --> [Code: Extract, Filter & Dedupe] --> [Google Sheets: Upsert by place_id]
         +-- Path B --> [Set: Next Page State] --> [If: hasNext AND page < maxPages?]
                                                     |-- True  --> [Wait: Rate-Limit Pace] --> (loop)
                                                     +-- False --> [NoOp: Pagination Complete]
```

- Collects **logged-out public business listing fields only** (9 columns). Excludes personal emails, private profiles, and outbound messaging/SMS steps.
- Two-layer deduplication: in-memory `place_id` tracking per execution (using `localSeen` `Set` + `$getWorkflowStaticData('node')` reset per `$execution?.id`) plus Google Sheets `appendOrUpdate` matching `place_id` (falls back to `data_id`).

### `02` — Webhook AI Lead Triage & CRM Upsert (`21` nodes: `17` executable + `4` sticky notes)

![Webhook AI Lead Triage Architecture](docs/images/gig2-slide2-ai-triage-architecture.png)

```text
[Webhook: Inbound Lead (POST, Header Auth)]  OR  [Manual Trigger] --> [Set: Synthetic Lead Fixture]
   --> [Code: Validate & Build Idempotency Key (FNV-1a hex)]
   --> [If: Valid Lead Payload?]
         |-- False --> [Respond: 400 Bad Request]
         +-- True  --> [If: Triggered via Webhook?] --> [Respond: 200 OK (Fast ACK)]
                          --> [HTTP: Classify Lead (OpenAI gpt-4o-mini, strict json_schema, max_tokens=250)]
                          --> [Code: Validate Status & Parse AI JSON (+ EU AI Act Art. 50 prefix)]
                          --> [If: Retryable 5xx / 429? (attempt < 3)]
                                |-- True  --> [Wait: Exponential Backoff] --> (loop)
                                +-- False --> [Code: Throw on Exhausted Retries]
                                                 --> [Google Sheets: Upsert Lead (Idempotent)]
                                                 --> [If: Hot Lead (Score >= 80)?]
                                                       |-- True  --> [Slack: Alert #sales-hot-leads]
                                                       +-- False --> [NoOp: Stored (Non-Hot Lead)]
```

- Responds `200 OK` (or `400` on bad payload) **before** calling OpenAI to prevent form-provider timeout retries.
- Fails fast on non-429 `4xx` responses; retries `0`, `429`, and `5xx` up to 3 total attempts using `$runIndex + 1`, honoring numeric `Retry-After` (clamped `2–30s`) or exponential waits (`4s`, `8s`).
- Fallback sets `triage_status = 'NEEDS_REVIEW'` (`tier: 'warm'`, `score: 50`) if JSON parsing ever fails.
- Automatically prepends an **EU AI Act Article 50** transparency notice to `suggested_reply_en` for `EU`/`EEA` inquiries (or when `eu_ai_notice_enabled: true`). Drafts stay in Google Sheets for human review.

### `03` — Zapier/Make → n8n v3 Order Sync w/ Shadow Parallel Mode (`25` nodes: `21` executable + `4` sticky notes)

![Shadow Parallel Cutover Architecture](docs/images/gig1-slide2-shadow-architecture.png)

```text
[Webhook: Order Paid (POST, Header Auth)]  OR  [Manual Trigger] --> [Set: Synthetic Order Fixture]
   --> [Set: Cutover Config (cutoverMode = "shadow" | "live", highValueThreshold = 500)]
   --> [Code: Normalize Order & Parity Checksum (FNV-1a hex, ISO-8601 UTC, integer cents)]
   --> [If: Valid Order Payload?]
         |-- False --> [Respond: 400 Invalid Order]
         +-- True  --> [If: Triggered via Webhook?] --> [Respond: 200 OK (Queued)]
                          --> [If: Live Cutover Mode?]
                                |-- False ("shadow" — default for 48–72h QA)
                                |     --> [Google Sheets: Log Shadow Diff Row (shadow_diff_log)]
                                |     --> [Slack: Post #migration-diff Summary]
                                +-- True  ("live" — after 100% checksum match & Zapier OFF)
                                      --> [Google Sheets: Upsert Orders Master (orders_master)]
                                      --> [HTTP: Upsert External CRM Order (Idempotency-Key)]
                                      --> [Code: Check CRM Status (4xx Fail Fast)]
                                      --> [If: Retryable 5xx / 429? (attempt < 3)]
                                            |-- True  --> [Wait: Rate-Limit Backoff] --> (loop)
                                            +-- False --> [Code: Throw on Exhausted Retries]
                                                             --> [If: High-Value Order?]
                                                                   |-- True  --> [Slack: Alert #ops-vip-orders]
                                                                   +-- False --> [NoOp: Standard Order Synced]
```

- Pure-JS dual-seed FNV-1a hex digest (`parity_checksum`) runs cleanly inside sandboxed external task runners without importing Node's `crypto` module.
- Sends `Idempotency-Key: ord_<order_id>_<financial_status>` to downstream CRM endpoints.
- Non-critical Slack notifications set `onError: "continueRegularOutput"` so messaging blips never abort order logging.

---

## Quick 3-Minute Import & Dry Run

1. **Import & activate the error handler first:**
   - Upload `workflows/00-global-error-handler-v3.json` in your n8n UI.
   - Connect a **Slack OAuth2** credential (or enable the optional SMTP Email / `error_dlq` Google Sheets nodes), replace `REPLACE_WITH_SLACK_CHANNEL_ID`, and click **Publish / Active**.
2. **Prepare matching Google Sheets tab headers** (exact names below):
   - `error_dlq` *(10 cols, optional)*: `timestamp_utc | severity | workflow_name | workflow_id | execution_id | last_node_executed | error_name | error_message | execution_url | dlq_status`
   - Maps sheet tab *(9 cols, `01`)*: `place_id | title | category | rating | reviews | website | address | phone_public | scraped_at`
   - `leads_triage` *(14 cols, `02`)*: `idempotency_key | received_at_utc | source | full_name | email | company | region | ai_tier | ai_score | ai_intent | ai_summary | suggested_reply_en | triage_status | triaged_at_utc`
   - `shadow_diff_log` *(11 cols, `03`)*: `idempotency_key | order_id | parity_checksum | financial_status | currency | total_amount | item_count | sku_summary | order_created_utc | processed_at_utc | zapier_parity_status`
   - `orders_master` *(11 cols, `03`)*: `idempotency_key | order_id | financial_status | customer_name | customer_email | currency | total_amount | item_count | sku_summary | order_created_utc | processed_at_utc`
3. **Import your target workflow (`01`, `02`, or `03`):**
   - Set **Workflow Settings → Error Workflow** to `[SYS] Global Error Handler & DLQ — v3.0`.
   - Attach native n8n **Credentials** inside the UI (never embed secrets directly in JSON).
   - Replace every `REPLACE_WITH_*` sheet, channel, and host placeholder.
   - Run the built-in **Manual Trigger** twice to verify idempotent upserts before activating production `/webhook/...` URLs (never point live apps at `/webhook-test/...`).

---

## Pinned n8n v3 Docker Compatibility Note

These templates target **n8n Cloud** or self-hosted **Docker** with identically pinned image tags (never use `:latest`, `:stable`, or auto-updating Watchtower in production, since v3 enables irreversible encryption key rotation by default):

- `docker.io/n8nio/n8n:3.4.4`
- `docker.io/n8nio/runners:3.4.4` *(matching tag required; `N8N_RUNNERS_MODE=external`, task broker port `5679` exposed only on internal Docker bridge network — never published to host)*
- `docker.io/library/postgres:16`
- `docker.io/library/caddy:2` *(reverse proxy for port `5678` w/ automatic HTTPS)*
- Required v3 baseline flags: `N8N_BLOCK_ENV_ACCESS_IN_NODE=true`, `N8N_DEFAULT_BINARY_DATA_MODE=filesystem`, `EXECUTIONS_DATA_PRUNE=true`.
- **Legacy v1 users (EOL January 31, 2027):** Do not upgrade directly from `v1` to `v3`. Take a full `pg_dump` + offline `N8N_ENCRYPTION_KEY` backup, upgrade through `2.50.7` in Docker, resolve every item in **Settings → Migration Report**, take a second backup, then upgrade to `3.4.4`.

### Modern Node Audit (Removed Legacy Nodes Absent)

None of the workflows contain removed `Function`, `Function Item`, `Item Lists`, `Cron`, or `Interval` nodes. Verified node types across the repository:
`code` v2, `emailSend` v2.1, `errorTrigger` v1, `googleSheets` v4.5, `httpRequest` v4.2, `if` v2.2, `manualTrigger` v1, `noOp` v1, `respondToWebhook` v1.1, `scheduleTrigger` v1.2, `set` v3.4, `slack` v2.2, `stickyNote` v1, `wait` v1.1, `webhook` v2.

---

## Zero-PII & Sanitization Verification

| File | `active` | `pinData` Keys | Unique `REPLACE_WITH_*` Placeholders | Fixture Addresses |
| :--- | :---: | :---: | :---: | :--- |
| `00-global-error-handler-v3.json` | `false` | `0` (`{}`) | `5` | `alerts@example-client.com`, `ops@example-client.com` *(disabled node)* |
| `01-public-maps-to-sheets-v3.json` | `false` | `0` (`{}`) | `5` | None (NYC sample coordinates `@40.7128,-74.0060,13z`) |
| `02-ai-lead-triage-crm-v3.json` | `false` | `0` (`{}`) | `7` | `alex.sample@example.com` *(synthetic)* |
| `03-zapier-migration-order-sync-v3.json` | `false` | `0` (`{}`) | `10` | `buyer.demo@example.com` *(synthetic)* |

---

## Async Services & Contact

Built by **Enes Demirtas** (**Zenith Lab**, Turkey, `UTC+3`).

> **Working style:** I work strictly **in writing (async, translation-assisted English; Basic spoken English)**. I do not take live voice or video calls. Everything is documented with annotated screenshots, written runbooks, and optional silent captioned screen recordings, deployed directly inside your own n8n Cloud or Docker VPS.

- **Zapier / Make → n8n v3 Migration (`$150 / $450 / $1,200`):** [Order or message on Fiverr](https://www.fiverr.com/tghyffa/migrate-your-zapier-or-make-workflows-to-n8n-v3-cleanly)
- **Custom n8n v3 AI & API Workflows (`$150 / $450 / $1,200`):** [Order or message on Fiverr](https://www.fiverr.com/tghyffa/build-custom-n8n-v3-ai-workflows-and-api-integrations) *(short link: `https://www.fiverr.com/s/9dN4VVE`)*
- **Direct B2B billing (off-platform):** Handled via **Upwork Direct Contracts** (5% fee) or **Ruul.io** (5% B2B invoicing) on fixed-price milestones (`2` revisions + `14-day` bug-fix warranty).

## License

MIT — feel free to import, adapt, and run these templates on your own n8n instance.
