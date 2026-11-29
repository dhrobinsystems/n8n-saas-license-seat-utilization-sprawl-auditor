```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-saas-license-seat-utilization-sprawl-auditor`  
**Author / Publisher:** DH Robin Systems

## Educational & Architectural Demonstration Notice

Use at your own risk. The code, workflows, scripts, configuration templates, and documentation provided in this repository (`n8n-saas-license-seat-utilization-sprawl-auditor`) are provided on an "AS IS" and "AS AVAILABLE" basis for educational and architectural demonstration purposes only, without warranties of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, consequential, or punitive damages resulting from the use, misuse, inability to use, modification, or deployment of these scripts, configurations, and workflows. This includes, without limitation, inaccurate license utilization or cost-savings estimates, missed or mis-timed contract renewal alerts, unintended seat downgrades or access disruptions if downstream consumers act on review payloads without verification, API rate-limit exhaustion, or unintended or missed notifications.

## SaaS Usage Auditing, Renewal & Alerting Risks

Automating user/login queries across third-party SaaS platforms (such as HubSpot, Smartlead, Clay, Slack, and Gong), computing inactivity thresholds and renewal windows, dispatching review webhooks, and posting Slack digests carries inherent operational risks. Misconfigured seat costs, stale tokens, incomplete login telemetry, incorrect renewal dates, bad API calls, or aggressive polling can distort cost projections, miss renewal cutoffs, exhaust API rate limits, or flood Slack channels. Always verify behavior in `SANDBOX_MODE=true` and test against staging or synthetic fixture data before running against live SaaS workspaces or production notification channels.

## User Responsibility & Compliance

You are solely responsible for compliance with all applicable laws, regulations, internal policies, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), employment, privacy, and workplace-monitoring rules that may apply when auditing employee or contractor login activity across software tools, contractual billing and renewal terms, API rate limits and quota rules, credential and secret hygiene, and the terms of service of HubSpot, Smartlead, Clay, Slack, Gong, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe or staging environment before connecting any workflow or script to production environments, live SaaS accounts, or live notification channels.

Licensed under the MIT License. See [LICENSE](LICENSE) for full license terms.