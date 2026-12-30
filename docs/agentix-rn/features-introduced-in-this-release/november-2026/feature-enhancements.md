# Feature Enhancements

Path: Cortex AgentiX Release Information > Features Introduced in This Release > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix-rn/features-introduced-in-this-release/november-2026/feature-enhancements
Products: cortex-agentix
These enhancements provide new and improved capabilities.

### General

| FEATURE | DESCRIPTION |
| --- | --- |
| Licensing Workspace | See exactly what you are entitled to and control spend from one place. A dedicated licensing workspace in Cortex AgentiX brings your license details together so you can review entitlements in a single view. |
| Amazon Security Hub forwarding | Act on Cortex AgentiX issues inside the security tools your team already runs. Add Amazon Security Hub as a destination in the platform notification forwarding settings, then edit or remove that integration at any time. |
| Simple grid filter mode | Quickly filter table results without writing complex expressions. Tables across Cortex AgentiX offer a simple filter mode that exposes common field filters directly above the results. |
| Stronger password requirements | Reduce account-takeover risk with one consistent password standard across Cortex AgentiX. Password fields now require at least 15 characters for people and 20 for service accounts, each with upper and lower case letters, a number, and a special character, plus a strength indicator. |
| Improved table field management | You can now select or deselect all fields in a dataset with a single action, even for tables containing more than 100 fields. These comprehensive bulk-selection options significantly reduce the manual effort required for data management and analysis, accelerating investigation workflows for complex data sources. |
| Set report retention period | Set how long reports are retained on your tenant and keep retention aligned with your compliance policy. Choose a retention period between 1 and 365 days, or turn retention off. You can enable custom report retention at Settings > Configurations > General > Server Settings > Report Retention. If this feature is not enabled, reports are retained indefinitely. |
| Share filtered table views | Help other users find the right data quickly. You can now copy or bookmark a link to a filtered table, and anyone who opens it sees the same filtered view. |

### Access Management

| FEATURE | DESCRIPTION |
| --- | --- |
| User group context switcher | Work with only the access context your current task needs, enforcing least privilege. Adopt a specific user group's permissions, scope, and objects, for your current task, with no need to sign in again. |
| Configurable SSO user expiration | Tighten access hygiene to match your own security policy. Administrators can now set how long an inactive single sign-on (SSO) user is retained per tenant. Expired users are fully removed. |
| SSO sign-in audit trail | Audit and troubleshoot who reached your tenant and with which permissions. Management audit logs now record every SAML single sign-on attempt, successful or failed, together with the roles granted through group-claim mapping. |
| Self-managed API keys | Create and manage your own custom API keys and enjoy self-service programmatic access. Keys you create and edit inherit your own role permissions and scope, so they can never exceed the access you already hold. Note that keys created by other users are no longer visible or accessible to you. |
| Role-based issue Controls | Keep high-impact issue changes in the hands of the right people. Two new role permissions control who can change issue and case severity and who can exclude a single issue, and both remain enabled for existing roles. |

### Access to Objects

| FEATURE | DESCRIPTION |
| --- | --- |
| Dataset access control | Protect your managed datasets (User, Lookup, Dataset Views, and Correlation datasets) from accidental or unauthorized changes by controlling exactly who can view, edit, and own each one. Administrators can grant Viewer or Editor access on individual user datasets to specific users, groups, or API keys, so only permitted people can query or modify the data. |
| Default object access setting | Match newly created object permissions to the way your team actually works. In Access Management, administrators can now set whether newly created objects default to Restricted or Public.NOTE: This setting currently does not apply to playbooks and scripts. |
|  |  |

### API

| FEATURE | DESCRIPTION |
| --- | --- |
| Access control APIs | Enforce least-privilege access from your automation by managing object-level permissions through the API. You can now retrieve and update who can view, edit, or own dashboards, reports, scripts, queries, playbooks, and datasets, and transfer ownership to another user. |
| Issue exclusions via API | Suppress recurring noise at scale while keeping a clear audit trail. You can now create, view, and edit issue exclusion rules through the public API, so large security teams can manage exclusions programmatically across many issues rather than one at a time. |
| Resolution SLA API filters | Spot the issues and cases closest to breaching their resolution targets straight from your own tooling. The issue and case search APIs now filter and sort on resolution service level agreement (SLA) and resolution timer values, using the same day-hour-minute format the console shows. |
| SSO user provisioning API | New public APIs let customers add and remove SSO users programmatically, offering a lightweight alternative for managing the user lifecycle. Added users appear immediately in the user table and can be assigned roles and groups, enabling customers to implement their own provisioning flows. |

### Automations

| FEATURE | DESCRIPTION |
| --- | --- |
| Automation error logs | Pinpoint why an automation failed with a clear record of every error. Automation runs now capture error detail, so you can review the cause of each failure directly. |
| Custom Docker image support | Run automations that use internally approved container images by connecting to your own private registry through the new Image Registry configurations page. You can now configure direct or engine-based access to securely import and update the specific Docker images required for your integrations and scripts. |

### Connectors & Data Sources

| FEATURE | DESCRIPTION |
| --- | --- |
| Connector-aligned instances table | Find and manage your connector, data source, and integration instances without hunting through a cluttered list. The main instances table now follows the connector structure, letting you switch between an instances view and a connectors view and search across instance capabilities. |

### Cortex Agentic Assistant

| FEATURE | DESCRIPTION |
| --- | --- |
| Background Diagnostics for Help Center Agent | The Help Center Agent now prompts for explicit approval before initiating long-running diagnostic actions, enabling background execution without blocking your workflow. Once approved, you can safely step away while the agent completes the run, notifies you via email upon completion, and automatically compiles findings into a summary report across all outcomes - including successful runs, failures, or manual cancellations. |
| Persistent Agentic Collaboration | Pick up investigations instantly without repeating triage steps. Issue conversations now preserve a continuous, audit-ready interaction history between human analysts and autonomous agents. |
| Screen-aware assistant | Get help that understands what you are looking at instead of re-describing it. The Agentic Assistant now reads the content of supported screens as you open them and as they change, and can provides suggested prompts and insights. |

### Cortex Gateway

| FEATURE | DESCRIPTION |
| --- | --- |
| German sovereign cloud activation | Meet German data residency obligations when you bring a tenant online. You can activate Cortex XSIAM in the Germany sovereign cloud operated with T-Systems International (TSI), so tenant data stays within that sovereign environment. |

### Dashboards & Reports

| FEATURE | DESCRIPTION |
| --- | --- |
| Filtered dashboard drilldown | Move from a dashboard widget straight to the exact records behind it, without rebuilding filters by hand. When you configure a widget drilldown, you can now send users to a table view already filtered by the value they clicked and the widget's timeframe. |
| Interactive line widgets | Focus on specific data points by isolating a specific part of the widget timeline. You can now zoom in and out of line widgets, and display average and base lines. |
| Custom report logos | Customize your reports with your own logo. You can now replace the default Palo Alto logo when creating or editing a report in the Report builder. |

### Datasets

| FEATURE | DESCRIPTION |
| --- | --- |
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |

### Investigation & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Late event correlation coverage | Close a detection gap caused by delayed data. Correlation rules now evaluate events that arrive after their time window has already been queried, so alerts still fire when a data source or the ingestion pipeline lags behind. |
| AI activity in datasets | Hunt for AI-related activity without unpacking raw JSON. The xdr_data dataset carries a dedicated indicator on events involving AI agents, local models, and generative AI applications on Windows and macOS, so you can filter them directly in XQL. |
| Conditional layout controls | Give analysts a screen that fits the case in front of them. Administrators can now show or hide layout tabs and sections in issues and cases based on field values or user roles, so investigators see only what is relevant to that case type and phase. |
| External grouping artifact | Group third-party alerts into cases. Correlation rules now accept a External Grouping Artifact ID and Type values that influence case grouping. |

### Threat Intelligence

| FEATURE | DESCRIPTION |
| --- | --- |
| Third-party threat intel support | Build a broader picture of threats by combining your own third-party intelligence feeds with Unit 42 intelligence in a single indicator set. You can now ingest and enrich IP, domain, URL, and file indicators from marketplace feed integrations, and see which source each indicator came from. Requires Cortex Agentix Enterprise license. |
| Retroactive indicator hunting | Uncover attacks that entered your environment before you knew an indicator was malicious. Adding or changing a retrohunt indicator rule triggers a search of your historical event data over a 30-day lookback window, and the resulting issue carries the matching source events as evidence, with event context. Requires Cortex Agentix Enterprise license. |
| Threat-aware AI case summaries | See which malware may be involved in a case as soon as you open it. AI-generated case summaries now include the malware families associated with indicators in the case, drawn from Extended Threat Intelligence (XTI). Requires Cortex Agentix Enterprise license. |
| XTI threat intelligence automation | Automate threat intelligence workflows against the full Extended Threat Intelligence (XTI) data model. New scripts allow you to look up information on threat actors, malware families, and reports, as well as update indicators. You can integrate these scripts directly into your playbooks to operationalize your XTI data. Additionally, onboarding third-party feed and enrichment integrations will automatically merge external indicators with your existing indicator data. Requires Cortex Agentix Enterprise license. |

### XQL

| FEATURE | DESCRIPTION |
| --- | --- |
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
| XQL export format options | Get query results into your downstream tools without manual conversion. When you export XQL results, you can now choose JSON or TSV output and apply GZIP compression. Very large result sets compress automatically so the download completes reliably. |
