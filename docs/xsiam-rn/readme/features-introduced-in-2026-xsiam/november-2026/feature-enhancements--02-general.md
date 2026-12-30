# Feature Enhancements

Path: Cortex XSIAM Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-rn/readme/features-introduced-in-2026-xsiam/november-2026/feature-enhancements
Products: cortex-xsiam
Part: 2 of 4
### General

| FEATURE | DESCRIPTION |
| --- | --- |
| Licensing Workspace | See exactly what you are entitled to and control spend from one place. A dedicated licensing workspace in the Cortex XSIAM interface brings your license details together so you can review entitlements in a single view. |
| Stronger password requirements | Reduce account-takeover risk with one consistent password standard across Cortex XSIAM. Password fields now require at least 15 characters for people and 20 for service accounts, each with upper and lower case letters, a number, and a special character, plus a strength indicator. |
| Simple grid filter mode | Quickly filter table results without writing complex expressions. Tables across Cortex XSIAM offer a simple filter mode that exposes common field filters directly above the results. |
| Set report retention period | Set how long reports are retained on your tenant and keep retention aligned with your compliance policy. Choose a retention period between 1 and 365 days, or turn retention off.NOTE: This feature is enabled by default for main tenants in Multi-Tenant/MSSP deployments that are created after November 22, 2026. For all other tenants, you can enable custom report retention at Settings > Configurations > General > Server Settings > Report Retention. If this feature is not enabled, reports are retained indefinitely. |
|  |  |
| Amazon Security Hub forwarding | Act on Cortex XSIAM issues inside the security tools your team already runs. Add Amazon Security Hub as a destination in the platform notification forwarding settings, then edit or remove that integration at any time. |
| Improved table field management | You can now select or deselect all fields in a dataset with a single action, even for tables containing more than 100 fields. These comprehensive bulk-selection options significantly reduce the manual effort required for data management and analysis, accelerating investigation workflows for complex data sources. |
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

### Advanced Email Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Threat Inbox | A new unified investigation workbench that brings together malicious emails and user-reported phishing in a single experience. Threat Inbox replaces the legacy Malicious Email Inventory and gives analysts a holistic view of email threats across automated detections and employee reports. Identical user-reported emails are automatically grouped to reduce duplicate investigation, while AI-powered analysis provides a concise investigation summary and verdict directly in the side panel.Requires the Advanced Email Security add-on. |
|  |  |
| AI Overview | Analysts can now access an AI-generated summary directly from the Overview tab of a flagged email. The summary highlights key email context, targeted recipients, URLs and attachments, supporting threat evidence, and the likely intent of the attack.Requires the Advanced Email Security add-on. |
|  |  |
| QR Code Analysis | Advanced Email Security now analyzes QR codes embedded within emails to help detect and investigate QR-code-based phishing attacks. Analysts can view QR-related indicators and threat analysis directly as part of the email investigation.Requires the Advanced Email Security add-on. |
|  |  |
| Email Rendering & Vision Analysis | Analysts can inspect a rendered representation of an email together with vision-based analysis of its visual content. This helps identify indicators such as brand impersonation, misleading visual elements, and other suspicious characteristics that may not be apparent from text-based analysis alone.Requires the Advanced Email Security add-on. |
|  |  |
| User reported phishing tab | Triage the phishing messages your employees report from one place instead of hunting across the console. A dedicated tab lists every user report, with a detail drawer, an AI assistant view, and an indication of which mailboxes received the reported message.Requires the Advanced Email Security add-on. |
|  |  |

### API

| FEATURE | DESCRIPTION |
| --- | --- |
| Issue exclusions via API | Suppress recurring noise at scale while keeping a clear audit trail. You can now create, view, and edit issue exclusion rules through the public API, so large security teams can manage exclusions programmatically across many issues rather than one at a time. |
| SSO user provisioning API | New public APIs let customers add and remove SSO users programmatically, offering a lightweight alternative for managing the user lifecycle. Added users appear immediately in the user table and can be assigned roles and groups, enabling customers to implement their own provisioning flows. |
| Access control APIs | Enforce least-privilege access from your automation by managing object-level permissions through the API. You can now retrieve and update who can view, edit, or own dashboards, reports, scripts, queries, playbooks, and datasets, and transfer ownership to another user. |
| Resolution SLA API filters | Spot the issues and cases closest to breaching their resolution targets straight from your own tooling. The issue and case search APIs now filter and sort on resolution service level agreement (SLA) and resolution timer values, using the same day-hour-minute format the console shows. |
| API Permission alignment | Grant API keys only the access they need by keeping API and console permissions consistent. A key with the Dashboards permission can now delete dashboards, so you no longer need an Instance Administrator key for routine dashboard management. |

### Asset Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Internal IP ranges column | See which internal networks an asset sits on while you triage it. The unified asset inventory includes an Internal IP Ranges column that displays each asset's internal IP addresses and attributed ranges.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |
| Account name enrichment | Identify which cloud account an asset belongs to across dashboards, cases, issues, and asset inventory. Cortex XSIAM now populates the account name and ID for a wider range of assets.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |
| Complete asset IP addresses | See every IP address linked to an asset, whichever module discovered it. Cortex XSIAM adds addresses from each discovery source to the asset record instead of overwriting them, so an address found by one scanner no longer disappears when another reports.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |
| Asset ownership visibility | Know who to contact the moment an asset needs attention. Cortex XSIAM adds an owner field to asset records, derived automatically from cloud tags and ServiceNow configuration management database (CMDB) fields, and lets you filter and sort the asset inventory by owner.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |
| OCI workload asset visibility | See your Oracle Cloud Infrastructure (OCI) workloads alongside every other asset you own. Endpoints running the agent on OCI now appear in the asset inventory using the same asset model as the rest of your environments.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |
| ServiceNow CMDB asset enrichment | Investigate with full business context by bringing your configuration management database into Cortex XSIAM. Cortex XSIAM correlates and ingests ServiceNow asset attributes into Cortex Assets, so each asset record carries the ownership and environment detail your teams already maintain in ServiceNow.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |
| Larger asset group limits | Cortex XSIAM raises the previous limit of 2,000 asset groups to 5,000 asset groups, which helps large organizations that manage many cloud accounts, subsidiaries, and security teams through scope-based access control and policies.Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. |
|  |  |

### Attack Surface Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Proactive Adversary Detection | Go beyond product fingerprinting to proactively uncover threats and anomalies in exposed web assets. New detections identify unauthorized script injections, Magecart skimmers, suspicious form destinations, and other indicators of compromised payment and login workflows. Requires an ASM add-on or Cortex XSIAM Premium license. |
| Expanded Healthcare Coverage | Detection coverage for several healthcare and medical record platforms, including OpenMRS, Orthanc Server, GNU Health, Bahmni, dcm4chee, and more to identify exposed instances and prevent unauthorized access to sensitive patient data. |
| On-demand attack surface rescan | Confirm remediation faster by triggering a new Attack Surface Testing (AST) scan directly from an AST alert. Validate findings and keep alert status current without waiting for the next scheduled scan. |

### Automations

| FEATURE | DESCRIPTION |
| --- | --- |
| Autonomous cloud response playbooks | Shorten the time it takes to contain a cloud threat with response that runs on its own. Autonomous response playbooks now cover cloud issues and carry out the investigation and containment steps for you. |
| Automation error logs | Pinpoint why an automation failed with a clear record of every error. Automation runs now capture error detail, so you can review the cause of each failure directly. |
| Custom Docker image support | Run automations that use internally approved container images by connecting to your own private registry through the new Image Registry configurations page. You can now configure direct or engine-based access to securely import and update the specific Docker images required for your integrations and scripts. |

### Broker VM

**Version 33.0.53 (reboot required)**

For more information on maintenance releases, see [Maintenance Releases](../../maintenance-releases.md).

| FEATURE | DESCRIPTION |
| --- | --- |
| Improved Broker VM upgrade mechanism | Separating OS (Debian) updates from broker version updates, designed to allow for greater flexibility in applying updates in the future. This infrastructural improvement optimizes the update delivery process and provides a foundation for more efficient security patching of your Broker VMs. |
| TUI Broker VM access | Securely manage your broker through a restricted Text User Interface (TUI) that replaces full shell access. You can now perform administrative tasks, networking configuration, service management, and diagnostics from a menu-driven interface across Debian-based Broker VM deployments. |
| Lean Broker VM image | Reduce your attack surface with a significantly smaller Broker VM image. The image no longer ships applet binaries and downloads them on demand at first activation. |
| Kafka SCRAM-SHA-512 authentication | Meet stricter authentication standards when you collect Apache Kafka data. The Kafka collector on Broker VM now supports SCRAM-SHA-512, alongside the existing options of SSL and SCRAM-SHA-256. |

### Connectors & Data Sources

| FEATURE | DESCRIPTION |
| --- | --- |
| Azure Event Hub Managed Identity | Choose a safer authentication method for Azure Event Hub log collection. Cortex XSIAM now supports Microsoft Entra ID managed identity alongside the existing Connection String (SAS) method. |
| Connector-aligned instances table | Find and manage your connector, data source, and integration instances without hunting through a cluttered list. The main instances table now follows the connector structure, letting you switch between an instances view and a connectors view and search across instance capabilities. |

### Cortex Agentic Assistant

| FEATURE | DESCRIPTION |
| --- | --- |
| Background diagnostics for Help Center Agent | The Help Center Agent now prompts for explicit approval before initiating long-running diagnostic actions, enabling background execution without blocking your workflow. Once approved, you can safely step away while the agent completes the run, notifies you via email upon completion, and automatically compiles findings into a summary report across all outcomes - including successful runs, failures, or manual cancellations. |
| Screen-aware assistant | Get help that understands what you are looking at instead of re-describing it. The Agentic Assistant now reads the content of supported screens as you open them and as they change, and can provides suggested prompts and insights. |
| Persistent Agentic Collaboration | Pick up investigations instantly without repeating triage steps. Issue conversations now preserve a continuous, audit-ready interaction history between human analysts and autonomous agents. |

### Cortex Gateway

| FEATURE | DESCRIPTION |
| --- | --- |
| German sovereign cloud activation | Meet German data residency obligations when you bring a tenant online. You can activate Cortex XSIAM in the Germany sovereign cloud operated with T-Systems International (TSI), so tenant data stays within that sovereign environment. |

### Dashboards & Reports

| FEATURE | DESCRIPTION |
| --- | --- |
| Interactive line widgets | Focus on specific data points by isolating a specific part of the widget timeline. You can now zoom in and out of line widgets, and display average and base lines. |
| Filtered dashboard drilldown | Move from a dashboard widget straight to the exact records behind it, without rebuilding filters by hand. When you configure a widget drilldown, you can now send users to a table view already filtered by the value they clicked and the widget's timeframe. |
| Custom report logos | Customize your reports with your own logo. You can now replace the default Palo Alto logo when creating or editing a report in the Report builder. |

### Data Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Data pipelines | Control ingestion costs by deciding what data enters Cortex XSIAM and where it lands. Data pipelines give you a visual canvas to build pipelines that filter, sample, transform, and route events across Cortex XSIAM tiers. Requires the Data Pipeline add-on. |

### Datasets

| FEATURE | DESCRIPTION |
| --- | --- |
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |
| New performance-optimized presets (V2) | Accelerate your threat investigations with faster query execution. You can now choose between speed and data consolidation depending on your workflow needs. We introduced the `network_story_v2` and `authentication_story_v2` presets to boost performance while keeping your current data structure. Because these V2 presets skip duplicate removal to run faster, they may return additional rows containing older story versions. |

