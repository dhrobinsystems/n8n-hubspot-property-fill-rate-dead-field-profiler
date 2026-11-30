```markdown
# Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-property-fill-rate-dead-field-profiler`) are for educational and architectural demonstration purposes.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows. This includes, without limitation, lost revenue, lost data, schema misconfigurations, reporting inaccuracies, workflow execution failures, or service interruptions.

## CRM Data, Lead Routing & Alerting Risks

CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Although this workflow is designed for read-only schema telemetry and reporting, deprecating or archiving CRM properties based on telemetry without human review can break downstream forms, workflows, integrations, or historical reports. Always verify behavior and test safely in a non-production environment before running against live records or alert channels.

## User Responsibility

You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.