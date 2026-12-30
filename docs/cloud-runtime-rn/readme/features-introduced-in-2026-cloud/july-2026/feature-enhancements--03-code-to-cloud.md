# Feature Enhancements

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2026 > July 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/july-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-runtime
Part: 3 of 4
### Code-to-Cloud

| FEATURE | DESCRIPTION |
| --- | --- |
| Code-to-cloud coverage dashboard | You can now see how completely your application code maps to running cloud assets, so you can trust your traceability and close security gaps before they reach production. The dashboard shows coverage percentages in both code-to-cloud and cloud-to-code directions across artifacts and infrastructure. Status views and insights highlight specific gaps, such as repositories without pipelines, untraced runtime images, and cloud assets missing tags. Each insight links directly to the affected assets so you can act on the gap. A coverage widget in the Command Center and a coverage API help you monitor traceability across your environment. |
| Trace lineage per asset | Trace any asset from code to runtime directly on its asset page. The Code to Cloud tab now appears on all supported asset types, including infrastructure as code resources, cloud resources, container and VM images, and running instances. When the traceability path is incomplete, the tab shows which stage is missing and guides you to onboard the source so you can fix risks where they originate. |

### Compliance

| FEATURE | DESCRIPTION |
| --- | --- |
| Improved compliance interface | We overhauled the compliance interface, improving the experience of managing standards and compliance assessments. |
| Audit log events for compliance management actions | Audit log events are now created for all compliance management actions. |
| Compliance metadata for issues and findings | Prioritize remediation by regulatory impact. Cortex Cloud now enriches issues and findings with compliance metadata, so you can see the relevant standards, categories, and controls directly in the issue, finding, and case cards. You can also filter the issues and findings tables by standards, categories, and controls to focus on the frameworks that govern your organization. |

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
| Query asset groups | Simplify security investigations in Cortex Query Language (XQL) with richer context. You can now query asset group information directly in XQL to correlate, filter, and report on your assets more effectively. We added the asset_groups system dataset to help you easily retrieve asset group details within your custom queries. For example, join against the new dataset using the asset group ID to get the asset group name. |

### CSP Onboarding

| FEATURE | DESCRIPTION |
| --- | --- |
| Custom outpost deployment - Limited GA | Customize how outposts are deployed across AWS, Azure, and GCP using your own IAM roles, naming conventions, regions, and egress networking so that outposts fit cleanly into your existing infrastructure and security policies. We added a guided custom outpost flow that lets you provide pre-created resources. Contact Palo Alto Networks support to enable this limited GA feature. |
| Bring your own App Registration (BYOA) for Azure outposts | Outpost deployment in Azure now allows you to pre-define the needed Entra ID application registration by selecting the "Bring your own app registration" option in the Azure Outpost onboarding wizard. |
| Deploy outposts in your network: "Bring your own network" (BYON) - Limited GA | Meet strict network sovereignty requirements for regulated industries by deploying outposts inside your existing networks. You can now bring outposts into your own networks on AWS, Azure, and GCP and route their traffic through your own proxy. The onboarding wizard now supports customer-provided networks, proxies, and certificates. Contact Palo Alto Networks support to enable this limited GA feature. |

### CSPM

| FEATURE | DESCRIPTION |
| --- | --- |
| Modifying XQL logic of OOTB cloud security rules | You can now duplicate out-of-the-box cloud security rules, adapting them to your needs by adjusting the underlying XQL logic. |
| Modifying severity of OOTB cloud security rules | You can now modify the severity of out-of-the-box configuration cloud security rules. |

### Data Classification

| FEATURE | DESCRIPTION |
| --- | --- |
| Topic classification | Understand what your files contain at a glance. Cortex now automatically assigns a content-based topic label to each file during data classification, so you can group, search, and prioritize sensitive data by subject matter. File topic classification builds on the data classification engine to surface the main subject inside your files alongside existing sensitivity findings. |

### Data Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Continuous Strata logging authentication | Maintain uninterrupted data logging across commercial and FedRAMP Moderate environments without manual re-authentication prompts every six months. Cortex Cloud now automatically manages secure background authentication for the Strata Logging Service, ensuring continuous data flows. |
| MongoDB Atlas support for Data Security Posture Management | Cortex Cloud Data Security now supports MongoDB Atlas as a data source for Data Security Posture Management (DSPM). You can onboard your MongoDB Atlas deployments to discover, classify, and assess the security posture of the data they store. After you onboard MongoDB Atlas, Cortex Cloud Data Security extends DSPM coverage to MongoDB Atlas alongside the other supported assets, giving you visibility into sensitive data and data security risks across your MongoDB Atlas environment. |

### Endpoint security

| FEATURE | DESCRIPTION |
| --- | --- |
| CaaS Workloads | Alpine Linux and other musl-based distributions are now supported for container-embedded deployments. |
| Enhanced issue descriptions | Malware issues from the Cortex XDR agent now include a comprehensive description of the detected threat. |
| Improved Linux Agent Resource Management | The Cortex XDR Linux agent now enforces per-component resource limits (CPU and memory) using Linux control groups. This ensures the agent and its subprocesses operate within predictable resource boundaries. Requires Cortex XDR Linux agent 9.3.0 or later. |

### External Data Ingestion and Management

**Secure S3 log collection**
- DESCRIPTION: Collect logs securely without managing long-lived credentials. You can now authenticate Amazon S3 Log Collection using Workload Identity Federation (WIF), allowing dedicated log collectors to securely connect to AWS without storing long-lived access keys. We’ve updated the onboarding wizard with an authentication selector (supporting Web Identity Federation, Access Key, or STS AssumeRole) and set WIF as the default. You can also update the authentication method on your existing instances at any time.

**Group Marketplace integrations into unified connectors**
- DESCRIPTION: Connect each vendor through a single unified connector instead of dealing with separate data sources and marketplace integrations. On the Data Sources & Integrations page, Cortex Cloud now groups related Marketplace integrations into one unified connector per vendor. This allows you to discover, add, and manage all of a vendor's capabilities from a single entry in the catalog. This new connector experience includes the following built-in features: • Centralized vault credentials: Authenticate your connectors directly with secret vaults instead of manually entering credentials, extending standard platform credential security across your capabilities. • Selective service onboarding: For multi-service connectors, such as Microsoft 365 or Google Workspace, you can choose to onboard the full suite at once or select individual services. Additional services can be enabled later without disrupting your existing configuration.
New tenants will see this updated experience across the entire catalog. Existing tenants will immediately get this new look-and-feel experience for a select number of initial Marketplace integrations.
 |
| Device Security data collector                         | Introducing a new data collector called **Device Security**, which collects alerts and device data from Strata Device Security using a new Strata Cloud Manager authentication method. Existing IoT Security data collectors will continue to operate using the legacy authentication method, now labeled **IoT Security (Deprecated)**.
Legacy IoT Security data collectors will be discontinued in the near future. We recommend migrating to the new Device Security data collector to ensure uninterrupted data collection.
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

