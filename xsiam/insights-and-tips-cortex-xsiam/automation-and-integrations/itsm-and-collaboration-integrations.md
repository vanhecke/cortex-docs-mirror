---
description: >-
  Connect Cortex XSIAM with ITSM, collaboration, enrichment, and custom tools to
  automate security workflows.
tags:
  - cortex-xsiam
---

# ITSM and collaboration integrations

Cortex XSIAM includes an orchestration engine and the Cortex Marketplace, so you can connect third-party tools without separate SOAR licensing.

| Category                | Examples                                                                                              | Typical automations                                                                                                                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ITSM                    | ServiceNow, Jira, Freshservice, Zendesk, BMC Remedy                                                   | Open, update, and close tickets from cases. Mirror status and comments in both directions.                                                                                                |
| Messaging and paging    | Slack, Microsoft Teams, email, paging services                                                        | Notify analysts, run approvals, and escalate critical cases to on-call contacts outside business hours. Work with public agents in Slack threads (Slack v3).                              |
| Knowledge and documents | Microsoft SharePoint and OneDrive, Confluence, Google Workspace, Box                                  | Search and attach documents, export reports, and manage file permissions. Sync Confluence and Google Drive pages to the Knowledge Center so agents use your Standard operating procedure. |
| Enrichment              | WHOIS, GeoIP, VirusTotal, vulnerability scanners, cloud security tools, threat intelligence providers | Add reputation and context to indicators and assets.                                                                                                                                      |
| Custom                  | Generic HTTP and REST integrations                                                                    | Connect any service with an API                                                                                                                                                           |
| AI Agent tools          | GitHub, Atlassian, Cloudflare MCP servers                                                             | Let AI agents retrieve data and take actions in third-party tools.                                                                                                                        |

### Automate ticket creation

Use an automation rule or playbook to create a ticket when a case or issue matches your criteria, such as severity or domain. Use mirroring integrations to keep fields synchronized.

### Find integrations

Browse the Marketplace in your tenant for the current list of integrations and their commands. If a tool isn't listed, build an integration with the generic HTTP integration or the SDK.

See [Playbooks overview](../../configure-cortex-xsiam/automations/playbooks/playbooks-overview).
