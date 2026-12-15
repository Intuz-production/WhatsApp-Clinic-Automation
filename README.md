# Triage WhatsApp clinic requests with OpenAI, Slack, and Data Tables

Automate triage of WhatsApp clinic requests by extracting details with OpenAI, managing cases in n8n Data Tables, escalating via Slack, and sending patient replies or follow-up reminders until case closure.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/21554-triage-whatsapp-clinic-requests-with-openai-slack-and-data-tables/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Triage WhatsApp clinic requests with OpenAI, Slack, and Data Tables workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This workflow receives patient WhatsApp messages via WAHA, uses OpenAI to extract structured administrative triage details, stores each case in an n8n Data Table, posts human-review items to Slack, and either replies with safe clinic info or runs scheduled Slack follow-ups until the clinic team closes the case.

## How it works

1. Receives inbound WhatsApp messages via a WAHA webhook (or a manual test trigger) and filters out outbound, group, and empty events.
2. Normalizes the payload and sends the message text to OpenAI to classify intent, urgency, and whether the case requires human review, returning a strict JSON result.
3. Builds a case record (including follow-up settings) and upserts it into the n8n Data Table named “Clinic Demo Cases”.
4. If human review is required, posts the case details to a Slack channel for escalation (either tagged for Dot review or marked as n8n-owned fallback monitoring) and sends an acknowledgement back to the patient via WAHA.
5. If human review is not required, sends the schema-validated administrative reply back to the patient via WAHA.
6. Runs every 10 minutes to find due n8n-owned cases in the Data Table, uses OpenAI to generate a structured operational reminder, posts it to Slack, and updates reminder counters and status until max reminders are reached.
7. Accepts clinic staff updates through an n8n Form, updates the corresponding Data Table row, and posts a confirmation to Slack to stop further scheduled reminders.

## Setup

1. Add an OpenAI credential and select it in the OpenAI Chat Model used by both the triage and follow-up reminder steps.
2. Add a Slack credential and set the target channel (for example, #clinic-escalations) in all Slack message steps.
3. Set up WAHA and create an HTTP Header Auth credential with header `X-Api-Key`, then update the WAHA base URL and configure WAHA to send inbound messages to the workflow’s webhook URL.
4. Create or update the n8n Data Table “Clinic Demo Cases” to include the required columns (including monitoring fields like `monitor_owner`, `next_followup_at`, `reminder_count`, and `max_reminders`).
5. Review “Workflow Configuration” values (especially `coordinationMode`, `reminderIntervalMinutes`, and `maxReminders`) and keep the Clinic Case Update Form URL private for internal use.

## Requirements

- n8n – Workflow automation orchestrator.
- WAHA – Receives WhatsApp messages and sends patient responses.
- OpenAI – Provides structured administrative classification and fallback reminder decisions.
- Dot – Proactive agent responsible for monitoring Slack cases, following unresolved responsibilities, escalating important cases, and preparing summaries.
- Slack – Shared coordination channel for initial escalations, Dot monitoring, fallback reminders, and case updates.
- n8n Data Table – Stores cases, monitoring ownership, reminder state, team notes, and resolution status.
- n8n Form Trigger – Provides the internal Clinic Case Update Form.
- Credentials – OpenAI, Slack OAuth, and WAHA X-Api-Key credentials must be configured.
- Dot setup – Dot must have access to #clinic-escalations and must confirm its monitoring responsibility.
- Demo safety – Dummy patient data should be used until applicable privacy, access-control, consent, retention, security, and regulatory requirements are completed.

## FAQ

**What platforms does this workflow integrate with?**  
It integrates with WhatsApp via WAHA, OpenAI for message classification, Slack for case escalation and updates, and n8n Data Tables for case storage.

**How does the workflow handle cases requiring human review?**  
Cases needing human review are posted to a Slack channel for escalation and an acknowledgement is sent back to the patient via WAHA.

**What triggers the follow-up reminders in this workflow?**  
The workflow runs every 10 minutes to find due cases in the Data Table and posts structured operational reminders to Slack until cases are closed.

## Related n8n templates from Intuz

- [Route multichannel support tickets with OpenAI, HubSpot, Jira, and Slack](https://github.com/Intuz-production/Multichannel-customer-support-automation)
- [Send Jira support auto-replies and CSAT surveys via WhatsApp, Gmail, and HubSpot](https://github.com/Intuz-production/Jira-Support-CSAT-Automation)
- [Answer finance questions from Xero via WhatsApp, Telegram, Slack, and OpenAI](https://github.com/Intuz-production/Xero-Automation)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
