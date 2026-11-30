# n8n-hubspot-property-fill-rate-dead-field-profiler

A monthly CRM schema telemetry workflow in n8n that profiles field population rates across custom Contact, Company, and Deal properties, flags 0%-populated dead fields and low-fill properties, and detects overlapping duplicate property candidates to guide safe schema deprecation.

```text
[Monthly Cron / Manual Trigger]
              │
              ▼
   [Normalize Runtime Config]
              │
              ▼
   [Expand CRM Object Targets] ──► (contacts, companies, deals)
              │
              ▼
[Fetch HubSpot Property Definitions]
              │
              ▼
[Filter Custom Schema Properties]
              │
              ▼
  [Build CRM Sample Batches] ──► (75 properties per batch)
              │
              ▼
  [Sample CRM Object Records] ──► (excludes zzz_TEST_ records)
              │
              ▼
[Calculate Fill Rates & Duplicates]
              │
              ▼
 [Build Schema Telemetry Report]
              │
              ▼
    [Dry-Run Safety Gate]
      ├── DRY_RUN=true  ──► [Record Dry-Run Artifact]
      └── DRY_RUN=false ──► [Check Slack Dispatch Gate] ──► [Finalize Live Telemetry Output]
```

```mermaid
flowchart LR
  A["Monthly Schedule Trigger"] --> C["Normalize Runtime Config"]
  B["Manual / Test Run Trigger"] --> C
  C --> D["Expand CRM Object Targets"]
  D --> E["Fetch HubSpot Property Definitions"]
  E --> F["Filter Custom Schema Properties"]
  F --> G["Build CRM Sample Batches"]
  G --> H["Sample CRM Object Records"]
  H --> I["Calculate Fill Rates & Duplicates"]
  I --> J["Build Schema Telemetry Report"]
  J --> K{"Dry-Run Safety Gate"}
  K -- "true" --> L["Record Dry-Run Artifact"]
  K -- "false" --> M{"Check Slack Dispatch Gate"}
  M -- "enabled" --> N["Send Slack Telemetry Summary"]
  M -- "disabled" --> O["Finalize Live Telemetry Output"]
  N --> O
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

CRM schemas accumulate dead and redundant custom properties as campaigns, integrations, and intake forms evolve. Deleting or archiving properties without empirical fill-rate telemetry risks breaking active automations, losing historical reporting context, or removing fields needed by seasonal workflows.

| Design Dimension | Operational Problem | Workflow Solution |
| --- | --- | --- |
| **Reliability** | Requesting hundreds of properties in a single CRM search payload can time out or exceed query body limits. | Splits custom properties into chunks of `75` property names per search batch and continues past isolated HTTP errors. |
| **Idempotency** | Monthly audits should be repeatable without creating duplicate side effects or mutating CRM definitions. | Operates as a read-only telemetry pass (`mutationsExecuted: false`) with deterministic fill-rate and similarity scoring. |
| **Safety Gates** | Accidental schema deletion or unreviewed Slack noise can disrupt Revenue Operations teams. | Enforces `DRY_RUN=true` by default, gates Slack notifications explicitly, and never archives or deletes properties automatically. |
| **Observability** | Raw API responses do not highlight zero-fill drift or near-duplicate property names at a glance. | Aggregates per-object counts (`deadFields`, `lowFillFields`, `duplicateCandidates`) into Markdown and Slack summary payloads. |
| **Schema & Data Integrity** | Synthetic smoke-test records (`zzz_TEST_`) and system/read-only properties skew population percentages. | Filters out `hubspotDefined`, read-only, and calculated properties, and excludes synthetic test records in code before profiling. |
| **Failure Modes** | Partial batch errors or empty portals can crash downstream aggregation nodes. | Uses `continueErrorOutput` on HTTP calls and guards division by zero when sampled record counts equal `0`. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
+-------------------------------------------------------------------+
| Stage 1: Triggers & Runtime Config                                |
|  Monthly Schedule Trigger (0 3 1 * *) / Manual / Test Run Trigger |
|                           │                                       |
|                           ▼                                       |
|                  Normalize Runtime Config                         |
+-------------------------------------------------------------------+
                            │
                            ▼
+-------------------------------------------------------------------+
| Stage 2: Target Expansion & Property Schema Discovery              |
|                  Expand CRM Object Targets                         |
|                           │                                       |
|                           ▼                                       |
|            Fetch HubSpot Property Definitions                     |
|                           │                                       |
|                           ▼                                       |
|              Filter Custom Schema Properties                      |
+-------------------------------------------------------------------+
                            │
                            ▼
+-------------------------------------------------------------------+
| Stage 3: Batch Sampling & Telemetry Calculation                   |
|                  Build CRM Sample Batches                         |
|                           │                                       |
|                           ▼                                       |
|                  Sample CRM Object Records                        |
|                           │                                       |
|                           ▼                                       |
|             Calculate Fill Rates & Duplicates                     |
+-------------------------------------------------------------------+
                            │
                            ▼
+-------------------------------------------------------------------+
| Stage 4: Reporting, Safety Gates & Dispatch                       |
|                Build Schema Telemetry Report                      |
|                           │                                       |
|                           ▼                                       |
|                    Dry-Run Safety Gate                            |
|                 ├── DRY_RUN=true  ──► Record Dry-Run Artifact     |
|                 └── DRY_RUN=false ──► Check Slack Dispatch Gate   |
|                                         ├── Send Slack Summary    |
|                                         └── Finalize Live Output  |
+-------------------------------------------------------------------+
```

### Mermaid Flow Diagram

```mermaid
flowchart TD
  T1["Monthly Schedule Trigger"] --> C1["Normalize Runtime Config"]
  T2["Manual / Test Run Trigger"] --> C1
  C1 --> D1["Expand CRM Object Targets"]
  D1 --> F1["Fetch HubSpot Property Definitions"]
  F1 --> F2["Filter Custom Schema Properties"]
  F2 --> B1["Build CRM Sample Batches"]
  B1 --> S1["Sample CRM Object Records"]
  S1 --> P1["Calculate Fill Rates & Duplicates"]
  P1 --> R1["Build Schema Telemetry Report"]
  R1 --> G1{"Dry-Run Safety Gate"}
  G1 -- "DRY_RUN=true" --> O1["Record Dry-Run Artifact"]
  G1 -- "DRY_RUN=false" --> G2{"Check Slack Dispatch Gate"}
  G2 -- "SLACK_ALERT_ENABLED=true" --> N1["Send Slack Telemetry Summary"]
  G2 -- "SLACK_ALERT_ENABLED=false" --> O2["Finalize Live Telemetry Output"]
  N1 --> O2
```

### Stage-by-Stage Breakdown

- **Triggers (`Monthly Schedule Trigger`, `Manual / Test Run Trigger`):** Initiates the audit automatically on the 1st of every month at `03:00` or on demand during testing and manual reviews.
- **Config & Normalization (`Normalize Runtime Config`, `Expand CRM Object Targets`):** Casts environment variables into typed booleans and numbers, assigns a unique `runId`, and expands execution across `contacts`, `companies`, and `deals`.
- **Schema Fetching & Filtering (`Fetch HubSpot Property Definitions`, `Filter Custom Schema Properties`):** Queries HubSpot CRM v3 property endpoints and removes `hubspotDefined`, read-only, and calculated fields so only custom properties are profiled.
- **Batch Sampling & Profiling (`Build CRM Sample Batches`, `Sample CRM Object Records`, `Calculate Fill Rates & Duplicates`):** Batches custom property names into groups of `75`, queries CRM records, excludes records containing `zzz_TEST_`, calculates population percentage per property, and computes Jaccard token similarity across property names and labels.
- **Reporting, Safety Gates & Dispatch (`Build Schema Telemetry Report`, `Dry-Run Safety Gate`, `Record Dry-Run Artifact`, `Check Slack Dispatch Gate`, `Send Slack Telemetry Summary`, `Finalize Live Telemetry Output`):** Generates a consolidated Markdown and Slack summary, holds output in `DRY_RUN_COMPLETE` when `dryRun` is true, and optionally dispatches a summary message to Slack when explicitly enabled.

## Prerequisites & Required Scopes / Credentials

- **n8n Runtime:** Self-hosted or cloud n8n instance running workflow JSON schema with `scheduleTrigger`, `manualTrigger`, `set`, `code`, `httpRequest` (v4.2), `if` (v2.2), and `slack` (v2.2) nodes.
- **HubSpot Private App Scopes:**
  - `crm.schemas.contacts.read`
  - `crm.schemas.companies.read`
  - `crm.schemas.deals.read`
  - `crm.objects.contacts.read`
  - `crm.objects.companies.read`
  - `crm.objects.deals.read`
- **Slack Credentials (Optional):** Bot token credential (`YOUR_SLACK_CREDENTIAL`) with `chat:write` scope and channel access when `SLACK_ALERT_ENABLED=true`.
- **Pre-Run Checklist:**
  1. Confirm `DRY_RUN=true` for initial validation.
  2. Confirm synthetic test records use the `zzz_TEST_` prefix so `EXCLUDE_TEST_RECORDS=true` filters them out cleanly.
  3. Verify `YOUR_HUBSPOT_CREDENTIAL` is attached to both HubSpot HTTP Request nodes (`Fetch HubSpot Property Definitions` and `Sample CRM Object Records`).

## Quick Start & Staged Go-Live Steps

1. **Copy environment template:**
   ```bash
   cp .env.example .env
   ```
2. **Import `workflow.json` into n8n:** Open your n8n workspace, select **Import from File**, choose `workflow.json`, and bind your HubSpot credential placeholder (`YOUR_HUBSPOT_CREDENTIAL`) and optional Slack credential (`YOUR_SLACK_CREDENTIAL`).
3. **Stage 1 — Dry-Run Validation (`DRY_RUN=true`):** Keep `DRY_RUN=true` and `SLACK_ALERT_ENABLED=false`. Click **Manual / Test Run Trigger** and inspect `Record Dry-Run Artifact` to verify custom property counts, fill rates, and duplicate candidate pairs.
4. **Stage 2 — Threshold Tuning:** Adjust `DEAD_FIELD_THRESHOLD_PCT`, `LOW_FILL_THRESHOLD_PCT`, `DUPLICATE_SIMILARITY_THRESHOLD`, and `SAMPLE_LIMIT_PER_OBJECT` in your environment until flagged fields match your CRM governance standards.
5. **Stage 3 — Controlled Live Reporting (`DRY_RUN=false`):** Set `DRY_RUN=false` and optionally `SLACK_ALERT_ENABLED=true` with a dedicated `SLACK_CHANNEL_NAME`. Activate the workflow for monthly execution on `0 3 1 * *`.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `DRY_RUN` | boolean | `true` | When `true`, routes execution to `Record Dry-Run Artifact` and skips external Slack notifications. |
| `TEST_RECORD_PREFIX` | string | `zzz_TEST_` | Identifies synthetic test records to exclude from population rate calculations. |
| `EXCLUDE_TEST_RECORDS` | boolean | `true` | Excludes records containing `TEST_RECORD_PREFIX` before calculating fill rates. |
| `SAMPLE_LIMIT_PER_OBJECT` | number | `500` | Target record sample size per CRM object type (capped at `200` per single search request). |
| `DEAD_FIELD_THRESHOLD_PCT` | number | `0` | Fill rate percentage threshold (inclusive) at or below which a field is classified as `DEAD_FIELD`. |
| `LOW_FILL_THRESHOLD_PCT` | number | `15` | Fill rate percentage threshold (exclusive upper bound) below which a field is classified as `LOW_FILL`. |
| `DUPLICATE_SIMILARITY_THRESHOLD` | number | `0.72` | Minimum Jaccard token similarity score (`0.0` to `1.0`) required to flag two properties as duplicates. |
| `MAX_RETRIES` | number | `4` | Configured retry ceiling parameter for upstream API reliability planning. |
| `BASE_BACKOFF_MS` | number | `1200` | Base backoff interval in milliseconds for retry policy alignment. |
| `SLACK_ALERT_ENABLED` | boolean | `false` | Controls whether `Send Slack Telemetry Summary` posts to Slack when `DRY_RUN=false`. |
| `SLACK_CHANNEL_NAME` | string | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name for summary telemetry alerts. |
| `REPORT_WEBHOOK_URL` | string | `""` | Optional downstream webhook URL placeholder for external report archiving. |

## Data / Payload / Field / Assertion Reference

### Property Classification Rules

- `DEAD_FIELD`: `fillRatePct <= DEAD_FIELD_THRESHOLD_PCT` (default `0%` populated across sampled records).
- `LOW_FILL`: `DEAD_FIELD_THRESHOLD_PCT < fillRatePct < LOW_FILL_THRESHOLD_PCT` (default `> 0%` and `< 15%`).
- `HEALTHY`: `fillRatePct >= LOW_FILL_THRESHOLD_PCT` (default `>= 15%`).

### Duplicate Candidate Scoring

Token similarity is calculated using Jaccard index over normalized tokens from property `name` and `label` (camelCase split, lowercased, non-alphanumeric stripped, stopwords removed):

```json
{
  "objectType": "contacts",
  "similarityScore": 0.75,
  "propertyA": "lead_source_detail",
  "fillRateA": 0.0,
  "propertyB": "original_lead_source",
  "fillRateB": 68.4,
  "recommendedCanonical": "original_lead_source",
  "recommendedDeprecate": "lead_source_detail"
}
```

### Final Report Output Shape

```json
{
  "status": "DRY_RUN_COMPLETE",
  "mutationsExecuted": false,
  "runId": "schema-audit-2026-11-30T03:00:00.000Z",
  "summary": {
    "totalCustomProperties": 42,
    "totalDeadFields": 7,
    "totalLowFillFields": 9,
    "totalDuplicateCandidates": 2
  },
  "objectReports": [],
  "markdownReport": "# HubSpot Property Fill-Rate & Dead-Field Telemetry Report..."
}
```

## Error Handling, Rate Limits & Edge Cases

- **HTTP / API Errors:** `Fetch HubSpot Property Definitions` and `Sample CRM Object Records` use `onError: "continueErrorOutput"` so a single object or batch failure does not abort the entire multi-object audit.
- **Empty Schemas or Zero Sampled Records:** When an object has `0` custom properties or `0` sampled records, fill rates safely default to `0` (`Number`) without `NaN` or division-by-zero errors.
- **Batch Size & Payload Limits:** Custom properties are chunked into batches of `75` property names per search call to keep request bodies compact and responsive.
- **Concurrency & Non-Destructive Rollback:** Because the workflow executes read-only schema and record profiling with `mutationsExecuted: false`, no CRM records or property definitions are modified; re-running with updated thresholds immediately produces a clean report without rollback side effects.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `Fetch HubSpot Property Definitions` returns `401` or `403` | Missing schema read scopes or unconfigured `YOUR_HUBSPOT_CREDENTIAL` | Add `crm.schemas.*.read` scopes to the HubSpot private app and assign the credential in n8n. |
| `Sample CRM Object Records` returns `403` | Missing CRM object read scopes on the token | Grant `crm.objects.contacts.read`, `crm.objects.companies.read`, and `crm.objects.deals.read`. |
| All properties show `0%` fill rate unexpectedly | `SAMPLE_LIMIT_PER_OBJECT` filtered out all records or test filter excluded too many rows | Verify `TEST_RECORD_PREFIX` (`zzz_TEST_`) and inspect records in the target portal. |
| No Slack message sent when `DRY_RUN=false` | `SLACK_ALERT_ENABLED` is `false` or `SLACK_CHANNEL_NAME` is still `YOUR_SLACK_CHANNEL_NAME` | Set `SLACK_ALERT_ENABLED=true` and specify a valid channel name. |
| Expected duplicate pair missing from report | Token overlap is below `DUPLICATE_SIMILARITY_THRESHOLD` | Lower `DUPLICATE_SIMILARITY_THRESHOLD` slightly (for example from `0.72` to `0.60`) and review manually. |

## Repository Layout

```text
n8n-hubspot-property-fill-rate-dead-field-profiler/
├── workflow.json
├── README.md
├── DISCLAIMER.md
├── LICENSE
├── CHANGELOG.md
├── .env.example
├── .gitignore
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-property-fill-rate-dead-field-profiler`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
