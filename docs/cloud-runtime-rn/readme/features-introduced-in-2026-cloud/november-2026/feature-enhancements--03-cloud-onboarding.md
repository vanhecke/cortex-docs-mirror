# Feature Enhancements

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/november-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-runtime
Part: 3 of 4
### Cloud Onboarding

- CloudFormation outpost deployment for AWS: If you prefer to deploy AWS outposts with infrastructure-as-code (IaC), you now have that option. In addition to the existing deployment flow, the outpost wizard now supports CloudFormation and Terraform. With CloudFormation, you can also launch the stack directly in the AWS Console and track deployment status from the wizard.
- Near real-time workload scanning: Reduce the blind window on newly created cloud VMs by scanning them within minutes of creation. Agentless scanning now picks up new instances from cloud activity events and queues them immediately, instead of waiting for the next discovery cycle. This capability is currently supported for AWS and GCP; other cloud providers are not supported at this time. To use this feature, ensure that your cloud audit logs onboarded, as the cloud activity events used to detect newly created instances are collected from these logs.
- See what changed in onboarding templates: When a new version of a cloud onboarding template is available, you can now open a linked release note that explains what changed in the Terraform template, so you know what an update includes before you deploy it.
- Outpost deployment control and customization: Deploy a standard outpost on one or more regions.
- Outpost deployment control and customization: Deploy a custom outpost that fits your network and identity requirements:
- Select one or more regions.
- Set egress routing to Off for isolated environments with no outbound internet,
- On Azure, choose whether Cortex Cloud creates the application registration or you supply your own.
- Least-privilege Azure onboarding: Shrink the footprint Cortex Cloud creates in your Azure tenant to only what your selected capability needs. When you onboard with cloud security posture management alone, Cortex Cloud no longer deploys per-subscription resource groups, policy assignments, or the managed identity that supports them.
- Outpost update indicator: The All Outposts table now displays an update available chip beside the status of any outpost running a version older than your tenant. This gives whoever maintains the outpost a clear signal that an upgrade is required.
- One-step Azure onboarding: Connect an Azure subscription, management group, or tenant without preparing identities in Azure beforehand. A single template now creates the Cortex Cloud service principal when none exists, reuses it when one does, and provisions the remaining resources in the same apply. Manual creation of the service principal remains available.
- Phased and scoped cloud onboarding: Control your cloud security spend by deciding what to scan, and when, during onboarding. You can now separate granting cloud access from the decision to start scanning: choose to provision only the permissions for your selected security capabilities, and leave your security team to turn scanning on later when they are ready. You can also scope the most cost-sensitive capabilities to only the accounts that matter to you, choosing specific accounts when you onboard Data Security Posture Management (DSPM) and Agentless Disk Scanning (ADS) rather than covering an entire cloud organization, in addition to the account scoping already available for Discovery.
- AWS organizational unit targeting: Control exactly which parts of your AWS organization receive Cortex platform roles. AWS organization templates include a deployment target parameter, so you can create onboarding roles in the accounts within selected organizational units (OUs) rather than across every account in the organization.
- Alibaba Cloud disk scanning: Extend your workload visibility to Alibaba Cloud. Agentless Disk Scanning (ADS) supports Alibaba Cloud as a provider, so you can review scan coverage and disk findings for Alibaba workloads in the same views you already use for other clouds.
- Cloud discovery engine optimizations: Cleaner cloud discovery results: Focus on the cloud discovery problems that actually need your attention. When a service is turned off across your whole organization, Cortex Cloud records those failures as informational, hides them by default, and leaves your discovery status unaffected.
- Cloud discovery engine optimizations: Blocked service discovery errors: See exactly where your own cloud policies stop Cortex Cloud from scanning. When a service is blocked in a region, account, or organization, Cortex Cloud raises a distinct error in the side panel Errors tab and reflects it in the discovery status.
- Cloud discovery engine optimizations: Improved regional discovery results: Spend less time chasing errors that are not real problems. Cortex Cloud discovery now recognizes when a service is unavailable in a configured region and stops reporting those calls as connector failures.

### Code-to-Cloud

| FEATURE | DESCRIPTION |
| --- | --- |
| Clearer container image traceability | Trace a running container back to the pipeline that built it without navigating intermediate layers. Cortex Cloud now links pipelines directly to registry and runtime images by image digest, and the code-to-cloud tab and issue side panel graphs reflect these direct relationships. |

### Compliance

**Agentless FIM policy scoping**
- DESCRIPTION: Close compliance gaps on cloud virtual machines that cannot take an agent. Target File Integrity Monitoring (FIM) policies at agentless cloud VM instances from a new Agentless tab in the policy wizard, reusing the filters and rule groups you already apply to endpoints.

**Expanded CIS Docker coverage**
- DESCRIPTION: Strengthen container compliance with broader CIS Docker Benchmark v1.7 coverage. Six new rules check for sshd running inside containers, unnecessary open ports, exposed host devices, mounted Docker sockets, image sprawl, and container sprawl.

**Container Image Compliance Across Scanning Modes**
- DESCRIPTION: Registry scans now evaluate stored images against CIS Docker Benchmark build-practice controls, including running as a non-root user, defining a health check, and avoiding setuid or setgid binaries, and raise a compliance finding for each violation. The Kubernetes connector assesses images discovered on cluster nodes against these controls, including running as a non-root user, defining a health check, and avoiding privileged binaries, and reports a compliance finding for each violation. Agentless scanning evaluates container images against these controls and reports compliance findings for misconfigurations, such as running as root or having no defined health check, alongside vulnerabilities, malware, and secrets. Container images are also tested for misconfigurations and compliance violations as part of the CI pipeline using Cortex CLI.

**Compliance experience enhancements**
- DESCRIPTION: Enhance your compliance management experience by organizing your custom controls into categories and sub-categories within a standard and reviewing all the standards from a list view.

**Scoped compliance access control**
- DESCRIPTION: Keep compliance data segmented by team or business unit so each user sees only the assets they are entitled to. Scope-Based Access Control (SBAC) now applies across compliance dashboards, assessment profiles, assessment results, and reports, including the compliance API.

**Detailed compliance report exports**
- DESCRIPTION: Act on compliance gaps directly from your reports. The compliance PDF now breaks results down to each control and rule, showing control score, rule severity, asset pass/fail status, sample failing assets, and remediation steps, and the CSV adds organization, rule description, and status.

**Clearer compliance assessment results**
- DESCRIPTION: Focus on compliance results that reflect your actual posture. Assessment pages, reports, and exports now show only Passed and Failed statuses for standards, controls, and rules.

### Connectors & Data Sources

| FEATURE | DESCRIPTION |
| --- | --- |
| Azure Event Hub Managed Identity | Choose a safer authentication method for Azure Event Hub log collection. Cortex Cloud now supports Microsoft Entra ID managed identity alongside the existing Connection String (SAS) method. |
| Connector-aligned instances table | Find and manage your connector, data source, and integration instances without hunting through a cluttered list. The main instances table now follows the connector structure, letting you switch between an instances view and a connectors view and search across instance capabilities. |

### Cortex Agentic Assistant

| FEATURE | DESCRIPTION |
| --- | --- |
| Frontier AI, Now Globally Available | Top-tier AI is now available to Cortex customers worldwide. Whether you are replacing legacy models or introducing agentic automation for the first time, Cortex now brings the world's most advanced LLMs directly to your SOC. Drive sharper reasoning, |
| Screen-aware assistant | Get help that understands what you are looking at instead of re-describing it. The Agentic Assistant now reads the content of supported screens as you open them and as they change, and can provides suggested prompts and insights. |
| Persistent Agentic collaboration | Pick up investigations instantly without repeating triage steps. Issue conversations now preserve a continuous, audit-ready interaction history between human analysts and autonomous agents. |
| Background diagnostics for Help Center Agent | The Help Center Agent now prompts for explicit approval before initiating long-running diagnostic actions, enabling background execution without blocking your workflow. Once approved, you can safely step away while the agent completes the run, notifies you via email upon completion, and automatically compiles findings into a summary report across all outcomes - including successful runs, failures, or manual cancellations. |
| Agents with Enterprise Knowledge | Make AI agents experts in your environment. Connect Google Drive, Confluence, or upload SOPs and documentation so agents understand your organization's workflows so they can tailor investigations and response actions to your organization’s practices. |

### CSPM

| FEATURE | DESCRIPTION |
| --- | --- |
| Automatic migration of OOTB config cloud security rules from RQL to XQL | We are automatically converting all out-of-the-box config cloud security rules from RQL to XQL. No action is required on your part to trigger this update. Please note that following this migration, you may observe a fluctuation (an increase or decrease) in the volume of reported issues within your tenant. This is expected behavior and will vary based on your specific cloud asset and account configurations. |
| Convert migrated custom cloud security rules to native XQL | Use the new "Convert Migrated Custom Rules to XQL" action in the Upgrade Helper to seamlessly update custom cloud security rules migrated from Prisma Cloud to Cortex Cloud to native Cortex Cloud XQL. Previously, rules migrated using the Upgrade Helper tool relied on Cortex RQL query logic. This action updates the underlying query logic from RQL to XQL while leaving all other existing rule parameters unchanged. |
| Keep informational rule severity | Control which config rule findings demand your attention by assigning them Informational severity. You can now create, clone, or edit config rules, both out-of-the-box and custom, and keep Informational as the severity. |

### Data Classification

| FEATURE | DESCRIPTION |
| --- | --- |
| Custom classification topics | Generate custom, context-aware classification topics directly from uploaded documents to align data classification with business terminology without manual rule creation. |
| Occurrence thresholds in profiles | Cut false positives by targeting only the assets that hold sensitive data in volume. When you build a data profile, set a minimum number of occurrences for a data pattern, such as an email address appearing more than 20 times. |

### Data Security

| FEATURE | DESCRIPTION |
| --- | --- |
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
| --- | --- |
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |
| New performance-optimized presets (V2) | Accelerate your threat investigations with faster query execution. You can now choose between speed and data consolidation depending on your workflow needs. We introduced the `network_story_v2` and `authentication_story_v2` presets to boost performance while keeping your current data structure. Because these V2 presets skip duplicate removal to run faster, they may return additional rows containing older story versions. |

### Endpoint DLP

| FEATURE | DESCRIPTION |
| --- | --- |
| Richer DLP file details | Spot suspicious data movement by seeing how recently a sensitive file changed and whether someone disguised its file type. The File section of the DLP issue card now shows the file creation time, the last modification time, and the original file type.Requires the DLP add-on. |
|  |  |
| Expanded local application coverage | Close data exfiltration gaps across more of the applications your users run every day. Data loss prevention policies now cover Telegram Lite, curl, netcat, Signal, Claude Desktop, Microsoft Copilot, Cursor, and Microsoft Outlook on Windows and macOS.Requires the DLP add-on. |
|  |  |
| Reliable file evidence retrieval | Investigate data loss incidents with complete evidence, even after someone changes or deletes the original file. You can now retrieve the file involved in a blocked or reported data-in-motion issue, including when multiple copies of that file exist.Requires the DLP add-on. |
|  |  |
| Minimum pattern occurrence threshold | Focus your data classification on the files that hold sensitive data in volume. You can now require a minimum number of pattern occurrences before a file matches a data profile condition, so a file with only a few matches is not classified.Requires the DLP add-on. |
|  |  |
| File share data protection | Stop sensitive files from leaving your endpoints when users move them to external network file shares. Select File Share as a destination channel in data-in-motion rules to block, report, or allow transfers from Windows and macOS endpoints. This covers shared folders and mapped network drives hosted on another machine. The File Share channel applies only to outgoing transfers to external file shares. Each issue will record the file share destination path alongside the file evidence.Requires the DLP add-on. |
|  |  |
| Endpoint DLP executive dashboard | Track sensitive data leaving your endpoints and Endpoint DLP module deployment coverage from a single view. The new Endpoint DLP Dashboard (Data Security > Endpoint DLP Dashboard) shows unresolved DLP issues by severity, DLP module and web extension coverage across endpoints, top data profiles and egress vectors by channels / applications and their issue count and blocked or reported files data volume over time.Requires the DLP add-on. |
|  |  |
| Per-tab web account visibility | Catch sensitive data leaving through personal accounts in the browser. Endpoint DLP now identifies the signed-in account for each Google Workspace and Microsoft 365 tab, records it on the issue card as the Web User, and applies your enforcement rules to that account.Requires the DLP add-on. |
|  |  |

