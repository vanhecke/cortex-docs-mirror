# Feature Enhancements

Path: Cortex Cloud Posture Management Release Information > Features introduced in 2026 > July 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cloud-posture-management-rn/readme/features-introduced-in-2026-cloud/july-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-posture
Part: 2 of 4
### Access Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Fully restrict credentials access | Enforce a strict least-privilege model by completely revoking access to stored secrets. Administrators can now set the **Credentials** permission to **None**, which hides the **Credentials** page, blocks the related public API endpoints, and stops users from referencing saved credentials in integrations, scripts, and playbooks. |

### AI Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Extend AI posture to Amazon S3 Vectors | Gain visibility into your AI vector storage so you can secure your full AI attack surface. Cortex AI Security Posture Management (AI-SPM) now supports Amazon S3 Vectors. You can discover S3 Vectors buckets and indexes. This coverage helps you assess risk of the data that powers your AI applications. |
| AI Security dashboard | Gain unified visibility into your SaaS AI agents directly from the Cortex Cloud AI Security Dashboard. You can now see SaaS agents alongside cloud AI assets, review their security posture, and act on AI Security Posture Management (AI-SPM) findings from a single view. The AI Security Dashboard surfaces SaaS AI agents from connected services so you can assess and prioritize AI risk without switching tools. |

### API

**Case timeline record APIs**
- DESCRIPTION: With the new Case timeline record APIs, you can retrieve timeline records for a specified case with support for filtering, sorting, and pagination, and add new timeline records to capture case-related events and updates.For implementation details, see:• [Retrieve case timeline records](https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cases-apis/cases?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#post-public_api-v1-case-timeline-case-id)• [Add a case timeline record](https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cases-apis/cases?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#post-public_api-v1-case-timeline-case-id-add_record)

****
- DESCRIPTION: 

**Least privilege access recommendations for assets API**
- DESCRIPTION: The [new API endpoint](https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-infrastructure-entitlement-management-ciem/ciem?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#get-public_api-ciem-v1-assets-assetid-least-privileged-access) returns Least Privilege Access (LPA) recommendations for an asset  based on its existing IAM policies or roles.The endpoint analyzes the asset's activity during a specified lookback period and recommends the minimum set of existing IAM policies or roles required to preserve all observed actions. Use the returned policy or role configuration snippets to remediate over-privileged identities and implement least privilege access.

****
- DESCRIPTION: 

**Asset Management APIs for Business Applications**
- DESCRIPTION: The new endpoints enable you to programmatically identify assets that can be added to or removed from an application, apply manual asset overrides, review override history for auditing and asset lineage, and revert changes using an actionId. These APIs help ensure applications accurately reflect their associated assets while providing full traceability, accountability, and rollback support.- [List addable assets](https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#get-public_api-appsec-v1-application-applicationid-assets-addable)- [List removable assets](https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#get-public_api-appsec-v1-application-applicationid-assets-removable)- [Add or remove assets](https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#post-public_api-appsec-v1-application-applicationid-assets-override)- [List override actions](https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#get-public_api-appsec-v1-application-applicationid-assets-overrides)- [Revert asset override action](https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#delete-public_api-appsec-v1-application-applicationid-assets-overrides-actionid)

****
- DESCRIPTION: 

### ASPM

**Package Explorer**
- DESCRIPTION: You can now discover, evaluate, and govern every open-source and operating system package used across your organization from a single inventory that spans code, build, deploy, and runtime environments. Each package shows an operational risk score grounded in popularity and maintenance data, so you can prioritize remediation by business impact. Open a package side panel to review where it is used, its vulnerabilities, and its operational risk. For high-risk dependencies, request safer alternative package recommendations through Cortex Agentix. Query package intelligence programmatically through a dedicated [API](https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/package-explorer?select=code-weaknesses,secrets,configurations,vulnerabilities,topology#get-get-public_api-appsec-v1-package_explorer-packages-name-versions-version) to integrate it into your own tools and automation workflows.

**Connect Azure DevOps with service principal**
- DESCRIPTION: Cortex Cloud now supports Azure DevOps onboarding via a Service Principal application identity, in addition to existing user authentication and Personal Access Token (PAT) methods. Because a Service Principal is not tied to an individual user, this extends Azure DevOps support to organizations whose security policies mandate non-personal, application-level identities and to automated workflows that require access without human interaction. Additionally, it eliminates the operational risk of integrations breaking when a person leaves the organization or has their account disabled.

### ASPM, Application Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Onboard GitHub with a customer-owned app | Meet strict security mandates and maximize access control by onboarding GitHub with a customer-owned app. You can now onboard GitHub Cloud (SaaS) using a dedicated GitHub App created and owned by your organization, in addition to the shared, Cortex-managed app. Because the app belongs entirely to your organization, it satisfies security policies that mandate organization-owned applications. It also delivers strict tenant isolation, granular control over permissions, and independent revocation, all while preserving the same scanning and remediation capabilities as the shared app. |

### Asset Inventory

**Smart upgrade intelligence for container images**
- DESCRIPTION: Accelerate vulnerability remediation across your container fleet with a new smart upgrade intelligence summary on container image asset cards. For every registry container image, Cortex Cloud now automatically identifies the underlying base OS image and evaluates newer, more secure versions already approved within your corporate registry. Cortex Cloud calculates a container image migration score which weighs security posture improvements against potential operational risks, and automatically recommends the optimal upgrade path with the highest security yield and lowest friction.
In addition, for each vulnerability, Cortex Cloud identifies if the vulnerability is derived from the base OS image or if it was added by the developer as part of the application. By clearly isolating the scope, infrastructure and development teams can filter vulnerabilities to determine exact ownership. This ensures the right team can act quickly to upgrade a specific application package or roll out a new base OS image.
 |
| View container image assets by registry, repository, and tags | For better identification and isolation of specific container image assets, you can now filter by registry, repository, and tags when viewing assets in the asset inventory or exporting lists of assets. You can also query registry, repository, and tag information in the Cortex Data Model (XDM) when you run XQL queries. The new Cortex Data Model fields are xdm.image.container_registry_url, xdm.image.repository, and xdm.image.repo_tag.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Improved stale asset identification and removal               | Cortex Cloud now features enhanced capabilities that optimize how stale or inactive assets are identified and removed across your environment to maintain a highly accurate asset inventory. This minimizes asset noise and reduces management overhead for security teams, ensuring your asset inventory provides precise, up-to-date enterprise visibility.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Asset hierarchy visibility                                    | Investigate and scope cloud assets the way your organization is structured. The asset inventory now displays the full cloud hierarchy path for assets across Amazon Web Services, Google Cloud Platform, Microsoft Azure, and Oracle Cloud Infrastructure, allowing you to use **Hierarchy Path** to filter, sort, search, or build asset groups and enforce Scope-Based Access Control (SBAC).
Asset hierarchy data is only available if you onboard your cloud environment using organization-wide or root-level onboarding; it does not apply to environments configured with single-account or individual onboarding.
                                                                                                                                                                                                                                                                                                                                                                                                             |
| Azure resource group visibility in the asset inventory        | Filter, search, and audit your multi-cloud inventory by Azure resource group fields natively captured within the asset inventory. This resource metadata allows you to track cloud assets by their precise deployment boundaries, build custom asset groups, and enforce Scope-Based Access Control (SBAC).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

### Attack Surface Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Frontier AI-informed detection coverage | Expand protection with new detections shaped by frontier AI attack research. These detections help identify exploitable weaknesses and exposures across external attack surfaces. |
| Asset graph relationships for cloud and ASM data | Understand your security risks clearly by visualizing how your attack surface and cloud assets interact. We mapped external attack surface data to your cloud resources, allowing you to build custom graph searches across AWS EC2 instances, Azure VMs, and Google Compute Engine VMs. |

### Automation

| FEATURE | DESCRIPTION |
| --- | --- |
| Search playbooks by content pack | Find playbooks faster by filtering the Playbook Catalog by content pack. The Search by filter in the Playbook Catalog now includes a content pack option to find playbooks that belong to a specific content pack. |
| Mark playbook tasks as timeline records | Track investigation milestones seamlessly directly from your case timeline. You can now edit specific playbook tasks to display their actions as case timeline records, matching your exact workflow naming conventions, and tag them as evidence to capture critical discovery details at the case level. |
| Compute unit tracking for agentic requests | The Compute Units page now displays the evaluated compute cost for each agentic request to help you plan future resource allocations and understand the full ROI of your AI tools. These entries provide visibility into your AI usage patterns, but are marked as non-billable in the usage table and do not deduct from your current compute unit balance or affect daily limits. |
| Improved agentic playbook predictability with LLM structured outputs | Highly reliable, automated workflows are now easier to maintain by enforcing structured responses for AI prompts within Cortex Cloud playbooks. When configuring an AI prompt, you can optionally choose to use structured output and provide a JSON schema to ensure the model's response matches your required format, allowing subsequent playbook tasks to successfully use the output. |

### Broker VM

**Version 32.0.51 (reboot required)**

For more information on maintenance releases, see [Maintenance Releases](../../maintenance-releases.md).

| FEATURE | DESCRIPTION |
| --- | --- |
| Upgrade applets independently | Deploy updates faster and with minimum dependences. You can now update individual Broker VM applets independently without upgrading the entire Broker VM. This reduces management overhead and delivers immediate enhancements without system-wide downtime. |
| Enforce TLS 1.3 communication | Meet emerging compliance demands and secure your data transmissions against modern threats. Cortex Cloud now supports TLS 1.3 communication between the Broker VM and the server to ensure your environment aligns with strict cybersecurity standards. |
| DB collector Windows authentication | We have added Windows Authentication support to the (MSSQL) Database collector applet to enable secure connectivity in domain environments. The new authentication method supports Kerberos, NTLM and the standard SQL internal authentication. |

### Cloud Onboarding

| FEATURE | DESCRIPTION |
| --- | --- |
| Improved Azure onboarding | Onboard Azure in Cloud Scan mode without depending on a Global Administrator to approve admin consent. We removed the admin consent step, so onboarding is no longer held up waiting for elevated Azure AD approvals. Creating the service principal is now a separate task from onboarding, and you can create it yourself using the method you prefer. Once it exists, enter your Azure tenant ID and Cortex verifies the service principal in the background. This applies to Cloud Scan mode only; in Outpost scan mode, the service principal is created during the outpost creation flow. |
| Coverage charts for onboarding | New coverage charts for discovery and permissions give you instant visibility into your cloud onboarding health. By showing successful versus failed scopes relative to your total environment, the new charts ensure that even isolated errors in massive data sets don't get buried. We've also updated discovery statuses to be coverage-based, giving you a truer reflection of overall account and organization health. |
| Manual Azure onboarding | Gain full control over Azure onboarding with a manual setup flow. Provision the required resources and Azure RBAC permissions yourself, allowing you to meet strict security, compliance, and infrastructure requirements without dependency on Cortex Cloud templates. |
| AWS Control Tower BYOB onboarding | Onboard your AWS Control Tower environments without manual workarounds. We've added custom audit log collection (BYOB) support for audit log buckets hosted in separate Control Tower accounts. |
| Agentless Malware Sandboxing | Unknown files found during registry scans can now be uploaded for detonation in Wildfire. This provides enhanced malware detection and helps secure your cloud environments. The feature is supported across AWS, Azure, and GCP cloud platforms. It is enabled by default for new instances and can be manually enabled for existing instances. |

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

