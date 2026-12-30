# Feature Enhancements

Path: Cortex Cloud Posture Management Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cloud-posture-management-rn/readme/features-introduced-in-2026-cloud/november-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-posture
Part: 3 of 3
### Compliance

| FEATURE | DESCRIPTION |
| --- | --- |
| Image compliance in CI | Container images are now tested for misconfigurations and compliance violations as part of the CI pipeline using Cortex CLI. |
| Agentless FIM policy scoping | Close compliance gaps on cloud virtual machines that cannot take an agent. Target File Integrity Monitoring (FIM) policies at agentless cloud VM instances from a new Agentless tab in the policy wizard, reusing the filters and rule groups you already apply to endpoints. |
| Compliance experience enhancements | Enhance your compliance management experience by organizing your custom controls into categories and sub-categories within a standard and reviewing all the standards from a list view. |
| Scoped compliance access control | Keep compliance data segmented by team or business unit so each user sees only the assets they are entitled to. Scope-Based Access Control (SBAC) now applies across compliance dashboards, assessment profiles, assessment results, and reports, including the compliance API. |
| Detailed compliance report exports | Act on compliance gaps directly from your reports. The compliance PDF now breaks results down to each control and rule, showing control score, rule severity, asset pass/fail status, sample failing assets, and remediation steps, and the CSV adds organization, rule description, and status. |
| Clearer compliance assessment results | Focus on compliance results that reflect your actual posture. Assessment pages, reports, and exports now show only Passed and Failed statuses for standards, controls, and rules. |

### Connectors and Data Sources

| FEATURE | DESCRIPTION |
| --- | --- |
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
| Custom classification topics |  |
| Occurrence thresholds in profiles | Cut false positives by targeting only the assets that hold sensitive data in volume. When you build a data profile, set a minimum number of occurrences for a data pattern, such as an email address appearing more than 20 times. |

### Data Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Scan coverage metrics | Know how much of your data was actually scanned. Buckets and volumes report total objects, objects eligible for scanning, and objects successfully scanned, while databases report coverage at the asset level rather than per object. |
| Snowflake data coverage | Bring your Snowflake data under the same posture checks as the rest of your estate. Cortex Cloud connects to Snowflake so you can discover and review the data stored there from one place. |
| MongoDB access remediation guidance | Fix MongoDB onboarding permission problems yourself instead of raising a support case. When Cortex Cloud reports missing access for your MongoDB organization, it now shows the steps needed to restore the required permissions. |
| Pattern access investigation | Trace exactly who can reach your most sensitive data patterns. From the data pattern inventory, open a pattern to see the assets that contain it and the identities with access, then drill into any single asset or identity. |
| Refreshed data security interface | Work across your data security posture in one consistent interface. The Data Patterns Inventory, data profile details, and the Create Data Pattern flow now follow the same layout, controls, and visual language as the rest of Cortex Cloud. |
| Refreshed data security pages | Navigate data security configuration with a consistent look and feel across Cortex Cloud. The data patterns, data profiles, and global settings pages now match the updated platform design. |
| Current data protection tables | Trust that your data protection tables show your latest changes. After you save or cancel a data pattern or data profile, the table refreshes automatically while still loading quickly when you return to it. |

### Datasets

| FEATURE | DESCRIPTION |
| --- | --- |
| Multi-instance snapshot datasets | Snapshot datasets now support multiple collector instances. This allows several collector instances to save data to a snapshot dataset concurrently, without interfering with one another. |
| New performance-optimized presets (V2) | Accelerate your threat investigations with faster query execution. You can now choose between speed and data consolidation depending on your workflow needs. We introduced the `network_story_v2` and `authentication_story_v2` presets to boost performance while keeping your current data structure. Because these V2 presets skip duplicate removal to run faster, they may return additional rows containing older story versions. |

### Identity Security

| FEATURE | DESCRIPTION |
| --- | --- |
| AI service permission visibility | Control who can reach the AI services running in your cloud environments. Cortex Cloud now maps AI infrastructure across AWS, Azure, and Google Cloud into the access graph and access table, so you can see which identities can invoke, manage, or read from those resources. |
| Unused permissions metric | Right-size over-privileged identities using evidence rather than guesswork. A new unused permissions percentage shows how much of the access granted to a non-human identity or group went unused over the past 90 days, and you can sort and filter your inventory by it. |
| More cloud secrets tracked | Close the blind spots where long-lived credentials sit unnoticed in your cloud accounts. Your non-human identity inventory now covers Azure Active Directory client secrets, Azure storage account keys, Azure Key Vault secrets, SSH keys in Azure and Google Cloud, and Google Secret Manager versions. |
| Wider SaaS identity coverage | Gain visibility into identities across a far wider software as a service (SaaS) estate. Identity inventory now covers approximately 70 additional SaaS applications, so you can review their accounts and permissions alongside the services you already monitor. |
| Wider AWS resource coverage | See which AWS resources your cloud identities actually use. Cloud audit events now identify the target resource across a wider range of AWS API activity, giving least-privilege reviews more complete last-access data. |
| Okta group relationships | Trace Okta access through group membership when you investigate an identity. You can now see which groups an Okta user belongs to and which users belong to each Okta group, directly on the identity's Relationships tab. |
| Sensitive data access visibility | Prioritize the identities that put your sensitive data at risk. Sensitive data access columns now appear across the human, non-human, group, and policy inventories, and you can sort and filter on them in the Access table. |
| Evidence-backed permission recommendations | Right-size over-permissioned cloud identities with confidence in each recommendation. Least privilege access now draws on AWS IAM Access Advisor alongside observed activity, and a new Source column shows which evidence supports keeping or removing each action. |
| Custom identity correlation rules | You can now create custom rules to define how identities are matched to create Unified Human Identities. You can define them to match on attributes such as username, user principal name, or employee ID, using exact, partial, or regex matching. |

### Kubernetes Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Private cluster posture | Extend posture coverage to private Amazon EKS and Azure AKS clusters that keep their API server closed to the internet. Using agentless disk scanning, Cortex Cloud now discovers the nodes, pods, workloads, and namespaces in these clusters and evaluates them for compliance, including the compliance of each worker node. You can trace each finding to the workload and team that owns it. Worker-node compliance isn't available for EKS nodes running Bottlerocket. |
| Name your private Kubernetes clusters | Recognize each Kubernetes cluster by a name you choose. Set a cluster name in the values.yaml file when you deploy the Kubernetes connector, and the connector builds the cluster identifier from it automatically. |
| Control connector node placement | Decide which cluster nodes run your Kubernetes security workloads. By default, the Kubernetes connector tolerates every node taint, so it runs on all your nodes. You can now override tolerations for each connector workload, so that workload stays off nodes you've tainted and reserved for other uses. |
| Cluster real-time agent coverage | Find the Kubernetes clusters where real-time protection is incomplete. A new Realtime coverage column in the clusters table shows how many nodes in each cluster have a successfully deployed agent, how many agents have deployment errors, and how many nodes have no agent. Open the new Health tab on a cluster to see each error status and how many nodes it affects, including incompatibility errors. From there, you can jump to the affected endpoints. |
| Kubernetes Admission Security | Stop threats before they reach your Kubernetes clusters. The admission controller now checks each request to create or update a Kubernetes resource against threat rules from our security research team, grouped into categories such as container escape and cryptominers. Create an Admission Security policy to choose the clusters, namespaces, and labels it covers, and whether each rule category reports an issue or blocks the request and reports an issue. To allow a legitimate deployment, create an exception from the issue to stop evaluating that rule. |
| Kubernetes cluster risk visibility: | See the true risk of each Kubernetes cluster in one place, and trace it to the resource behind it. A new Risks tab on the cluster asset page adds up vulnerabilities, issues and findings, secrets, malware, misconfigurations, internet exposure, and untrusted images from every resource in the cluster. You can expand the cluster down to individual namespaces and workloads, and select any count to open the findings behind it. Kubernetes dashboard widgets and cluster highlights now open the Risks tab already filtered to what you selected, and the dashboard widgets now show issues by severity. |

### Network Exposure Detection

| FEATURE | DESCRIPTION |
| --- | --- |
| Detect exposed cloud storage | Find the cloud storage buckets that anyone on the internet can reach. Inbound exposure detection now covers Amazon S3, Azure Blob Storage, and GCS. With new out-of-the-box and ability to create custom rules that check for cloud storage endpoint exposure over HTTP/HTTPS, any publicly accessible buckets allowing default network access will now appear as exposure findings. |
| Guided internet exposure remediation | Act on internet exposure findings with a prescribed set of remediation steps. Internet exposure issues that Cloud Network Analyzer detects now carry their remediation guidance as a named action, such as Restrict inbound internet exposure, in the issue's Resolution tab. |
| Detect exposed cloud storage | Find the cloud storage buckets that anyone on the internet can reach. Inbound exposure detection now covers Amazon S3, Azure Blob Storage, and GCS. With the new out-of-the-box and the ability to create custom rules that check for cloud storage endpoint exposure over HTTP/HTTPS, any publicly accessible buckets allowing default network access will now appear as exposure findings. |

### Serverless

| FEATURE | DESCRIPTION |
| --- | --- |
| On-demand serverless rescan | Confirm a serverless function is clean without waiting up to 12 hours for the next scheduled scan. You can now rescan a serverless function asset on demand from the interface to refresh its vulnerability findings immediately. |

### Vulnerability Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Fix-oriented vulnerability policies | Turn vulnerability findings into more manageable remediation tasks. New policies aggregate CVEs that can be resolved with the same fix into a single issue, reducing ticket volume and helping teams systematically remediate more effectively. Available in private preview. |
| ServiceNow vulnerability response integration | Track and remediate Cortex Cloud vulnerability findings inside your existing ServiceNow workflows. Findings now include the container image repository, registry, and digest, plus Kubernetes cluster and namespace, so ServiceNow Vulnerability Response and Container Vulnerability Response can assign and prioritize the right work. |
| Azure Container Apps coverage | Extend workload risk visibility to serverless containers running in Azure Container Apps. Scanning now covers Container Apps replicas and jobs, reporting findings for the container images that actually run in them. The Cortex agent protects these workloads and attributes each detection to the correct app, revision, and environment, and the endpoints and assets appear alongside your other workloads in your asset inventory, cases, and detections. |

### XQL

| FEATURE | DESCRIPTION |
| --- | --- |
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
