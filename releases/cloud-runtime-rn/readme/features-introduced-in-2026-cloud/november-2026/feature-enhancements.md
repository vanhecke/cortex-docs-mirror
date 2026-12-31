# Feature Enhancements
Applies to: CLOUD CLOUD-RT
src: cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/november-2026/feature-enhancements

These enhancements provide new and improved capabilities.

### General

| FEATURE | DESCRIPTION |
|---|---|
| Stronger password requirements | Reduce account-takeover risk with one consistent password standard across Cortex Cloud. Password fields now require at least 15 characters for people and 20 for service accounts, each with upper and lower case letters, a number, and a special character, plus a strength indicator. |
| Amazon Security Hub forwarding | Act on Cortex Cloud issues inside the security tools your team already runs. Add Amazon Security Hub as a destination in the platform notification forwarding settings, then edit or remove that integration at any time. |
| Licensing Workspace | See exactly what you are entitled to and control spend from one place. A dedicated licensing workspace in the Cortex Cloud interface brings your license details together so you can review entitlements in a single view. |
| Improved table field management | You can now select or deselect all fields in a dataset with a single action, even for tables containing more than 100 fields. These comprehensive bulk-selection options significantly reduce the manual effort required for data management and analysis, accelerating investigation workflows for complex data sources. |
| macOS Conditional Access pop-ups | Give macOS users the same real-time explanation Windows users already get when a Conditional Access Policy blocks access or requires verification. The Cortex XDR agent now shows a pop-up on the Mac, where the user can confirm the action or report that the request wasn't theirs. |
| Set report retention period | Set how long reports are retained on your tenant and keep retention aligned with your compliance policy. Choose a retention period between 1 and 365 days, or turn retention off. You can enable custom report retention at Settings > Configurations > General > Server Settings > Report Retention. If this feature is not enabled, reports are retained indefinitely. |

### Access Management

| FEATURE | DESCRIPTION |
|---|---|
| User group context switcher | Work with only the access context your current task needs, enforcing least privilege. Adopt a specific user group's permissions, scope, and objects, for your current task, with no need to sign in again. |
| Configurable SSO user expiration | Tighten access hygiene to match your own security policy. Administrators can now set how long an inactive single sign-on (SSO) user is retained per tenant. Expired users are fully removed. |
| SSO sign-in audit trail | Audit and troubleshoot who reached your tenant and with which permissions. Management audit logs now record every SAML single sign-on attempt, successful or failed, together with the roles granted through group-claim mapping. |
| Self-managed API keys | Create and manage your own custom API keys and enjoy self-service programmatic access. Keys you create and edit inherit your own role permissions and scope, so they can never exceed the access you already hold. Note that keys created by other users are no longer visible or accessible to you. |

### Access to Objects

| FEATURE | DESCRIPTION |
|---|---|
| Dataset access control | Protect your managed datasets (User, Lookup, Dataset Views, and Correlation datasets) from accidental or unauthorized changes by controlling exactly who can view, edit, and own each one. Administrators can grant Viewer or Editor access on individual user datasets to specific users, groups, or API keys, so only permitted people can query or modify the data. |
| Default object access setting | Match newly created object permissions to the way your team actually works. In Access Management, administrators can now set whether newly created objects default to Restricted or Public. NOTE: This setting currently does not apply to playbooks and scripts.
|

### AI Security

| FEATURE | DESCRIPTION |
|---|---|
| Filter AI agent events | Determine whether AI activity on your endpoints is legitimate work or an attacker's tooling. Events in the xdr\_data dataset now carry an AI indication, so you can query and filter AI agent activity directly in XQL during an investigation. |
| Accurate AI asset counts | Trust your AI asset totals across dashboards and inventory. Cortex Cloud filters model assets before they reach the unified asset inventory, so the AI Security dashboard counts match what you see under All Assets. |
| MCP server inventory | Uncover the AI integration points running in your environment before they become blind spots. Cortex Cloud discovers Model Context Protocol (MCP) servers and lists them in one inventory, showing where each server runs. Beyond inventory visibility, Cortex Cloud evaluates MCP-related security posture issues and risk findings using advanced detection rules to secure your expanded AI attack surface. |
| Expanded AI platform coverage | Close visibility gaps across the AI platforms your teams build on. Cortex Cloud discovers and assesses assets in AWS Bedrock AgentCore, AWS SageMaker, and the Google Cloud Gemini Enterprise Agent Platform. |
| Inactive AI agent detection | Retire AI agents that no longer do useful work but still hold access. Cortex Cloud flags agents with no recent activity so you can review them and remove the idle ones, shrinking your attack surface. |

### API

| FEATURE | DESCRIPTION |
|---|---|
| Cloud onboarding APIs | Manage cloud onboarding as code instead of clicking through the interface. New APIs let you create a cloud instance end to end and retrieve its current template, so you can onboard and maintain cloud accounts programmatically across their lifecycle. The public API also supports the manual handshake onboarding flow, so you can script account connection instead of completing each account in the Cortex Cloud. |
| SSO user provisioning API | New public APIs let customers add and remove SSO users programmatically, offering a lightweight alternative for managing the user lifecycle. Added users appear immediately in the user table and can be assigned roles and groups, enabling customers to implement their own provisioning flows. |

### Application Security

| FEATURE | DESCRIPTION |
|---|---|
| Single-fix CVE recommendations | Cut your remediation effort by clearing many vulnerabilities in one move. Cortex Cloud recommends the single package version upgrade that resolves the most Common Vulnerabilities and Exposures (CVEs), and shows the expected impact and an alternative when the upgrade carries operational risk. |
| Initiatives for Supply Chain attack flows | Automatically group issues from a supply chain attack into a single case using an initiative. Track your response in one place with pre-filled package, version, or vulnerability details to efficiently burn down related alerts. |
| Ready-to-merge dependency fixes | Close open source vulnerabilities without hunting down the right version yourself. For each finding, Cortex Cloud selects the safest fix version across direct and indirect dependencies and opens a merge request with the version bump, diff context, test impact, and rollback note. |
| Scan health visibility | Trust your application security coverage by seeing exactly where scanning is falling short. A Scan Health view aggregates the status of every scanner, flags problems such as empty repositories or connection errors with a specific error code, and alerts you when a scan fails. |
| Global scan configuration | Apply consistent scanning standards across every repository from a single place. Define one global scan configuration for your application security scanners, with the flexibility to customize settings for individual repositories as needed. |
| Enhanced secrets detection in Cortex CLI image scans | The Cortex CLI secrets scanner now detects an extensive set of additional credential types for image scans, helping you identify exposed secrets in container images earlier while substantially reducing scan time in CI. |

### Application Security - ASPM

| FEATURE | DESCRIPTION |
|---|---|
| Policy exceptions | Keep your policy results focused on the risks you actually intend to act on. Define global, rule-based exceptions—or target a single application security policy—so accepted risks and known false positives stop competing for your team's attention |
| Business units for applications | Report and enforce policy along the lines your organization is actually structured. Assign applications to a business unit, then use that unit to scope access, target policies, and filter reporting so each team sees and owns only its own risk. |
| CSV application import | Build a complete application inventory from the knowledge your organization already holds. You can now import applications and their business metadata directly from a CSV file. |
| Control application asset membership | Keep each application's risk picture accurate by controlling exactly which assets belong to it. You can now add or remove assets from an application, see why each asset is included, and revert any change from the actions history. |
| AppSec policy exceptions | Tailor application security enforcement to your environment by exempting accepted risks from policy actions. You can now create exception rules, bind them to AppSec policies, and scope policies by CI pipeline so that matching findings do not trigger the policy action. |
| Application criteria preview | Avoid mis-scoped applications before they reach your inventory. When you build an application from repository criteria, you can now preview exactly which repositories and assets those criteria match, so you can correct the rules before you save them. |

### Application Security - Supply Chain Security

| FEATURE | DESCRIPTION |
|---|---|
| Code contributor accountability | Hold the right developer accountable for the code issues they introduce. You can now see which repository collaborators actually commit code, link each issue and finding back to its author, and review every contributor's role, severity breakdown, and the applications they touch. |

### Asset Inventory

| FEATURE | DESCRIPTION |
|---|---|
| Accurate scanned host inventory | Work from accurate asset records for the hosts your agents scan. Scan results now carry consistent asset identifiers, so each scanned host appears once in your inventory. |
| Alibaba ECS asset relations | Trace risk across your Alibaba Cloud environment by seeing how each Elastic Compute Service (ECS) instance connects to its cloud disks, network, security groups, runtime container images, and source VM image. Pivot from a VM image to the instances that use it. |
| Alibaba ECS asset card | Investigate Alibaba Cloud compute risk from a single view. The Elastic Compute Service (ECS) asset card shows instance configuration, network, and disk details alongside vulnerability, malware, secrets, compliance, and SBOM scan results, and you can run an on-demand scan from the card. |

### Asset Management

| FEATURE | DESCRIPTION |
|---|---|
| ServiceNow CMDB asset enrichment | Investigate with full business context by bringing your configuration management database into Cortex Cloud. Cortex Cloud correlates and ingests ServiceNow asset attributes into Cortex Cloud Assets, so each asset record carries the ownership and environment detail your teams already maintain in ServiceNow. |
| Account name enrichment | Identify which cloud account an asset belongs to across dashboards, cases, issues, and asset inventory. Cortex Cloud now populates the account name and ID for a wider range of assets. |
| OCI workload asset visibility | See your Oracle Cloud Infrastructure (OCI) workloads alongside every other asset you own. Endpoints running the agent on OCI now appear in the asset inventory using the same asset model as the rest of your environments. |
| Internal IP ranges column | See which internal networks an asset sits on while you triage it. The unified asset inventory includes an Internal IP Ranges column that displays each asset's internal IP addresses and attributed ranges. |
| Larger asset group limits | Cortex Cloud raises the previous limit of 2,000 asset groups to 5,000 asset groups, which helps large organizations that manage many cloud accounts, subsidiaries, and security teams through scope-based access control and policies. |
| Complete asset IP addresses | See every IP address linked to an asset, whichever module discovered it. Cortex Cloud adds addresses from each discovery source to the asset record instead of overwriting them, so an address found by one scanner no longer disappears when another reports. |
| Asset ownership visibility | Know who to contact the moment an asset needs attention. Cortex Cloud adds an owner field to asset records, derived automatically from cloud tags and ServiceNow configuration management database (CMDB) fields, and lets you filter and sort the asset inventory by owner. |

### Attack Surface Management

| FEATURE | DESCRIPTION |
|---|---|
| Proactive Adversary Detection | Go beyond product fingerprinting to proactively uncover threats and anomalies in exposed web assets. New detections identify unauthorized script injections, Magecart skimmers, suspicious form destinations, and other indicators of compromised payment and login workflows. |
| Expanded Healthcare Coverage | Detection coverage for several healthcare and medical record platforms, including OpenMRS, Orthanc Server, GNU Health, Bahmni, dcm4chee, and more to identify exposed instances and prevent unauthorized access to sensitive patient data. |

### Automations

| FEATURE | DESCRIPTION |
|---|---|
| Automation error logs | Pinpoint why an automation failed with a clear record of every error. Automation runs now capture error detail, so you can review the cause of each failure directly. |
| Prioritized Playbook Execution | Ensure your most critical response playbooks run first. You can now assign execution priorities directly within your automation rules. High-priority workflows now jump to the head of the queue, eliminating execution delays during traffic spikes. |

### Broker VM

**Version 33.0.53 (reboot required)**

For more information on maintenance releases, see [Maintenance Releases](../../maintenance-releases.md).

| FEATURE | DESCRIPTION |
|---|---|
| Improved Broker VM upgrade mechanism | Separating OS (Debian) updates from broker version updates, designed to allow for greater flexibility in applying updates in the future. This infrastructural improvement optimizes the update delivery process and provides a foundation for more efficient security patching of your Broker VMs. |
| TUI Broker VM access | Securely manage your broker through a restricted Text User Interface (TUI) that replaces full shell access. You can now perform administrative tasks, networking configuration, service management, and diagnostics from a menu-driven interface across Debian-based Broker VM deployments. |
| Lean Broker VM image | Reduce your attack surface with a significantly smaller Broker VM image. The image no longer ships applet binaries and downloads them on demand at first activation. |
| Kafka SCRAM-SHA-512 authentication | Meet stricter authentication standards when you collect Apache Kafka data. The Kafka collector on Broker VM now supports SCRAM-SHA-512, alongside the existing options of SSL and SCRAM-SHA-256. |

### CDR

| FEATURE | DESCRIPTION |
|---|---|
| Unified cloud investigation | Understand a cloud attack as a single story. Related cloud issues group into one case, and a redesigned investigation view brings together a graph, a timeline, log exploration, and posture and risk context. |

### Cloud Onboarding

| FEATURE | DESCRIPTION |
|---|---|
| CloudFormation outpost deployment for AWS | If you prefer to deploy AWS outposts with infrastructure-as-code (IaC), you now have that option. In addition to the existing deployment flow, the outpost wizard now supports CloudFormation and Terraform. With CloudFormation, you can also launch the stack directly in the AWS Console and track deployment status from the wizard. |
| Near real-time workload scanning | Reduce the blind window on newly created cloud VMs by scanning them within minutes of creation. Agentless scanning now picks up new instances from cloud activity events and queues them immediately, instead of waiting for the next discovery cycle. This capability is currently supported for AWS and GCP; other cloud providers are not supported at this time. To use this feature, ensure that your cloud audit logs onboarded, as the cloud activity events used to detect newly created instances are collected from these logs. |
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
| Alibaba Cloud disk scanning | Extend your workload visibility to Alibaba Cloud. Agentless Disk Scanning (ADS) supports Alibaba Cloud as a provider, so you can review scan coverage and disk findings for Alibaba workloads in the same views you already use for other clouds. |
| Cloud discovery engine optimizations | Cloud discovery engine optimizations now include:

- Cleaner cloud discovery results: Focus on the cloud discovery problems that actually need your attention. When a service is turned off across your whole organization, Cortex Cloud records those failures as informational, hides them by default, and leaves your discovery status unaffected.

- Blocked service discovery errors: See exactly where your own cloud policies stop Cortex Cloud from scanning. When a service is blocked in a region, account, or organization, Cortex Cloud raises a distinct error in the side panel Errors tab and reflects it in the discovery status.

- Improved regional discovery results: Spend less time chasing errors that are not real problems. Cortex Cloud discovery now recognizes when a service is unavailable in a configured region and stops reporting those calls as connector failures.

|

### Code-to-Cloud

| FEATURE | DESCRIPTION |
|---|---|
| Clearer container image traceability | Trace a running container back to the pipeline that built it without navigating intermediate layers. Cortex Cloud now links pipelines directly to registry and runtime images by image digest, and the code-to-cloud tab and issue side panel graphs reflect these direct relationships. |

### Compliance

| FEATURE | DESCRIPTION |
|---|---|
| Agentless FIM policy scoping | Close compliance gaps on cloud virtual machines that cannot take an agent. Target File Integrity Monitoring (FIM) policies at agentless cloud VM instances from a new Agentless tab in the policy wizard, reusing the filters and rule groups you already apply to endpoints. |
| Expanded CIS Docker coverage | Strengthen container compliance with broader CIS Docker Benchmark v1.7 coverage. Six new rules check for sshd running inside containers, unnecessary open ports, exposed host devices, mounted Docker sockets, image sprawl, and container sprawl. |
| Container Image Compliance Across Scanning Modes | Registry scans now evaluate stored images against CIS Docker Benchmark build-practice controls, including running as a non-root user, defining a health check, and avoiding setuid or setgid binaries, and raise a compliance finding for each violation. The Kubernetes connector assesses images discovered on cluster nodes against these controls, including running as a non-root user, defining a health check, and avoiding privileged binaries, and reports a compliance finding for each violation. Agentless scanning evaluates container images against these controls and reports compliance findings for misconfigurations, such as running as root or having no defined health check, alongside vulnerabilities, malware, and secrets. Container images are also tested for misconfigurations and compliance violations as part of the CI pipeline using Cortex CLI. |
| Compliance experience enhancements | Enhance your compliance management experience by organizing your custom controls into categories and sub-categories within a standard and reviewing all the standards from a list view. |
| Scoped compliance access control | Keep compliance data segmented by team or business unit so each user sees only the assets they are entitled to. Scope-Based Access Control (SBAC) now applies across compliance dashboards, assessment profiles, assessment results, and reports, including the compliance API. |
| Detailed compliance report exports | Act on compliance gaps directly from your reports. The compliance PDF now breaks results down to each control and rule, showing control score, rule severity, asset pass/fail status, sample failing assets, and remediation steps, and the CSV adds organization, rule description, and status. |
| Clearer compliance assessment results | Focus on compliance results that reflect your actual posture. Assessment pages, reports, and exports now show only Passed and Failed statuses for standards, controls, and rules. |

### Connectors & Data Sources

| FEATURE | DESCRIPTION |
|---|---|
| Azure Event Hub Managed Identity | Choose a safer authentication method for Azure Event Hub log collection. Cortex Cloud now supports Microsoft Entra ID managed identity alongside the existing Connection String (SAS) method. |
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
| Unified secret scanning engine | Find exposed secrets across your data stores with consistent detection. Secret collection now runs on the data security posture engine, so secret findings line up with the rest of your data security results. |
| Data Detection and Response Dashboard | See where your sensitive data is exposed and which risks need attention first, all in one place. A Data Detection and Response (DDR) dashboard summarizes data security posture findings so you can track risk trends and prioritize follow-up. |
| Scan coverage metrics | Know how much of your data was actually scanned. Buckets and volumes report total objects, objects eligible for scanning, and objects successfully scanned, while databases report coverage at the asset level rather than per object. |
| Snowflake data coverage | Bring your Snowflake data under the same posture checks as the rest of your estate. Cortex Cloud connects to Snowflake so you can discover and review the data stored there from one place. |
| MongoDB access remediation guidance | Fix MongoDB onboarding permission problems yourself instead of raising a support case. When Cortex Cloud reports missing access for your MongoDB organization, it now shows the steps needed to restore the required permissions. |
| Pattern access investigation | Trace exactly who can reach your most sensitive data patterns. From the data pattern inventory, open a pattern to see the assets that contain it and the identities with access, then drill into any single asset or identity. |
| Refreshed data security interface | Work across your data security posture in one consistent interface. The Data Patterns Inventory, data profile details, and the Create Data Pattern flow now follow the same layout, controls, and visual language as the rest of Cortex Cloud. |
| Refreshed data security pages | Navigate data security configuration with a consistent look and feel across Cortex Cloud. The data patterns, data profiles, and global settings pages now match the updated platform design. |
| Current data protection tables | Trust that your data protection tables show your latest changes. After you save or cancel a data pattern or data profile, the table refreshes automatically while still loading quickly when you return to it. |
| Phishing analysis for Saas | URL reputation lookups now enrich SaaS threat detections with known-malicious verdicts, and administrators can disable this inspection under Settings > Configuration > Cortex Analytics > Enable phishing analysis for SaaS. Currently only for Microsoft Teams. |

### Datasets

| FEATURE | DESCRIPTION |
|---|---|
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |
| New performance-optimized presets (V2) | Accelerate your threat investigations with faster query execution. You can now choose between speed and data consolidation depending on your workflow needs. We introduced the `network_story_v2` and `authentication_story_v2` presets to boost performance while keeping your current data structure. Because these V2 presets skip duplicate removal to run faster, they may return additional rows containing older story versions. |

### Endpoint DLP

| FEATURE | DESCRIPTION |
|---|---|
| Richer DLP file details | Spot suspicious data movement by seeing how recently a sensitive file changed and whether someone disguised its file type. The File section of the DLP issue card now shows the file creation time, the last modification time, and the original file type. Requires the DLP add-on.
|
| Expanded local application coverage | Close data exfiltration gaps across more of the applications your users run every day. Data loss prevention policies now cover Telegram Lite, curl, netcat, Signal, Claude Desktop, Microsoft Copilot, Cursor, and Microsoft Outlook on Windows and macOS. Requires the DLP add-on.
|
| Reliable file evidence retrieval | Investigate data loss incidents with complete evidence, even after someone changes or deletes the original file. You can now retrieve the file involved in a blocked or reported data-in-motion issue, including when multiple copies of that file exist. Requires the DLP add-on.
|
| Minimum pattern occurrence threshold | Focus your data classification on the files that hold sensitive data in volume. You can now require a minimum number of pattern occurrences before a file matches a data profile condition, so a file with only a few matches is not classified. Requires the DLP add-on.
|
| File share data protection | Stop sensitive files from leaving your endpoints when users move them to external network file shares. Select File Share as a destination channel in data-in-motion rules to block, report, or allow transfers from Windows and macOS endpoints. This covers shared folders and mapped network drives hosted on another machine. The File Share channel applies only to outgoing transfers to external file shares. Each issue will record the file share destination path alongside the file evidence. Requires the DLP add-on.
|
| Endpoint DLP executive dashboard | Track sensitive data leaving your endpoints and Endpoint DLP module deployment coverage from a single view. The new Endpoint DLP Dashboard (Data Security > Endpoint DLP Dashboard) shows unresolved DLP issues by severity, DLP module and web extension coverage across endpoints, top data profiles and egress vectors by channels / applications and their issue count and blocked or reported files data volume over time. Requires the DLP add-on.
|
| Per-tab web account visibility | Catch sensitive data leaving through personal accounts in the browser. Endpoint DLP now identifies the signed-in account for each Google Workspace and Microsoft 365 tab, records it on the issue card as the Web User, and applies your enforcement rules to that account. Requires the DLP add-on.
|

### Endpoint Security

| FEATURE | DESCRIPTION |
|---|---|
| Agent downgrade for Windows | Recover Windows endpoints from a problematic agent version by rolling them back to a version you know is stable. You can downgrade one endpoint at a time, up to 200 endpoints from the Action Center, or up to 2,000 endpoints through the public API. |
| Agent Type Selection | Match the agent to each workload by choosing the agent type when you build an installer: select Standard, Cloud Optimized (Linux), or Targeted in the installation wizard, and view the agent type for every package in the installers table. Endpoint profiles now display Standard, Cloud Optimized, and Targeted tabs, each listing only the protection modules that apply to that agent type. |
| Custom YARA file scanning | Hunt for threats across your Windows endpoints using the detection logic your team trusts. Import custom YARA rules, run on-demand file system scans from the Action Center or the API, and review every rule match with full file and host detail. |
| Suppress disable prevention issues | Silence issues for activity you have already vetted. When you create a disable prevention rule, you can now suppress both the issue and the endpoint pop-up for the matched process. A new column in the rules table shows this setting per rule. Requires Cortex XDR agent 9.4 or later. |
| Linux anti-tampering protection | Stop attackers from disabling your Linux endpoint protection. Enable XDR Agent Tampering Protection in the Linux agent settings profile to block attempts to terminate, debug, or modify the agent and its files, with separate controls for each protection type. |
| Enhanced kubernetes and cloud issue metadata | Triage issues from Linux workloads with the full cloud and cluster context attached. Issues raised by the Linux agent now carry the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance. |

### Exposure Management

| FEATURE | DESCRIPTION |
|---|---|
| Reachability analysis at scale | Get accurate network exposure analysis across your largest cloud environments. Network reachability now runs on a streamlined engine built to handle high-scale tenants efficiently. |
| NGFW protection coverage | Understand which vulnerabilities are already protected by your Palo Alto Networks firewalls. Cortex Exposure Management maps NGFW rules and Threat Prevention profiles to asset and vulnerability findings, validates active exploit protection, and recommends updates where coverage is incomplete. Requires an Exposure Management add-on. |
| XDR Virtual Patching | Protect vulnerable applications when patching and downtime are not an option. The Cortex XDR agent selectively blocks malicious traffic with high precision and minimal performance impact using active vulnerability data to activate targeted threat prevention signatures. Available in private preview. Requires an Exposure Management add-on.
|
| Control effectiveness on findings | Focus remediation on the vulnerabilities that your existing defenses do not already cover. Vulnerability findings now show a Control Effectiveness column, and the finding details list the security and compensating controls that apply, including endpoint protection and any next-generation firewall you register as a control. Requires an Exposure Management add-on. |
| Advanced network scanning details | This new view significantly improves visibility into the Network Scanner to help better understand recent scanning activity, host behavior, and credential use. Requires an Exposure Management add-on. |

### Identity Security

| FEATURE | DESCRIPTION |
|---|---|
| AI service permission visibility | Control who can reach the AI services running in your cloud environments. Cortex Cloud now maps AI infrastructure across AWS, Azure, and Google Cloud into the access graph and access table, so you can see which identities can invoke, manage, or read from those resources. |
| Unused permissions metric | Right-size over-privileged identities using evidence rather than guesswork. A new unused permissions percentage shows how much of the access granted to a non-human identity or group went unused over the past 90 days, and you can sort and filter your inventory by it. |
| More cloud secrets tracked | Close the blind spots where long-lived credentials sit unnoticed in your cloud accounts. Your non-human identity inventory now covers Azure Active Directory client secrets, Azure storage account keys, Azure Key Vault secrets, SSH keys in Azure and Google Cloud, and Google Secret Manager versions. |
| Wider SaaS identity coverage | Gain visibility into identities across a far wider software as a service (SaaS) estate. Identity inventory now covers approximately 70 additional SaaS applications, so you can review their accounts and permissions alongside the services you already monitor. |
| Wider AWS resource coverage | See which AWS resources your cloud identities actually use. Cloud audit events now identify the target resource across a wider range of AWS API activity, giving least-privilege reviews more complete last-access data. |
| Okta group relationships | Trace Okta access through group membership when you investigate an identity. You can now see which groups an Okta user belongs to and which users belong to each Okta group, directly on the identity's Relationships tab. |
| Sensitive data access visibility | Prioritize the identities that put your sensitive data at risk. Sensitive data access columns now appear across the human, non-human, group, and policy inventories, and you can sort and filter on them in the Access table. |
| Evidence-backed permission recommendations | Right-size over-permissioned cloud identities with confidence in each recommendation. Least privilege access now draws on AWS IAM Access Advisor alongside observed activity, and a new Source column shows which evidence supports keeping or removing each action. |
| Custom identity correlation rules | You can now create custom rules to define how identities are matched to create Unified Human Identities. You can define them to match on attributes such as username, user principal name, or employee ID, using exact, partial, or regex matching. |

### Identity Threat Detection & Response

| FEATURE | DESCRIPTION |
|---|---|
| macOS Conditional Access pop-ups | Stop risky credential use on Mac endpoints before it succeeds. When a Conditional Access Policy blocks an identity request or requires multifactor authentication, macOS users now see the same interactive Cortex XDR agent pop-up Windows users receive, and can confirm the action or report it as suspicious. |
| Entra ID MFA step-up | Challenge risky authentications with the multi-factor provider you already run. Add Microsoft Entra ID as a data source with the Identity Prevention capability, then select it as the MFA provider when you create a conditional access rule. |

### Investigation & Response

| FEATURE | DESCRIPTION |
|---|---|
| Cloud and Kubernetes context | Triage issues from Linux workloads with the full cloud and cluster context attached to the issue itself. The issue side panel now includes an Environment Details section showing the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance. |
| Identity Security dashboard | Prioritize identity risk across your cloud, SaaS, and on-premises environments from a single view. The Identity Security dashboard ranks your highest-risk identities by case severity and shows open case trends alongside conditional access attempt outcomes. |

### Kubernetes Security

| FEATURE | DESCRIPTION |
|---|---|
| Private cluster posture | Extend posture coverage to private Amazon EKS and Azure AKS clusters that keep their API server closed to the internet. Using agentless disk scanning, Cortex Cloud now discovers the nodes, pods, workloads, and namespaces in these clusters and evaluates them for compliance, including the compliance of each worker node. You can trace each finding to the workload and team that owns it. Worker-node compliance isn't available for EKS nodes running Bottlerocket. |
| Name your private Kubernetes clusters | Recognize each Kubernetes cluster by a name you choose. Set a cluster name in the values.yaml file when you deploy the Kubernetes connector, and the connector builds the cluster identifier from it automatically. |
| Control connector node placement | Decide which cluster nodes run your Kubernetes security workloads. By default, the Kubernetes connector tolerates every node taint, so it runs on all your nodes. You can now override tolerations for each connector workload, so that workload stays off nodes you've tainted and reserved for other uses. |
| Cluster real-time agent coverage | Find the Kubernetes clusters where real-time protection is incomplete. A new Realtime coverage column in the clusters table shows how many nodes in each cluster have a successfully deployed agent, how many agents have deployment errors, and how many nodes have no agent. Open the new Health tab on a cluster to see each error status and how many nodes it affects, including incompatibility errors. From there, you can jump to the affected endpoints. |
| Kubernetes Admission Security | Stop threats before they reach your Kubernetes clusters. The admission controller now checks each request to create or update a Kubernetes resource against threat rules from our security research team, grouped into categories such as container escape and cryptominers. Create an Admission Security policy to choose the clusters, namespaces, and labels it covers, and whether each rule category reports an issue or blocks the request and reports an issue. To allow a legitimate deployment, create an exception from the issue to stop evaluating that rule. |
| Kubernetes cluster risk visibility: | See the true risk of each Kubernetes cluster in one place, and trace it to the resource behind it. A new Risks tab on the cluster asset page adds up vulnerabilities, issues and findings, secrets, malware, misconfigurations, internet exposure, and untrusted images from every resource in the cluster. You can expand the cluster down to individual namespaces and workloads, and select any count to open the findings behind it. Kubernetes dashboard widgets and cluster highlights now open the Risks tab already filtered to what you selected, and the dashboard widgets now show issues by severity. |

### Network Exposure Detection

| FEATURE | DESCRIPTION |
|---|---|
| Detect exposed cloud storage | Find the cloud storage buckets that anyone on the internet can reach. Inbound exposure detection now covers Amazon S3, Azure Blob Storage, and GCS. With the new out-of-the-box and the ability to create custom rules that check for cloud storage endpoint exposure over HTTP/HTTPS, any publicly accessible buckets allowing default network access will now appear as exposure findings. |
| Guided internet exposure remediation | Act on internet exposure findings with a prescribed set of remediation steps. Internet exposure issues that Cloud Network Analyzer detects now carry their remediation guidance as a named action, such as Restrict inbound internet exposure, in the issue's Resolution tab. |

### Serverless

| FEATURE | DESCRIPTION |
|---|---|
| Serverless scan error details | Resolve serverless scanning problems quickly by seeing exactly what went wrong and where. Scanning errors now give you specific, informative context, including the error type and the affected cloud account, so you can find and fix them easily. |
| On-demand serverless rescan | Check a serverless function for vulnerabilities the moment you need the answer. You can now rescan a serverless function asset on demand from the asset page and refresh its findings immediately. |

### Threat Intelligence

| FEATURE | DESCRIPTION |
|---|---|
| Third-party threat intel support | Build a broader picture of threats by combining your own third-party intelligence feeds with Unit 42 intelligence in a single indicator set. You can now ingest and enrich IP, domain, URL, and file indicators from marketplace feed integrations, and see which source each indicator came from. Requires the XTI add-on. |
| Retroactive indicator hunting | Uncover attacks that entered your environment before you knew an indicator was malicious. Adding or changing a retrohunt indicator rule triggers a search of your historical event data over a 30-day lookback window, and the resulting issues carry the matching source events as evidence, with event context. Requires the XTI add-on. |
| XTI threat intelligence automation | Automate threat intelligence workflows against the full Extended Threat Intelligence (XTI) data model. New scripts allow you to look up information on threat actors, malware families, and reports, as well as update indicators. You can integrate these scripts directly into your playbooks to operationalize your XTI data. Additionally, onboarding third-party feed and enrichment integrations will automatically merge external indicators with your existing indicator data. Requires the XTI add-on. |
| Threat-aware AI case summaries | See which malware may be involved in a case as soon as you open it. AI-generated case summaries now include the malware families associated with indicators in the case, drawn from Extended Threat Intelligence (XTI). Requires the XTI add-on. |
| Threat context on vulnerabilities | Judge how urgent a vulnerability is by seeing which adversaries actually use it. Open a CVE and a new Associations tab shows the threat actors and malware families linked to it, using the same tables and filters as the Threat Intel Library. Requires the XTI add-on. |

### Vulnerability Management

| FEATURE | DESCRIPTION |
|---|---|
| Package URLs in scans | Pinpoint the exact package behind every vulnerability finding. Cortex CLI scans can now include Package URLs (pURLs) for packages and vulnerabilities in the scan output, so you can identify affected components consistently across your tools. |
| TAS vulnerability filtering | Protect your Tanzu Application Service (TAS) environments with the same threat prevention and response you already use on Linux hosts. Generate a Tanzu tile installer from Cortex Cloud, deploy the agent to Diego Cells, and apply your existing Linux profiles and endpoint actions such as malware scans and forensics triage. Cortex Cloud captures the TAS application, organization, space, and Diego cell behind each endpoint event, so you can tell which application an activity belongs to instead of reading it as unattributed container data. Each Diego Cell also appears in your asset inventory and is scanned for vulnerabilities, with findings tagged by TAS foundation, organization, and space so you can filter your vulnerability dashboards by those fields. |
| LVM and multi-volume scanning | Gain complete visibility into Linux cloud workloads that store data across multiple disks. Agentless scanning now reads Logical Volume Manager (LVM) and multi-volume configurations, so findings cover every volume attached to a virtual machine. |
| Alibaba Cloud Linux scanning | Secure your Alibaba Cloud workloads with the same depth of coverage you get on other operating systems. Agentless scanning now supports Alibaba Cloud Linux 2 and 3, producing software inventory, vulnerability, malware, secrets, and compliance findings for your ECS instances. |
| Fix-Oriented Vulnerability Policies | Turn vulnerability findings into more manageable remediation tasks. New policies aggregate CVEs that can be resolved with the same fix into a single issue, reducing ticket volume and helping teams systematically remediate more effectively |
| ServiceNow vulnerability response integration | Track and remediate Cortex Cloud vulnerability findings inside your existing ServiceNow workflows. Findings now include the container image repository, registry, and digest, plus Kubernetes cluster and namespace, so ServiceNow Vulnerability Response and Container Vulnerability Response can assign and prioritize the right work. |

### XDR Collectors

**XDR Collectors 1.5.3:** Windows 1.5.3.2503 and Linux 1.5.3.2371

**XDR Collectors 1.4.3:** Windows 1.4.3.1686

| FEATURE | DESCRIPTION |
|---|---|
| XDR Collectors 1.5.3 and 1.4.3 | This release includes performance improvements and bug fixes. |

### XQL

| FEATURE | DESCRIPTION |
|---|---|
| XQL export format options | Get query results into your downstream tools without manual conversion. When you export XQL results, you can now choose JSON or TSV output and apply GZIP compression. Very large result sets compress automatically so the download completes reliably. |
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
| XQL autocomplete control | Build multi-line queries without fighting the suggestion menu. A new server setting lets you accept Cortex Query Language (XQL) autocomplete suggestions with Tab only, so Enter inserts a new line instead of a suggestion. |
| New Math Functions in XQL | Accelerate your investigations and reduce manual errors with our expanded XQL math toolkit. New functions like max_by and min_by eliminate follow-up searches by returning peak records instantly, while tanh normalizes unbounded counts so outliers cannot dominate rankings. Additionally, tools like atan2 calculate true bearings from two values rather than simple ratios. To enable these advanced calculations directly within your initial query, we have added 13 new math functions to XQL across three categories: • Selection: max_by, min_by • Hyperbolic: sinh, cosh, tanh, coth, sech, csch • Inverse: asinh, acosh, atanh, atan, atan2
|
