# Feature Enhancements

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/november-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-runtime
Part: 2 of 4
### General

| FEATURE | DESCRIPTION |
| --- | --- |
| Stronger password requirements | Reduce account-takeover risk with one consistent password standard across Cortex Cloud. Password fields now require at least 15 characters for people and 20 for service accounts, each with upper and lower case letters, a number, and a special character, plus a strength indicator. |
| Amazon Security Hub forwarding | Act on Cortex Cloud issues inside the security tools your team already runs. Add Amazon Security Hub as a destination in the platform notification forwarding settings, then edit or remove that integration at any time. |
| Licensing Workspace | See exactly what you are entitled to and control spend from one place. A dedicated licensing workspace in the Cortex Cloud interface brings your license details together so you can review entitlements in a single view. |
| Improved table field management | You can now select or deselect all fields in a dataset with a single action, even for tables containing more than 100 fields. These comprehensive bulk-selection options significantly reduce the manual effort required for data management and analysis, accelerating investigation workflows for complex data sources. |
| macOS Conditional Access pop-ups | Give macOS users the same real-time explanation Windows users already get when a Conditional Access Policy blocks access or requires verification. The Cortex XDR agent now shows a pop-up on the Mac, where the user can confirm the action or report that the request wasn't theirs. |
| Set report retention period | Set how long reports are retained on your tenant and keep retention aligned with your compliance policy. Choose a retention period between 1 and 365 days, or turn retention off. You can enable custom report retention at Settings > Configurations > General > Server Settings > Report Retention. If this feature is not enabled, reports are retained indefinitely. |

### Access Management

| FEATURE | DESCRIPTION |
| --- | --- |
| User group context switcher | Work with only the access context your current task needs, enforcing least privilege. Adopt a specific user group's permissions, scope, and objects, for your current task, with no need to sign in again. |
| Configurable SSO user expiration | Tighten access hygiene to match your own security policy. Administrators can now set how long an inactive single sign-on (SSO) user is retained per tenant. Expired users are fully removed. |
| SSO sign-in audit trail | Audit and troubleshoot who reached your tenant and with which permissions. Management audit logs now record every SAML single sign-on attempt, successful or failed, together with the roles granted through group-claim mapping. |
| Self-managed API keys | Create and manage your own custom API keys and enjoy self-service programmatic access. Keys you create and edit inherit your own role permissions and scope, so they can never exceed the access you already hold. Note that keys created by other users are no longer visible or accessible to you. |

### Access to Objects

| FEATURE | DESCRIPTION |
| --- | --- |
| Dataset access control | Protect your managed datasets (User, Lookup, Dataset Views, and Correlation datasets) from accidental or unauthorized changes by controlling exactly who can view, edit, and own each one. Administrators can grant Viewer or Editor access on individual user datasets to specific users, groups, or API keys, so only permitted people can query or modify the data. |
| Default object access setting | Match newly created object permissions to the way your team actually works. In Access Management, administrators can now set whether newly created objects default to Restricted or Public.NOTE: This setting currently does not apply to playbooks and scripts. |
|  |  |

### AI Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Filter AI agent events | Determine whether AI activity on your endpoints is legitimate work or an attacker's tooling. Events in the xdr_data dataset now carry an AI indication, so you can query and filter AI agent activity directly in XQL during an investigation. |
| Accurate AI asset counts | Trust your AI asset totals across dashboards and inventory. Cortex Cloud filters model assets before they reach the unified asset inventory, so the AI Security dashboard counts match what you see under All Assets. |
| MCP server inventory | Uncover the AI integration points running in your environment before they become blind spots. Cortex Cloud discovers Model Context Protocol (MCP) servers and lists them in one inventory, showing where each server runs. Beyond inventory visibility, Cortex Cloud evaluates MCP-related security posture issues and risk findings using advanced detection rules to secure your expanded AI attack surface. |
| Expanded AI platform coverage | Close visibility gaps across the AI platforms your teams build on. Cortex Cloud discovers and assesses assets in AWS Bedrock AgentCore, AWS SageMaker, and the Google Cloud Gemini Enterprise Agent Platform. |
| Inactive AI agent detection | Retire AI agents that no longer do useful work but still hold access. Cortex Cloud flags agents with no recent activity so you can review them and remove the idle ones, shrinking your attack surface. |

### API

| FEATURE | DESCRIPTION |
| --- | --- |
| Cloud onboarding APIs | Manage cloud onboarding as code instead of clicking through the interface. New APIs let you create a cloud instance end to end and retrieve its current template, so you can onboard and maintain cloud accounts programmatically across their lifecycle. The public API also supports the manual handshake onboarding flow, so you can script account connection instead of completing each account in the Cortex Cloud. |
| SSO user provisioning API | New public APIs let customers add and remove SSO users programmatically, offering a lightweight alternative for managing the user lifecycle. Added users appear immediately in the user table and can be assigned roles and groups, enabling customers to implement their own provisioning flows. |

### Application Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Single-fix CVE recommendations | Cut your remediation effort by clearing many vulnerabilities in one move. Cortex Cloud recommends the single package version upgrade that resolves the most Common Vulnerabilities and Exposures (CVEs), and shows the expected impact and an alternative when the upgrade carries operational risk. |
| Initiatives for Supply Chain attack flows | Automatically group issues from a supply chain attack into a single case using an initiative. Track your response in one place with pre-filled package, version, or vulnerability details to efficiently burn down related alerts. |
| Ready-to-merge dependency fixes | Close open source vulnerabilities without hunting down the right version yourself. For each finding, Cortex Cloud selects the safest fix version across direct and indirect dependencies and opens a merge request with the version bump, diff context, test impact, and rollback note. |
| Scan health visibility | Trust your application security coverage by seeing exactly where scanning is falling short. A Scan Health view aggregates the status of every scanner, flags problems such as empty repositories or connection errors with a specific error code, and alerts you when a scan fails. |
| Global scan configuration | Apply consistent scanning standards across every repository from a single place. Define one global scan configuration for your application security scanners, with the flexibility to customize settings for individual repositories as needed. |
| Enhanced secrets detection in Cortex CLI image scans | The Cortex CLI secrets scanner now detects an extensive set of additional credential types for image scans, helping you identify exposed secrets in container images earlier while substantially reducing scan time in CI. |

### Application Security - ASPM

| FEATURE | DESCRIPTION |
| --- | --- |
| Policy exceptions | Keep your policy results focused on the risks you actually intend to act on. Define global, rule-based exceptions—or target a single application security policy—so accepted risks and known false positives stop competing for your team's attention |
| Business units for applications | Report and enforce policy along the lines your organization is actually structured. Assign applications to a business unit, then use that unit to scope access, target policies, and filter reporting so each team sees and owns only its own risk. |
| CSV application import | Build a complete application inventory from the knowledge your organization already holds. You can now import applications and their business metadata directly from a CSV file. |
| Control application asset membership | Keep each application's risk picture accurate by controlling exactly which assets belong to it. You can now add or remove assets from an application, see why each asset is included, and revert any change from the actions history. |
| AppSec policy exceptions | Tailor application security enforcement to your environment by exempting accepted risks from policy actions. You can now create exception rules, bind them to AppSec policies, and scope policies by CI pipeline so that matching findings do not trigger the policy action. |
| Application criteria preview | Avoid mis-scoped applications before they reach your inventory. When you build an application from repository criteria, you can now preview exactly which repositories and assets those criteria match, so you can correct the rules before you save them. |

### Application Security - Supply Chain Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Code contributor accountability | Hold the right developer accountable for the code issues they introduce. You can now see which repository collaborators actually commit code, link each issue and finding back to its author, and review every contributor's role, severity breakdown, and the applications they touch. |

### Asset Inventory

| FEATURE | DESCRIPTION |
| --- | --- |
| Accurate scanned host inventory | Work from accurate asset records for the hosts your agents scan. Scan results now carry consistent asset identifiers, so each scanned host appears once in your inventory. |
| Alibaba ECS asset relations | Trace risk across your Alibaba Cloud environment by seeing how each Elastic Compute Service (ECS) instance connects to its cloud disks, network, security groups, runtime container images, and source VM image. Pivot from a VM image to the instances that use it. |
| Alibaba ECS asset card | Investigate Alibaba Cloud compute risk from a single view. The Elastic Compute Service (ECS) asset card shows instance configuration, network, and disk details alongside vulnerability, malware, secrets, compliance, and SBOM scan results, and you can run an on-demand scan from the card. |

### Asset Management

| FEATURE | DESCRIPTION |
| --- | --- |
| ServiceNow CMDB asset enrichment | Investigate with full business context by bringing your configuration management database into Cortex Cloud. Cortex Cloud correlates and ingests ServiceNow asset attributes into Cortex Cloud Assets, so each asset record carries the ownership and environment detail your teams already maintain in ServiceNow. |
| Account name enrichment | Identify which cloud account an asset belongs to across dashboards, cases, issues, and asset inventory. Cortex Cloud now populates the account name and ID for a wider range of assets. |
| OCI workload asset visibility | See your Oracle Cloud Infrastructure (OCI) workloads alongside every other asset you own. Endpoints running the agent on OCI now appear in the asset inventory using the same asset model as the rest of your environments. |
| Internal IP ranges column | See which internal networks an asset sits on while you triage it. The unified asset inventory includes an Internal IP Ranges column that displays each asset's internal IP addresses and attributed ranges. |
| Larger asset group limits | Cortex Cloud raises the previous limit of 2,000 asset groups to 5,000 asset groups, which helps large organizations that manage many cloud accounts, subsidiaries, and security teams through scope-based access control and policies. |
| Complete asset IP addresses | See every IP address linked to an asset, whichever module discovered it. Cortex Cloud adds addresses from each discovery source to the asset record instead of overwriting them, so an address found by one scanner no longer disappears when another reports. |
| Asset ownership visibility | Know who to contact the moment an asset needs attention. Cortex Cloud adds an owner field to asset records, derived automatically from cloud tags and ServiceNow configuration management database (CMDB) fields, and lets you filter and sort the asset inventory by owner. |

### Attack Surface Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Proactive Adversary Detection | Go beyond product fingerprinting to proactively uncover threats and anomalies in exposed web assets. New detections identify unauthorized script injections, Magecart skimmers, suspicious form destinations, and other indicators of compromised payment and login workflows. |
| Expanded Healthcare Coverage | Detection coverage for several healthcare and medical record platforms, including OpenMRS, Orthanc Server, GNU Health, Bahmni, dcm4chee, and more to identify exposed instances and prevent unauthorized access to sensitive patient data. |

### Automations

| FEATURE | DESCRIPTION |
| --- | --- |
| Automation error logs | Pinpoint why an automation failed with a clear record of every error. Automation runs now capture error detail, so you can review the cause of each failure directly. |
| Prioritized Playbook Execution | Ensure your most critical response playbooks run first. You can now assign execution priorities directly within your automation rules. High-priority workflows now jump to the head of the queue, eliminating execution delays during traffic spikes. |

### Broker VM

**Version 33.0.53 (reboot required)**

For more information on maintenance releases, see [Maintenance Releases](../../maintenance-releases.md).

| FEATURE | DESCRIPTION |
| --- | --- |
| Improved Broker VM upgrade mechanism | Separating OS (Debian) updates from broker version updates, designed to allow for greater flexibility in applying updates in the future. This infrastructural improvement optimizes the update delivery process and provides a foundation for more efficient security patching of your Broker VMs. |
| TUI Broker VM access | Securely manage your broker through a restricted Text User Interface (TUI) that replaces full shell access. You can now perform administrative tasks, networking configuration, service management, and diagnostics from a menu-driven interface across Debian-based Broker VM deployments. |
| Lean Broker VM image | Reduce your attack surface with a significantly smaller Broker VM image. The image no longer ships applet binaries and downloads them on demand at first activation. |
| Kafka SCRAM-SHA-512 authentication | Meet stricter authentication standards when you collect Apache Kafka data. The Kafka collector on Broker VM now supports SCRAM-SHA-512, alongside the existing options of SSL and SCRAM-SHA-256. |

### CDR

| FEATURE | DESCRIPTION |
| --- | --- |
| Unified cloud investigation | Understand a cloud attack as a single story. Related cloud issues group into one case, and a redesigned investigation view brings together a graph, a timeline, log exploration, and posture and risk context. |

