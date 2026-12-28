---
description: >-
  Learn how Cortex AgentiX connects IT Service Management (ITSM), collaboration,
  enrichment, and custom tools to automate tickets, alerts, and investigations.
tags:
  - cortex-agentix
---

# ITSM and collaboration integrations

Cortex AgentiX includes an orchestration engine and the Cortex Marketplace, so you can connect third-party tools.

| Category                | Examples                                                                                              | Typical automations                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| ITSM                    | ServiceNow, Jira, Freshservice, Zendesk, BMC Remedy                                                   | Open, update, and close tickets from cases. Mirror status and comments in both directions.             |
| Messaging and paging    | Slack, Microsoft Teams, email, paging services                                                        | Notify analysts, run approvals, and escalate critical cases to on-call contacts outside business hours |
| Knowledge and documents | Microsoft SharePoint and OneDrive, Confluence, Google Workspace, Box                                  | Search and attach documents, export reports, and manage file permissions                               |
| Enrichment              | WHOIS, GeoIP, VirusTotal, vulnerability scanners, cloud security tools, threat intelligence providers | Add reputation and context to indicators and assets                                                    |
| Custom                  | Generic HTTP and REST integrations                                                                    | Connect any service with an API                                                                        |
| AI Agent tools          | GitHub, Atlassian, Cloudflare MCP servers                                                             | Let AI agents retrieve data and take actions in third-party tools.                                     |

### Automate ticket creation

Use an automation rule or playbook to create a ticket when a case or issue matches your criteria, such as severity or domain. Use mirroring integrations to keep fields synchronized.

### Find integrations

Browse the Marketplace in your tenant for the current list of integrations and their commands. If a tool isn't listed, build an integration with the generic HTTP integration or the SDK.

See [Playbooks overview](../../configure-cortex-agentix/automations/playbooks/playbooks-overview).
