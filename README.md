# Inbound Budget Estimator → B2B Qualification & HubSpot CRM Sync

[![CI](https://github.com/alabahri/n8n-inbound-budget-estimator-hubspot/actions/workflows/ci.yml/badge.svg)](https://github.com/alabahri/n8n-inbound-budget-estimator-hubspot/actions/workflows/ci.yml)
![n8n](https://img.shields.io/badge/n8n-Production_Webhook-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![HubSpot CRM](https://img.shields.io/badge/HubSpot-Non_Destructive_Upsert-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Error Handling](https://img.shields.io/badge/Error_Branches-7-EF4444?style=flat-square)
![Nodes](https://img.shields.io/badge/Functional_Nodes-20-10B981?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-1E293B?style=flat-square)

A **20-node real-time inbound qualification & CRM synchronization webhook** for interactive pricing calculators — filtering free personal email leads to Slack-only triage, executing **zero-overwrite HubSpot Company/Contact upserts**, normalizing **E.164 phone numbers**, and attaching full UTM/referrer attribution to every created deal.

---

## The Business Problem

Connecting website pricing/budget forms straight to a CRM via naive 3-node webhooks creates costly data corruption:
- Personal webmail submissions (`gmail.com`, `yahoo.com`, etc.) pollute B2B Company tables and trigger fake domain associations.
- Blind CRM upserts overwrite verified sales-rep phone numbers, names, or lifecycle fields with hasty form inputs.
- Silent 4xx/5xx HubSpot API errors lose high-intent inbound pricing leads before anyone on the sales team knows the webhook failed.

---

## Operational Capacity & Safeguard Model

> *Note: Safeguards below reflect the exact qualification rules, merge strategy, and error branches built into the workflow.*

| Quality / Speed Safeguard | Workflow Implementation | Business Impact |
|---|---|---|
| **B2B Domain Gatekeeping** | Filters free personal email providers directly to `#ops-admin` Slack triage without creating CRM records | **100% B2B CRM hygiene** (zero personal-domain company junk) |
| **Non-Destructive Field Merge** | Searches existing HubSpot Company & Contact first; only populates fields that are currently blank | **0% overwritten verified CRM data** |
| **Instant Lead Response** | Sub-5-second webhook → CRM Deal + Slack notification with HubSpot deep link & budget summary | **Immediate sales-ops visibility** on high-intent pricing leads |
| **Zero Silent Drop-Offs** | **7 error-handled HubSpot nodes** route failures directly to `Slack - Alert CRM Sync Error` | **100% error observability** on inbound revenue events |
| **Phone & Attribution Cleanliness** | Normalizes phone numbers to strict **E.164** and extracts `referrer`, `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` | Accurate marketing ROI tracking on every inbound deal |

---

## Visual Architecture

### Webhook Execution Flow

```mermaid
flowchart LR
  W[POST /site/budget-estimator] --> P[Sanitize Input & Parse Referrer / UTMs]
  P --> V{Valid Submission?}
  V -- Yes --> PE{Personal Email Domain?}
  PE -- Yes --> SL1[Slack Only: Route to #ops-admin]
  PE -- No --> CS[HubSpot: Search Company by Domain]
  CS --> CE{Company Exists?}
  CE -- Yes --> CB{Name Blank?}
  CB -- Yes --> CU[Backfill Company Name]
  CE -- No --> CC[Create Company + Error Alert Branch]
  CU & CC --> CTS[HubSpot: Search Contact by Email]
  CTS --> NDM[Build Non-Destructive E.164 Contact Patch]
  NDM --> UPS[Upsert Contact -> Create Deal -> Associate v4]
  UPS --> SL2[Slack Notification: New Qualified Estimator Lead]
  CC & CTS & UPS -. On API Error .-> ERR[Slack Alert: CRM Sync Failure]
```

---

## Production Engineering Highlights

1. **Company-First Domain Deduplication:** Resolves existing companies by domain before contact upsert, backfilling empty company names only when blank (`Company Name Blank?`).
2. **Non-Destructive Contact Upsert:** Inspects existing contact properties (`phone`, names, attribution) and constructs a minimal safe patch—filling gaps without ever clobbering richer rep-entered data.
3. **Resilient 7-Branch Error Routing:** Every mutating HubSpot HTTP Request uses explicit error outputs wired to `Slack - Alert CRM Sync Error` so a transient CRM validation error never silently drops a hot prospect.

---

## Setup & Configuration

1. Import [`workflows/inbound-budget-estimator-hubspot.json`](workflows/inbound-budget-estimator-hubspot.json) into n8n.
2. Attach **HubSpot App Token** and **Slack Bot Token** credentials.
3. Point your website pricing/budget estimator form to `POST https://<your-n8n-host>/webhook/site/budget-estimator` and configure IDs from [`.env.example`](.env.example).

---

## Author & License

Built by **Ala Bahri** · [GitHub](https://github.com/alabahri) · Released under the [MIT License](LICENSE).
