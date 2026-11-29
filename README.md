# n8n-saas-license-seat-utilization-sprawl-auditor

Audits active user logins across HubSpot, Smartlead, Clay, Slack, and Gong against billing seats, flagging inactive licenses (>30 days) for downgrade before auto-renewal.

```text
[Daily 07:00 UTC / Webhook] ──► [Load & Validate Config] ──► [Fetch Seats & Logins Across SaaS Stack]
                                                                               │
                                                                               ▼
[Finalize Sprawl Report] ◄── [Should Post Digest?] ◄── [Prepare Downgrade Review] ◄── [Audit Utilization & >30d Inactive]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

RevOps, Sales Ops, and GTM teams accumulate unused seats across HubSpot, Smartlead, Clay, Slack, and Gong as headcount and workflows shift. Without continuous login auditing tied to renewal dates, companies auto-renew idle seats and overpay every billing cycle.

| Design Area | Problem in Ad-Hoc Seat Audits | How This Workflow Solves It |
| :--- | :--- | :--- |
| **Reliability** | Transient SaaS API rate limits (`429`), `5xx` responses, or network blips can drop seat audits or fail scheduled runs. | Retries transient HTTP `429`, `5xx`, and status `0` responses up to `RETRY_MAX_ATTEMPTS` with exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`). |
| **Idempotency** | Re-running audits over the same seats should produce deterministic downgrade queues without mutating user accounts. | Evaluates seat state and login timestamps deterministically at audit time and routes candidates into a review queue rather than firing destructive seat-removal calls. |
| **Safety Gates** | Blindly deprovisioning seats via automation can break active campaigns, call recordings, or admin access, and premature alerts create noise. | Defaults to `SANDBOX_MODE=true` (webhook requests can only force sandbox ON, never OFF) and keeps seat downgrades human-reviewed via `downgrade_candidates`. |
| **Observability** | Siloed admin consoles hide per-tool seat waste, never-logged-in seats, and upcoming renewal deadlines. | Produces structured `summary`, `platform_breakdown` (with `days_until_renewal`, `renewal_alert_imminent`, and monthly/annual savings), `downgrade_candidates`, and `platform_fetch_errors`. |
| **Schema & Data Integrity** | Login recency and seat counts live in five separate admin panels with inconsistent field names and timestamp formats. | Normalizes HubSpot, Smartlead, Clay, Slack, and Gong user/seat records into a single schema with `days_since_login`, `downgrade_reason`, and per-platform seat cost. |
| **Failure Modes** | One broken tool integration or renewal date miss can blind the team to seat sprawl or lock in auto-renewals. | Isolates per-platform errors in `platform_fetch_errors` so healthy tools still audit cleanly, and flags imminent renewals within `RENEWAL_ALERT_WINDOW_DAYS` (`45` days default). |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### ASCII Execution Flow

```text
Daily 07:00 UTC Seat Sprawl Audit ──┐
                                    ├─► Load & Validate Seat Sprawl Config
On-Demand Seat Sprawl Webhook ──────┘          │
                                               ▼
                       Fetch Seats & Logins Across SaaS Stack
                                               │
                                               ▼
                       Audit Seat Utilization & Flag >30d Inactive
                                               │
                                               ▼
                       Prepare Downgrade Review & Guarded Dispatch
                                               │
                                               ▼
                                 Should Post Sprawl Audit Digest?
                                   ├─► true  ─► Post Slack Sprawl Audit Digest ──────┐
                                   └─► false ─► Skip Slack Digest (Sandbox/Quiet) ───┴─► Finalize Seat Sprawl Audit Report
```

### Mermaid Diagram

```mermaid
flowchart LR
  sch["Daily 07:00 UTC Schedule"] --> cfg["Load and Validate Seat Sprawl Config"]
  wh["On-Demand Sprawl Webhook"] --> cfg
  cfg --> fetch["Fetch Seats and Logins Across SaaS Stack"]
  fetch --> aud["Audit Seat Utilization and Flag Inactive"]
  aud --> prep["Prepare Downgrade Review and Guarded Dispatch"]
  prep --> gate{"Should Post Sprawl Audit Digest?"}
  gate -- "true" --> slk["Post Slack Sprawl Audit Digest"]
  gate -- "false" --> skip["Skip Slack Digest"]
  slk --> fin["Finalize Seat Sprawl Audit Report"]
  skip --> fin
```

### Stage-by-Stage Breakdown

1. **Triggers & Config Validation (`Daily 07:00 UTC Seat Sprawl Audit`, `On-Demand Seat Sprawl Webhook`, `Load & Validate Seat Sprawl Config`):**
   - Runs daily at `07:00 UTC` via `n8n-nodes-base.scheduleTrigger` (`typeVersion: 1.2`) or on demand via `POST /webhook/saas-seat-sprawl-auditor` protected by `headerAuth`.
   - Loads per-platform toggles, API base URLs, monthly seat costs, and renewal dates for `hubspot`, `smartlead`, `clay`, `slack`, and `gong`, sets `INACTIVE_LICENSE_THRESHOLD_DAYS` (`30`) and `RENEWAL_ALERT_WINDOW_DAYS` (`45`), validates live credentials when `SANDBOX_MODE=false` without fixtures, and defaults `SANDBOX_MODE=true`.
2. **Multi-SaaS Seat & Login Extraction (`Fetch Seats & Logins Across SaaS Stack`):**
   - Accepts `fixture_seat_records` when passed in webhook payloads for deterministic sandbox/CI verification.
   - Queries enabled SaaS endpoints (`HubSpot` `/settings/v3/users`, `Smartlead` `/users`, `Clay` `/workspace/members`, `Slack` `/users.list` excluding bots/deleted users, and `Gong` `/v2/users`) using retry and exponential backoff while recording any per-platform errors in `platform_fetch_errors`.
3. **Utilization Audit & Savings Calculation (`Audit Seat Utilization & Flag >30d Inactive`):**
   - Computes `days_since_login` for each seat, flags active licenses with no login (`NO_LOGIN_RECORDED`) or `days_since_login > INACTIVE_LICENSE_THRESHOLD_DAYS` (`INACTIVE_<N>D_GT_<T>D`), calculates `potential_monthly_savings` and `potential_annual_savings` per platform and across the stack, and evaluates `days_until_renewal` against `RENEWAL_ALERT_WINDOW_DAYS`.
4. **Review Dispatch & Guarded Digest (`Prepare Downgrade Review & Guarded Dispatch`, `Should Post Sprawl Audit Digest?`, `Post Slack Sprawl Audit Digest`, `Skip Slack Digest (Sandbox or No Alerts)`, `Finalize Seat Sprawl Audit Report`):**
   - In `SANDBOX_MODE=true`, keeps `dry_run_only: true` and skips outbound review webhooks and Slack messages.
   - In live mode (`SANDBOX_MODE=false`), optionally posts the downgrade review queue to `DOWNGRADE_REVIEW_WEBHOOK_URL` when `downgrade_candidates.length > 0` and sends a Slack summary digest when `SLACK_DIGEST_ENABLED=true` and candidates, imminent renewals, or errors exist.

## Prerequisites & Required Scopes / Credentials

- **n8n Instance:** Self-hosted or cloud n8n with `executionOrder: "v1"` and `$env` access enabled in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must allow `$env`).
- **Webhook Credential:** If using `On-Demand Seat Sprawl Webhook`, configure a `Header Auth` credential in n8n to replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`.
- **SaaS Admin / Read Credentials (Enable Only the Tools You Use):**
  - **HubSpot:** Private App token (`HUBSPOT_ACCESS_TOKEN`) with user/settings read access (`settings.users.read` / user list access).
  - **Smartlead:** API key (`SMARTLEAD_API_KEY`) with workspace user read access.
  - **Clay:** Workspace API token (`CLAY_API_KEY`) with workspace member read access.
  - **Slack:** Bot token (`SLACK_BOT_TOKEN`) with `users:read` and `users:read.email` scopes.
  - **Gong:** API bearer/access key (`GONG_ACCESS_KEY`) with `api:users:read` scope.
- **Downgrade Review & Slack Webhooks (Optional):** HTTPS webhook URL (`DOWNGRADE_REVIEW_WEBHOOK_URL`) for Ops/Finance review queues and Slack incoming webhook (`SLACK_DIGEST_WEBHOOK_URL`) targeting `YOUR_SLACK_CHANNEL_NAME`.

### Pre-Run Checklist

- [ ] Confirm `SANDBOX_MODE=true` and `SLACK_DIGEST_ENABLED=false` for initial validation.
- [ ] Enable only the SaaS platforms (`*_AUDIT_ENABLED=true`) that you actively manage in this audit.
- [ ] Configure accurate monthly seat costs (`*_SEAT_MONTHLY_COST`) and contract renewal dates (`*_RENEWAL_DATE`, `YYYY-MM-DD`).
- [ ] Replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` before calling the webhook trigger.

## Quick Start & Staged Go-Live Steps

### Step 1: Import and Keep Inactive

Save `workflow.json` and import it into n8n via **Import from File**. Keep the workflow **Inactive** (`active: false`) while testing.

### Step 2: Configure Sandbox Environment

Copy `.env.example` into your environment configuration with `SANDBOX_MODE=true`:

```dotenv
SANDBOX_MODE=true
INACTIVE_LICENSE_THRESHOLD_DAYS=30
RENEWAL_ALERT_WINDOW_DAYS=45
BILLING_CURRENCY=USD
HUBSPOT_AUDIT_ENABLED=true
HUBSPOT_ACCESS_TOKEN=YOUR_HUBSPOT_TOKEN
SLACK_DIGEST_ENABLED=false
```

### Step 3: Run a Fixture or Sandbox Audit

Trigger the webhook with synthetic `fixture_seat_records` while forcing `sandbox_mode: true`:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/saas-seat-sprawl-auditor" \
  -H "Content-Type: application/json" \
  -H "X-Custom-Auth: YOUR_WEBHOOK_HEADER_AUTH_TOKEN" \
  -d '{
    "run_id": "zzz_TEST_sprawl_dry_run_01",
    "sandbox_mode": true,
    "fixture_seat_records": [
      {
        "platform": "hubspot",
        "user_email": "zzz_test_idle@example.invalid",
        "user_name": "zzz_TEST_Idle_User",
        "role": "sales_rep",
        "license_active": true,
        "last_active_at": "2026-08-01T10:00:00.000Z"
      }
    ]
  }'
```

Inspect `summary`, `platform_breakdown`, and `downgrade_candidates` at `Finalize Seat Sprawl Audit Report`.

### Step 4: Go Live on Schedule

1. Enable your target SaaS connectors and verify `platform_fetch_errors` is empty.
2. Set `SANDBOX_MODE=false` (and optionally configure `DOWNGRADE_REVIEW_WEBHOOK_URL` and `SLACK_DIGEST_WEBHOOK_URL`).
3. Activate the workflow in n8n to run daily at `07:00 UTC`.

## Configuration / Environment Variables & Parameters

### Global Audit & Billing Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `SANDBOX_MODE` | boolean | `true` | Prevents live external webhook dispatches and Slack digests when `true`. |
| `INACTIVE_LICENSE_THRESHOLD_DAYS` | number (`1-365`) | `30` | Active seats with no login or `days_since_login` greater than this value are flagged for downgrade. |
| `RENEWAL_ALERT_WINDOW_DAYS` | number (`1-365`) | `45` | Days ahead of a platform `renewal_date` to flag `renewal_alert_imminent: true`. |
| `BILLING_CURRENCY` | string | `USD` | Currency code reported in seat cost and savings summaries. |
| `DOWNGRADE_REVIEW_WEBHOOK_URL` | string | optional | Optional `https://` webhook receiving `downgrade_candidates` in live mode. |
| `SLACK_DIGEST_ENABLED` | boolean | `false` | Enables Slack digest posting when `SANDBOX_MODE=false`. |
| `SLACK_DIGEST_WEBHOOK_URL` | string | optional | Slack incoming webhook URL for seat sprawl digests. |
| `RETRY_MAX_ATTEMPTS` | number (`1-8`) | `3` | Retry attempts for HTTP `429`, `5xx`, or status `0` responses. |
| `RETRY_BASE_DELAY_MS` | number (`250-15000`) | `1500` | Base delay in milliseconds for exponential backoff retries (`base * 2^(attempt - 1)`). |

### Per-Platform Settings (`HUBSPOT`, `SMARTLEAD`, `CLAY`, `SLACK`, `GONG`)

| Prefix | Enable Flag (Default) | Credential Env Var | Seat Cost Env Var (Default) | Renewal Date Env Var |
| :--- | :--- | :--- | :--- | :--- |
| `HUBSPOT` | `HUBSPOT_AUDIT_ENABLED` (`true`) | `HUBSPOT_ACCESS_TOKEN` | `HUBSPOT_SEAT_MONTHLY_COST` (`90`) | `HUBSPOT_RENEWAL_DATE` |
| `SMARTLEAD` | `SMARTLEAD_AUDIT_ENABLED` (`false`) | `SMARTLEAD_API_KEY` | `SMARTLEAD_SEAT_MONTHLY_COST` (`94`) | `SMARTLEAD_RENEWAL_DATE` |
| `CLAY` | `CLAY_AUDIT_ENABLED` (`false`) | `CLAY_API_KEY` | `CLAY_SEAT_MONTHLY_COST` (`149`) | `CLAY_RENEWAL_DATE` |
| `SLACK` | `SLACK_AUDIT_ENABLED` (`false`) | `SLACK_BOT_TOKEN` | `SLACK_SEAT_MONTHLY_COST` (`15`) | `SLACK_RENEWAL_DATE` |
| `GONG` | `GONG_AUDIT_ENABLED` (`false`) | `GONG_ACCESS_KEY` | `GONG_SEAT_MONTHLY_COST` (`130`) | `GONG_RENEWAL_DATE` |

## Data / Payload / Field / Assertion Reference

### Downgrade Candidate Object Schema

```json
{
  "platform": "hubspot",
  "user_email": "zzz_test_idle@example.invalid",
  "user_name": "zzz_TEST_Idle_User",
  "role": "sales_rep",
  "license_active": true,
  "last_active_iso": "2026-08-01T10:00:00.000Z",
  "days_since_login": 120,
  "inactive_threshold_days": 30,
  "flag_for_downgrade": true,
  "downgrade_reason": "INACTIVE_120D_GT_30D",
  "monthly_cost": 90,
  "renewal_alert_imminent": true,
  "days_until_renewal": 37
}
```

### Final Report Schema (`Finalize Seat Sprawl Audit Report`)

```json
{
  "run_id": "sprawl_2026-11-29T07-00-00-000Z",
  "generated_at": "2026-11-29T07:00:01.410Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "dry_run_only": true,
  "downgrade_webhook_dispatched": false,
  "imminent_renewals_count": 1,
  "summary": {
    "currency": "USD",
    "total_billed_seats": 3,
    "total_inactive_over_threshold": 2,
    "downgrade_candidates_count": 2,
    "potential_monthly_savings": 224,
    "potential_annual_savings": 2688
  },
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}
```

## Error Handling, Rate Limits & Edge Cases

- **Retry & Backoff:** All SaaS API and webhook calls retry up to `RETRY_MAX_ATTEMPTS` on HTTP `429`, HTTP `5xx`, or status `0` using exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`).
- **Isolated Platform Failures:** If one SaaS connector (for example, Gong or Clay) fails or returns a rate limit, `platform_fetch_errors` logs the issue while other enabled platforms still complete their audit (`status: "COMPLETED_WITH_ERRORS"`).
- **Missing Login Timestamps:** Seats with `license_active: true` and no valid login timestamp receive `days_since_login: null`, `downgrade_reason: "NO_LOGIN_RECORDED"`, and `flag_for_downgrade: true` so unverified or never-used seats are surfaced for human review.
- **Safe Rollback / No Destructive Mutations:** Because this workflow generates a review queue and optional webhook payload rather than calling destructive seat-deletion APIs directly, no live seats are revoked automatically.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `total_billed_seats` is `0` in live mode | Target SaaS connectors have `*_AUDIT_ENABLED=false` or missing tokens. | Set `*_AUDIT_ENABLED=true` and provide valid credentials for each tool you want to audit. |
| `platform_fetch_errors` contains HTTP 401/403 | Token lacks required scope or has expired. | Verify scopes (`users:read` on Slack, user read on HubSpot/Smartlead/Clay/Gong) and rotate the token. |
| Active user flagged despite recent activity | Platform API returned `lastLogin` in a non-standard field or `null`. | Check the raw API response for the platform and test with `fixture_seat_records` to verify login date parsing. |
| `potential_monthly_savings` shows `0` | `*_SEAT_MONTHLY_COST` variables were left at `0` or no seats exceeded `INACTIVE_LICENSE_THRESHOLD_DAYS`. | Set realistic per-seat monthly rates in `.env` and confirm `INACTIVE_LICENSE_THRESHOLD_DAYS` (`30`). |
| `DOWNGRADE_REVIEW_WEBHOOK_URL` not called | `SANDBOX_MODE` is `true`, URL is empty, or `downgrade_candidates` is empty. | Set `SANDBOX_MODE=false` and configure an `https://` review webhook URL. |

## Repository Layout

```text
n8n-saas-license-seat-utilization-sprawl-auditor/
├── workflow.json          # Importable n8n workflow with daily 07:00 UTC/webhook triggers, multi-SaaS seat audit, and review dispatcher
├── README.md              # Architecture, setup, SaaS connectors, environment variables, troubleshooting, and operational guide
├── DISCLAIMER.md          # Standalone liability limitation and automation risk disclaimer
├── LICENSE                # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md           # Version history in Keep a Changelog format starting at v1.0.0
├── .env.example           # Environment variable template with safe placeholders
├── .gitignore             # Git ignore patterns for secrets, credentials, test outputs, and OS/IDE artifacts
└── examples/
    └── sample-output.md   # Sanitized example JSON output from a SANDBOX_MODE=true audit run
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-saas-license-seat-utilization-sprawl-auditor`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
