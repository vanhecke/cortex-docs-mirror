# Feature Enhancements
Applies to: DSPM
src: cortex-data-security/readme/features-2026/november-2026/feature-enhancements

These enhancements provide new and improved capabilities.

### General

| FEATURE | DESCRIPTION |
|---|---|
| Stronger password requirements | Reduce account-takeover risk with one consistent password standard across Cortex Cloud. Password fields now require at least 15 characters for people and 20 for service accounts, each with upper and lower case letters, a number, and a special character, plus a strength indicator. |
| Amazon Security Hub forwarding | Act on Cortex Cloud issues inside the security tools your team already runs. Add Amazon Security Hub as a destination in the platform notification forwarding settings, then edit or remove that integration at any time. |
| Improved table field management | You can now select or deselect all fields in a dataset with a single action, even for tables containing more than 100 fields. These comprehensive bulk-selection options significantly reduce the manual effort required for data management and analysis, accelerating investigation workflows for complex data sources. |
| Set report retention period | Set how long reports are retained on your tenant and keep retention aligned with your compliance policy. Choose a retention period between 1 and 365 days, or turn retention off. NOTE: This feature is enabled by default for main tenants in Multi-Tenant/MSSP deployments, that are created after November 22, 2026. For all other tenants, you can enable custom report retention at Settings > Configurations > General > Server Settings > Report Retention. If this feature is not enabled, reports are retained indefinitely.
|

### Access Management

| FEATURE | DESCRIPTION |
|---|---|
| User group context switcher | Work with only the access context your current task needs, enforcing least privilege. Adopt a specific user group's permissions, scope, and objects, for your current task, with no need to sign in again. |
| SSO sign-in audit trail | Audit and troubleshoot who reached your tenant and with which permissions. Management audit logs now record every SAML single sign-on attempt, successful or failed, together with the roles granted through group-claim mapping. |
| Self-managed API keys | Create and manage your own custom API keys and enjoy self-service programmatic access. Keys you create and edit inherit your own role permissions and scope, so they can never exceed the access you already hold. Note that keys created by other users are no longer visible or accessible to you. |
| Configurable SSO user expiration | Tighten access hygiene to match your own security policy. Administrators can now set how long an inactive single sign-on (SSO) user is retained per tenant. Expired users are fully removed. |

### Access to Objects

| FEATURE | DESCRIPTION |
|---|---|
| Dataset access control | Protect your managed datasets (User, Lookup, Dataset Views, and Correlation datasets) from accidental or unauthorized changes by controlling exactly who can view, edit, and own each one. Administrators can grant Viewer or Editor access on individual user datasets to specific users, groups, or API keys, so only permitted people can query or modify the data. |
| Default object access setting | Match newly created object permissions to the way your team actually works. In Access Management, administrators can now set whether newly created objects default to Restricted or Public. NOTE: This setting currently does not apply to playbooks and scripts.
|

### AI Security

| FEATURE | DESCRIPTION |
|---|---|
| Accurate AI asset counts | Trust your AI asset totals across dashboards and inventory. Cortex Cloud filters model assets before they reach the unified asset inventory, so the AI Security dashboard counts match what you see under All Assets. |
| MCP server inventory | Uncover the AI integration points running in your environment before they become blind spots. Cortex Cloud discovers Model Context Protocol (MCP) servers and lists them in one inventory, showing where each server runs. Beyond inventory visibility, Cortex Cloud evaluates MCP-related security posture issues and risk findings using advanced detection rules to secure your expanded AI attack surface. |
| Expanded AI platform coverage | Close visibility gaps across the AI platforms your teams build on. Cortex Cloud discovers and assesses assets in AWS Bedrock AgentCore, AWS SageMaker, and the Google Cloud Gemini Enterprise Agent Platform. |
| Inactive AI agent detection | Retire AI agents that no longer do useful work but still hold access. Cortex Cloud flags agents with no recent activity so you can review them and remove the idle ones, shrinking your attack surface. |

### API

| FEATURE | DESCRIPTION |
|---|---|
| Cloud onboarding APIs | Manage cloud onboarding as code instead of clicking through the interface. New APIs let you create a cloud instance end to end and retrieve its current template, so you can onboard and maintain cloud accounts programmatically across their lifecycle. The public API also supports the manual handshake onboarding flow, so you can script account connection instead of completing each account in the Cortex Cloud. |
| SSO user provisioning API | New public APIs let customers add and remove SSO users programmatically, offering a lightweight alternative for managing the user lifecycle. Added users appear immediately in the user table and can be assigned roles and groups, enabling customers to implement their own provisioning flows. |

### Asset Management

| FEATURE | DESCRIPTION |
|---|---|
| ServiceNow CMDB asset enrichment | Investigate with full business context by bringing your configuration management database into Cortex Cloud. Cortex Cloud correlates and ingests ServiceNow asset attributes into Cortex Cloud Assets, so each asset record carries the ownership and environment detail your teams already maintain in ServiceNow. |
| Account name enrichment | Identify which cloud account an asset belongs to across dashboards, cases, issues, and asset inventory. Cortex Cloud now populates the account name and ID for a wider range of assets. |
| Internal IP ranges column | See which internal networks an asset sits on while you triage it. The unified asset inventory includes an Internal IP Ranges column that displays each asset's internal IP addresses and attributed ranges. |
| Larger asset group limits | Cortex Cloud raises the previous limit of 2,000 asset groups to 5,000 asset groups, which helps large organizations that manage many cloud accounts, subsidiaries, and security teams through scope-based access control and policies. |
| Complete asset IP addresses | See every IP address linked to an asset, whichever module discovered it. Cortex Cloud adds addresses from each discovery source to the asset record instead of overwriting them, so an address found by one scanner no longer disappears when another reports. |
| Asset ownership visibility | Know who to contact the moment an asset needs attention. Cortex Cloud adds an owner field to asset records, derived automatically from cloud tags and ServiceNow configuration management database (CMDB) fields, and lets you filter and sort the asset inventory by owner. |

### Automations

| FEATURE | DESCRIPTION |
|---|---|
| Automation error logs | Pinpoint why an automation failed with a clear record of every error. Automation runs now capture error detail, so you can review the cause of each failure directly. |
| Prioritized Playbook Execution | Ensure your most critical response playbooks run first. You can now assign execution priorities directly within your automation rules. High-priority workflows now jump to the head of the queue, eliminating execution delays during traffic spikes. |

### Broker VM

**Version 33.0.53 (reboot required)**

For more information on maintenance releases, see [Maintenance Releases](https://github.com/PaloAltoNetworks/cortex-documentation/tree/gitbook-release/release-notes/cortex-data-security/maintenance-releases/maintenance-releases.md).

| FEATURE | DESCRIPTION |
|---|---|
| Improved Broker VM upgrade mechanism | Separating OS (Debian) updates from broker version updates, designed to allow for greater flexibility in applying updates in the future. This infrastructural improvement optimizes the update delivery process and provides a foundation for more efficient security patching of your Broker VMs. |
| TUI Broker VM access | Securely manage your broker through a restricted Text User Interface (TUI) that replaces full shell access. You can now perform administrative tasks, networking configuration, service management, and diagnostics from a menu-driven interface across Debian-based Broker VM deployments. |
| Lean Broker VM image | Reduce your attack surface with a significantly smaller Broker VM image. The image no longer ships applet binaries and downloads them on demand at first activation. |

### Cloud Onboarding

| FEATURE | DESCRIPTION |
|---|---|
| CloudFormation outpost deployment for AWS | If you prefer to deploy AWS outposts with infrastructure-as-code (IaC), you now have that option. In addition to the existing deployment flow, the outpost wizard now supports CloudFormation and Terraform. With CloudFormation, you can also launch the stack directly in the AWS Console and track deployment status from the wizard. |
| See what changed in onboarding templates | When a new version of a cloud onboarding template is available, you can now open a linked release note that explains what changed in the Terraform template, so you know what an update includes before you deploy it. |
| Outpost deployment control and customization | Custom outpost onboarding and Bring Your Own Network (BYON) outpost onboarding are now generally available. Previously, these features were available on a limited basis.
You can:

- Deploy a standard outpost on one or more regions.

- Deploy a custom outpost that fits your network and identity requirements: - Select one or more regions. - Set egress routing to Off for isolated environments with no outbound internet, - On Azure, choose whether Cortex Cloud creates the application registration or you supply your own.

|
| Least-privilege Azure onboarding | Shrink the footprint Cortex Cloud creates in your Azure tenant to only what your selected capability needs. When you onboard with cloud security posture management alone, Cortex Cloud no longer deploys per-subscription resource groups, policy assignments, or the managed identity that supports them. |
| Outpost update indicator | The All Outposts table now displays an update available chip beside the status of any outpost running a version older than your tenant. This gives whoever maintains the outpost a clear signal that an upgrade is required. |
| One-step Azure onboarding | Connect an Azure subscription, management group, or tenant without preparing identities in Azure beforehand. A single template now creates the Cortex Cloud service principal when none exists, reuses it when one does, and provisions the remaining resources in the same apply. Manual creation of the service principal remains available. |
| Phased and scoped cloud onboarding | Control your cloud security spend by deciding what to scan, and when, during onboarding. You can now separate granting cloud access from the decision to start scanning: choose to provision only the permissions for your selected security capabilities, and leave your security team to turn scanning on later when they are ready. You can also scope the most cost-sensitive capabilities to only the accounts that matter to you, choosing specific accounts when you onboard Data Security Posture Management (DSPM) and Agentless Disk Scanning (ADS) rather than covering an entire cloud organization, in addition to the account scoping already available for Discovery. |
| AWS organizational unit targeting | Control exactly which parts of your AWS organization receive Cortex platform roles. AWS organization templates include a deployment target parameter, so you can create onboarding roles in the accounts within selected organizational units (OUs) rather than across every account in the organization. |
| Cloud discovery engine optimizations | Cloud discovery engine optimizations now include:

- Cleaner cloud discovery results: Focus on the cloud discovery problems that actually need your attention. When a service is turned off across your whole organization, Cortex Cloud records those failures as informational, hides them by default, and leaves your discovery status unaffected.

- Blocked service discovery errors: See exactly where your own cloud policies stop Cortex Cloud from scanning. When a service is blocked in a region, account, or organization, Cortex Cloud raises a distinct error in the side panel Errors tab and reflects it in the discovery status.

- Improved regional discovery results: Spend less time chasing errors that are not real problems. Cortex Cloud discovery now recognizes when a service is unavailable in a configured region and stops reporting those calls as connector failures.

|

### Compliance

| FEATURE | DESCRIPTION |
|---|---|
| Compliance experience enhancements | Enhance your compliance management experience by organizing your custom controls into categories and sub-categories within a standard and reviewing all the standards from a list view. |
| Scoped compliance access control | Keep compliance data segmented by team or business unit so each user sees only the assets they are entitled to. Scope-Based Access Control (SBAC) now applies across compliance dashboards, assessment profiles, assessment results, and reports, including the compliance API. |
| Detailed compliance report exports | Act on compliance gaps directly from your reports. The compliance PDF now breaks results down to each control and rule, showing control score, rule severity, asset pass/fail status, sample failing assets, and remediation steps, and the CSV adds organization, rule description, and status. |
| Clearer compliance assessment results | Focus on compliance results that reflect your actual posture. Assessment pages, reports, and exports now show only Passed and Failed statuses for standards, controls, and rules. |

### Connectors & Data Sources

| FEATURE | DESCRIPTION |
|---|---|
| Azure Event Hub Managed Identity | Choose a safer authentication method for Azure Event Hub log collection. Cortex Cloud now supports Microsoft Entra ID managed identity alongside the existing Connection String (SAS) method. |
| Connector-aligned instances table | Find and manage your connector, data source, and integration instances without hunting through a cluttered list. The main instances table now follows the connector structure, letting you switch between an instances view and a connectors view and search across instance capabilities. |

### Connectors and Data Sources

| FEATURE | DESCRIPTION |
|---|---|
| Connector-aligned instances table | Find and manage your connector, data source, and integration instances without hunting through a cluttered list. The main instances table now follows the connector structure, letting you switch between an instances view and a connectors view and search across instance capabilities. |

### Cortex Agentic Assistant

| FEATURE | DESCRIPTION |
|---|---|
| Frontier AI, Now Globally Available | Top-tier AI is now available to Cortex customers worldwide. Whether you are replacing legacy models or introducing agentic automation for the first time, Cortex now brings the world's most advanced LLMs directly to your SOC. Drive sharper reasoning, |
| Screen-aware assistant | Get help that understands what you are looking at instead of re-describing it. The Agentic Assistant now reads the content of supported screens as you open them and as they change, and can provides suggested prompts and insights. |
| Persistent Agentic collaboration | Pick up investigations instantly without repeating triage steps. Issue conversations now preserve a continuous, audit-ready interaction history between human analysts and autonomous agents. |
| Background diagnostics for Help Center Agent | The Help Center Agent now prompts for explicit approval before initiating long-running diagnostic actions, enabling background execution without blocking your workflow. Once approved, you can safely step away while the agent completes the run, notifies you via email upon completion, and automatically compiles findings into a summary report across all outcomes - including successful runs, failures, or manual cancellations. |
| Agents with Enterprise Knowledge | Make AI agents experts in your environment. Connect Google Drive, Confluence, or upload SOPs and documentation so agents understand your organization's workflows so they can tailor investigations and response actions to your organization’s practices. |

### CSPM

| FEATURE | DESCRIPTION |
|---|---|
| Automatic migration of OOTB config cloud security rules from RQL to XQL | We are automatically converting all out-of-the-box config cloud security rules from RQL to XQL. No action is required on your part to trigger this update. Please note that following this migration, you may observe a fluctuation (an increase or decrease) in the volume of reported issues within your tenant. This is expected behavior and will vary based on your specific cloud asset and account configurations. |
| Convert migrated custom cloud security rules to native XQL | Use the new "Convert Migrated Custom Rules to XQL" action in the Upgrade Helper to seamlessly update custom cloud security rules migrated from Prisma Cloud to Cortex Cloud to native Cortex Cloud XQL. Previously, rules migrated using the Upgrade Helper tool relied on Cortex RQL query logic. This action updates the underlying query logic from RQL to XQL while leaving all other existing rule parameters unchanged. |
| Keep informational rule severity | Control which config rule findings demand your attention by assigning them Informational severity. You can now create, clone, or edit config rules, both out-of-the-box and custom, and keep Informational as the severity. |

### Data Classification

| FEATURE | DESCRIPTION |
|---|---|
| Custom classification topics | Generate custom, context-aware classification topics directly from uploaded documents to align data classification with business terminology without manual rule creation. |
| Occurrence thresholds in profiles | Cut false positives by targeting only the assets that hold sensitive data in volume. When you build a data profile, set a minimum number of occurrences for a data pattern, such as an email address appearing more than 20 times. |

### Data Security

| FEATURE | DESCRIPTION |
|---|---|
| Data Detection and Response Dashboard | See where your sensitive data is exposed and which risks need attention first, all in one place. A Data Detection and Response (DDR) dashboard summarizes data security posture findings so you can track risk trends and prioritize follow-up. |
| Scan coverage metrics | Know how much of your data was actually scanned. Buckets and volumes report total objects, objects eligible for scanning, and objects successfully scanned, while databases report coverage at the asset level rather than per object. |
| Snowflake data coverage | Bring your Snowflake data under the same posture checks as the rest of your estate. Cortex Cloud connects to Snowflake so you can discover and review the data stored there from one place. |
| MongoDB access remediation guidance | Fix MongoDB onboarding permission problems yourself instead of raising a support case. When Cortex Cloud reports missing access for your MongoDB organization, it now shows the steps needed to restore the required permissions. |
| Pattern access investigation | Trace exactly who can reach your most sensitive data patterns. From the data pattern inventory, open a pattern to see the assets that contain it and the identities with access, then drill into any single asset or identity. |
| Unified DLP policy inventory | See every data loss prevention (DLP) policy across your providers in one inventory. Policies from Cortex Endpoint DLP and Microsoft Purview appear in the same list, and you can open any policy to review its rules, channels, data profiles, and the users and groups it covers. |
| Refreshed data security interface | Work across your data security posture in one consistent interface. The Data Patterns Inventory, data profile details, and the Create Data Pattern flow now follow the same layout, controls, and visual language as the rest of Cortex Cloud. |
| Refreshed data security pages | Navigate data security configuration with a consistent look and feel across Cortex Cloud. The data patterns, data profiles, and global settings pages now match the updated platform design. |
| Current data protection tables | Trust that your data protection tables show your latest changes. After you save or cancel a data pattern or data profile, the table refreshes automatically while still loading quickly when you return to it. |
| Phishing analysis for Saas | URL reputation lookups now enrich SaaS threat detections with known-malicious verdicts, and administrators can disable this inspection under Settings > Configuration > Cortex Analytics > Enable phishing analysis for SaaS. Currently only for Microsoft Teams. |

### Datasets

| FEATURE | DESCRIPTION |
|---|---|
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |

### Identity Security

| FEATURE | DESCRIPTION |
|---|---|
| Identity security dashboard | See the state of your identity security posture at a glance instead of assembling it from separate views. A new dashboard brings identity risk, coverage, and outstanding issues together in one place, so you can decide where to focus first. |
| AI service permission visibility | Control who can reach the AI services running in your cloud environments. Cortex Cloud now maps AI infrastructure across AWS, Azure, and Google Cloud into the access graph and access table, so you can see which identities can invoke, manage, or read from those resources. |
| Unused permissions metric | Right-size over-privileged identities using evidence rather than guesswork. A new unused permissions percentage shows how much of the access granted to a non-human identity or group went unused over the past 90 days, and you can sort and filter your inventory by it. |
| More cloud secrets tracked | Close the blind spots where long-lived credentials sit unnoticed in your cloud accounts. Your non-human identity inventory now covers Azure Active Directory client secrets, Azure storage account keys, Azure Key Vault secrets, SSH keys in Azure and Google Cloud, and Google Secret Manager versions. |
| Wider SaaS identity coverage | Gain visibility into identities across a far wider software as a service (SaaS) estate. Identity inventory now covers approximately 70 additional SaaS applications, so you can review their accounts and permissions alongside the services you already monitor. |
| Wider AWS resource coverage | See which AWS resources your cloud identities actually use. Cloud audit events now identify the target resource across a wider range of AWS API activity, giving least-privilege reviews more complete last-access data. |
| Okta group relationships | Trace Okta access through group membership when you investigate an identity. You can now see which groups an Okta user belongs to and which users belong to each Okta group, directly on the identity's Relationships tab. |
| Sensitive data access visibility | Prioritize the identities that put your sensitive data at risk. Sensitive data access columns now appear across the human, non-human, group, and policy inventories, and you can sort and filter on them in the Access table. |
| Evidence-backed permission recommendations | Right-size over-permissioned cloud identities with confidence in each recommendation. Least privilege access now draws on AWS IAM Access Advisor alongside observed activity, and a new Source column shows which evidence supports keeping or removing each action. |

### Investigation & Response

| FEATURE | DESCRIPTION |
|---|---|
| Identity Security dashboard | Prioritize identity risk across your cloud, SaaS, and on-premises environments from a single view. The Identity Security dashboard ranks your highest-risk identities by case severity and shows open case trends alongside conditional access attempt outcomes. |

### XQL

| FEATURE | DESCRIPTION |
|---|---|
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
| XQL export format options | Get query results into your downstream tools without manual conversion. When you export XQL results, you can now choose JSON or TSV output and apply GZIP compression. Very large result sets compress automatically so the download completes reliably. |
| XQL autocomplete control | Build multi-line queries without fighting the suggestion menu. A new server setting lets you accept Cortex Query Language (XQL) autocomplete suggestions with Tab only, so Enter inserts a new line instead of a suggestion. |
| New Math Functions in XQL | Accelerate your investigations and reduce manual errors with our expanded XQL math toolkit. New functions like max_by and min_by eliminate follow-up searches by returning peak records instantly, while tanh normalizes unbounded counts so outliers cannot dominate rankings. Additionally, tools like atan2 calculate true bearings from two values rather than simple ratios. To enable these advanced calculations directly within your initial query, we have added 13 new math functions to XQL across three categories: • Selection: max_by, min_by • Hyperbolic: sinh, cosh, tanh, coth, sech, csch • Inverse: asinh, acosh, atanh, atan, atan2
|
