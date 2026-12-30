# Feature Enhancements

Path: Cortex Cloud Posture Management Release Information > Features introduced in 2026 > July 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cloud-posture-management-rn/readme/features-introduced-in-2026-cloud/july-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-posture
Part: 3 of 4
### Cortex Agentic Assistant

| FEATURE | DESCRIPTION |
| --- | --- |
| Improved navigation to Agentic Assistant Hub | A new dedicated Agentic Assistant Hub menu item has been added to the main navigation sidebar to improve administrative efficiency. By providing a direct shortcut to your agent and action configurations, this update reduces operational overhead for security teams by eliminating the need to navigate through the chat interface. |
| Frontier AI Native Support | Equip Cortex AgentiX agents with the world’s most powerful [frontier AI models](https://www.paloaltonetworks.com/blog/security-operations/cortex-frontier-ai/), including Anthropic Claude Sonnet 4.6, Claude Opus 4.8, and Gemini 3.5 Flash, and seamlessly switch between them to match specific tasks with the most appropriate model. |
Claude Sonnet 4.6 and Claude Opus 4.8 are available in the US and EU regions. Gemini 3.5 Flash is available in the US, EU, SG, JP, IN and UK regions. Claude Sonnet 5 is available upon request in the US and EU regions.
 |
| Personalized Agents                          | Unlock smarter, tailored agents infused with your organization’s unique knowledge. Connect directly to Google Drive, Confluence, or upload your standard operating procedures and documentation to power fully contextual agentic responses. Now available in private preview; contact your Palo Alto Networks representative to participate.                                                                                                                                                                                                                                               |

### Cortex Query Language (XQL)

| FEATURE | DESCRIPTION |
| --- | --- |
| XQL query macros | The new XQL text-substitution macros and the macro library enable you to save and reuse modular code snippets to simplify query authoring and centralize organizational logic. XQL macros eliminate repetitive manual work through modular expansion and a dedicated management UI, empowering teams to maintain high-quality, standardized logic with ease. |
| Reshape data in XQL | Turn raw query results into clear, presentation-ready tables. You can now pivot rows into columns, transpose columns into rows, and replace null values across complex data types such as arrays, JSON, and datetime fields. |
| Faster free text search | The new improved free text search enables you to run a single search across many datasets and get results faster and more reliably during investigations. |
| Consistent query result access | The Query History view now retains results from investigation flows, simple search, and scheduled queries for a fixed 72-hour period across every tenant. When results expire, Cortex XSIAM marks them as Data Purged and hides the Show Results action so you always know their availability. |
| Query asset groups | Simplify security investigations in Cortex Query Language (XQL) with richer context. You can now query asset group information directly in XQL to correlate, filter, and report on your assets more effectively. We added the `asset_groups` system dataset to help you easily retrieve asset group details within your custom queries. For example, join against the new dataset using the asset group ID to get the asset group name. |

### CSP Onboarding

| FEATURE | DESCRIPTION |
| --- | --- |
| Custom outpost deployment - Limited GA | Customize how outposts are deployed across AWS, Azure, and GCP using your own IAM roles, naming conventions, regions, and egress networking so that outposts fit cleanly into your existing infrastructure and security policies. We added a guided custom outpost flow that lets you provide pre-created resources. Contact Palo Alto Networks support to enable this limited GA feature. |
| Bring your own App Registration (BYOA) for Azure outposts | Outpost deployment in Azure now allows you to pre-define the needed Entra ID application registration by selecting the "Bring your own app registration" option in the Azure Outpost onboarding wizard. |
| Deploy outposts in your network: "Bring your own network" (BYON) - Limited GA | Meet strict network sovereignty requirements for regulated industries by deploying outposts inside your existing networks. You can now bring outposts into your own networks on AWS, Azure, and GCP and route their traffic through your own proxy. The onboarding wizard now supports customer-provided networks, proxies, and certificates. Contact Palo Alto Networks support to enable this limited GA feature. |

### CSPM

| FEATURE | DESCRIPTION |
| --- | --- |
| Modifying XQL logic of OOTB cloud security rules | You can now duplicate out-of-the-box (OOTB) cloud security rules, adapting them to your needs by adjusting the underlying XQL logic. |
| Modifying severity of OOTB cloud security rules | You can now modify the severity of out-of-the-box (OOTB) configuration cloud security rules. |
| Renaming of attack path rules | Attack Path cloud security rules have been renamed to Attack Path (Legacy). |

### Data Classification

| FEATURE | DESCRIPTION |
| --- | --- |
| Topic classification | Understand what your files contain at a glance. Cortex now automatically assigns a content-based topic label to each file during data classification, so you can group, search, and prioritize sensitive data by subject matter. File topic classification builds on the data classification engine to surface the main subject inside your files alongside existing sensitivity findings. |

### Data Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Continuous Strata logging authentication | Maintain uninterrupted data logging across commercial and FedRAMP Moderate environments without manual re-authentication prompts every six months. Cortex Cloud now automatically manages secure background authentication for the Strata Logging Service, ensuring continuous data flows. |
| MongoDB Atlas support for Data Security Posture Management | Cortex Cloud Data Security now supports MongoDB Atlas as a data source for Data Security Posture Management (DSPM). You can onboard your MongoDB Atlas deployments to discover, classify, and assess the security posture of the data they store. After you onboard MongoDB Atlas, Cortex Cloud Data Security extends DSPM coverage to MongoDB Atlas alongside the other supported assets, giving you visibility into sensitive data and data security risks across your MongoDB Atlas environment. |

### External Data Ingestion and Management

**Secure S3 log collection**
- DESCRIPTION: Collect logs securely without managing long-lived credentials. You can now authenticate Amazon S3 Log Collection using Workload Identity Federation (WIF), allowing dedicated log collectors to securely connect to AWS without storing long-lived access keys. We’ve updated the onboarding wizard with an authentication selector (supporting Web Identity Federation, Access Key, or STS AssumeRole) and set WIF as the default. You can also update the authentication method on your existing instances at any time.

**Group Marketplace integrations into unified connectors**
- DESCRIPTION: Connect each vendor through a single unified connector instead of dealing with separate data sources and marketplace integrations. On the **Data Sources & Integrations** page, Cortex Cloud now groups related Marketplace integrations into one unified connector per vendor. This allows you to discover, add, and manage all of a vendor's capabilities from a single entry in the catalog. This new connector experience includes the following built-in features: • **Centralized vault credentials**: Authenticate your connectors directly with secret vaults instead of manually entering credentials, extending standard platform credential security across your capabilities. • **Selective service onboarding**: For multi-service connectors, such as Microsoft 365 or Google Workspace, you can choose to onboard the full suite at once or select individual services. Additional services can be enabled later without disrupting your existing configuration.
**NOTE**: New tenants will see this updated experience across the entire catalog. Existing tenants will immediately get this new look-and-feel experience for a select number of initial Marketplace integrations.
 |

### Identity Security

**Find Azure access paths**
- DESCRIPTION: Trace exactly which Azure resources an identity can reach, so you can spot risky access before attackers do. The Cortex Graph Search query builder now supports the Can Access relation for Azure, showing the effective permission paths between a source and a target after all allow and deny rules are applied. You can build these queries directly from the query builder and see each allowed path visualized in the graph.

**Right-size GCP access**
- DESCRIPTION: Reduce your cloud attack surface by removing excessive permissions from Google Cloud Platform (GCP) groups and service accounts. Cortex Cloud now identifies least privileged access recommendations for GCP groups and service accounts, so you can grant only the permissions each identity actually uses.

**Broader effective access coverage**
- DESCRIPTION: See effective access across your entire cloud estate in one place. The Cortex Cloud security graph now answers "Can this resource reach that one?" for every asset type across AWS, Azure, and GCP — not just a limited set. Each access relationship now includes the specific actions an identity or workload can perform, so you can assess real risk without untangling policy complexity.

**Permissions in Graph Search**
- DESCRIPTION: The Cortex Graph Search query builder now supports the Can Access relation for Azure and Google Cloud Platform (GCP), allowing you to trace exactly which resources an identity can reach and spot risky access before attackers do. By expanding to answer "Can this resource reach that one?" for asset types across AWS, Azure, and GCP, the Cortex Cloud security graph provides centralized visibility into effective access across your entire cloud estate. This feature maps the complete permission paths between a source and a target after all allow and deny rules are applied, visualizing each allowed path directly in the graph. Furthermore, each access relationship includes the specific actions an identity or workload can perform, enabling you to assess real risk instantly without untangling policy complexity.

**Trusted domains for CIEM**
- DESCRIPTION: Focus on the entitlement risks that matter by telling Cortex Cloud which identity domains you trust. You can now define trusted domains in Cloud Infrastructure Entitlement Management, so Cortex Cloud suppresses findings and false-positive alerts for identities that belong to those domains. Fewer noisy findings means your team spends time on the access risks that need real attention.

**More cloud secrets in CIEM**
- DESCRIPTION: Cortex Cloud now discovers more types of non-human identity secrets across your Azure and Google Cloud environments, so you can find and secure credentials that were previously invisible. Cloud Infrastructure Entitlement Management (CIEM) ingests and normalizes additional secret asset types, including Azure Entra ID client secrets, Azure storage account keys, Azure Key Vault secrets, Azure and Google Cloud SSH key pairs, and Google Cloud Secret Manager secrets. Each new secret appears in your asset inventory with full overview and identity details, such as first seen, last seen, expiration date, and whether the secret is publicly accessible. You can also see which identities and resources each secret can access or be managed by, so you can investigate exposure and rotate unrotated credentials faster.

### Investigation and Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Attack path discovery with the new graph engine | Detect and prioritize potential attack paths with Cortex Cloud’s new graph detection engine. By continuously analyzing relationships across identities, code, data, workloads, and cloud resources, the graph uncovers how seemingly isolated risks can combine into exploitable attack paths to critical assets. |
| Filter issues by resolution SLA and resolution timer in XQL | Query and filter issues by their resolution service-level agreement (SLA) and resolution timer values using Cortex Query Language (XQL). We now expose the Resolution SLA and Resolution Timer as filterable XQL fields. The Resolution SLA and Resolution Timer XQL schemas also include derived fields, so you can build queries, correlation rules, and dashboards that track whether issues are resolved within their defined SLA goals. |
| Cortex Cloud Consumption dashboard | Track your cloud usage at a glance. You can now monitor your cloud consumption over the last 90 days with a detailed breakdown by workload type and usage details across all your cloud accounts. The new Cortex Cloud Consumption dashboard shows usage trends over 7, 30, and 90-day windows. It enables filtering by date range, cloud provider, account, and asset type, with the past 365 days of data available for custom date ranges. |

### Kubernetes Security

**Streamline onboarding for Kubernetes real-time protection**
- DESCRIPTION: • See your XDR agent version instantly. The K8s Connector now displays your agent version alongside the bundle version.• Skip manual platform selection. The connector automatically detects your node platform type: Standard, Bottlerocket OS, Google Container-Optimized OS, or OpenShift.

****
- DESCRIPTION: 

**Introducing Kubernetes Pods in Cortex Cloud**
- DESCRIPTION: Protect Kubernetes Pods from misconfigurations. Kubernetes Pods deployed directly, or modified by other webhooks after their controller was approved, previously bypassed all compliance and image-trust checks. We now provide complete Kubernetes Pod support across inventory tracking, detailed asset visibility, compliance scanning, admission control prevention, and comprehensive container inspection. This closes critical security gaps identified by customers running workloads directly as pods instead of through controllers.• **Pods in Cortex Cloud inventory**: Cortex Cloud now provides a dedicated asset page for Kubernetes Pods in the inventory. The Kubernetes Pods page includes a relationship graph that shows how a pod connects to related Kubernetes resources. Pods are now available on **Search Graph** as well for discovery and investigation.• **Containers table**: Added a new **Containers** tab for Kubernetes Pod Group assets in Cortex Cloud Inventory, providing complete visibility into pod composition and container details. Use the Kubernetes Pod to investigate the security posture of individual pods and the containers that run in each pod.• **Collection & Modeling**: Implemented pod collection in the inventory with performance optimization for large clusters and pod-to-runtime-image relationships for complete asset tracking. This supports both K8s Connector agent and K8s Agentless deployments.• **Compliance & Rules**: Added Kubernetes Pod support to the compliance views, including system-rule validation for pod-scoped rego rules. This enables compliance checks on pods alongside traditional workload controllers. Custom compliance rules now support pods.• **Prevention & Admission Control**: Kubernetes Pods are now supported as part of CWP rules and policies, enabling the admission controller to block non-compliant pods and prevent misconfigurations at creation time.
**NOTE**: A Kubernetes Pod Group asset represents all the identical pod replicas of a Kubernetes workload in a single unique inventory asset. The uniqueness is derived by the Kubernetes workload owner unique identifier.
 |
| Cluster deployment method visibility                      | Understand how your clusters are being connected and scanned by Cortex Cloud. The cluster inventory now displays the deployment method (Agentless, Connector or None) for each cluster, along with connectivity status. This gives you immediate visibility into your scanning infrastructure and helps you identify which clusters are using agentless scanning versus connector-based approaches and which clusters are not connected at all.
|
| Agentless Kubernetes security for GCP and Azure           | Automatically onboard and secure all Kubernetes clusters across your GCP and Azure accounts without manual deployment. Monitor cluster inventory, vulnerabilities, malware, secrets, and misconfigurations, automatically discovering new clusters as they are added to your account.
|

### Marketplace Content Changes

| FEATURE | DESCRIPTION |
| --- | --- |
| Built-in Cortex automation commands | Execute essential playbook commands instantly without manual setup overhead. Built-in commands replace the older **Core Investigation and Response** and **Cortex Platform - Core** integrations while maintaining full functionality and improving performance. |
| Unified AWS cloud security automation | Consolidate your AWS cloud security management into a single comprehensive content pack to streamline operations. The updated AWS cloud pack now includes coverage for security services, eliminating the need to deploy multiple separate packs for AWS CloudWatch Logs, Systems Manager, and Network Firewall. |

### Serverless

| FEATURE | DESCRIPTION |
| --- | --- |
| Enhance security visibility for serverless layers | Secure your serverless architecture by gaining full visibility into vulnerabilities hidden within your shared code dependencies. The Vulnerabilities tab in your Lambda function now includes a Layers view, which breaks down security issues present in your reusable component packages. This allows you to quickly identify and update vulnerable Layers, instantly securing all associated functions. |

