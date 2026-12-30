# Automation Rules

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Investigation and Response permissions > Response permissions > Automation Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/response-permissions/automation-rules
Products: cortex-xdr
Summary: Configure permissions for automation rules.
Controls access to the automated response rules engine on Investigation & Response → Automation → Automation Rules page.

Automation Rules allow organizations to define condition-based rules that automatically trigger actions when specific issues match predefined criteria.

- None: No access to the Automation Rules page. — 
- View: SOC Tier 1 and 2 Analysts: May need to understand what automation rules exist and review the audit log to see which rules triggered on issues.
- View: Threat Hunter: Need visibility into automation rules to understand what automated responses are in place and to review the audit log for hunting context.
- View/Edit: Users have full access to create, modify, delete, and manage automation rules, including settings configuration.
You must also grant Cases & Issues View/Edit; otherwise, users will see the Automation Rules page in read-only mode. — Security Engineer: Responsible for designing and maintaining the automation framework. They create, test, and optimize automation rules, configure action limits, and manage notification channels.

**Required and recommended permissions**

Consider adding the following permissions:

- Cases & Issues: View: View issue data that automation rules act upon. Without it, users cannot see the issues that trigger rules or understand rule conditions in context. Strongly recommended.
- Cases & Issues: View/Edit Users need View/Edit to manage Automation Rules. Required.
- Action Center: View: View the results of endpoint response actions (isolate, scan, etc.) triggered by automation rules. Strongly recommended.
- Action Center: View/Edit: Recommended if rules trigger endpoint response actions and users need to manage those actions. Recommended.
- Agent Administrations: View — View endpoint data when configuring endpoint exceptions in automation rules. Strongly recommended.
- Forensics: View: Use when rules use the Forensic action type. Recommended.
- Forensics: View/Edit: Use when users need to take action on forensic triage results triggered by automation. Recommended.
- Scripts: View: Use when rules use the Run endpoint script action type. Recommended.
- Scripts: View/Edit: Use when users need to manage scripts referenced by automation rules. Recommended.
