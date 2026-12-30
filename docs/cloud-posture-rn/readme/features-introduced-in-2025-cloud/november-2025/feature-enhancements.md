# Feature Enhancements

Path: Cortex Cloud Posture Management Release Information > Features introduced in 2025 > November 2025 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cloud-posture-management-rn/readme/features-introduced-in-2025-cloud/november-2025/feature-enhancements
Products: cortex-cloud, cortex-cloud-posture
**General**

- Oracle Cloud Infrastructure (OCI) support in Cloud ASM: You can now view and onboard unmanaged OCI services in Cloud ASM, providing broader visibility into your unmanaged cloud.
- In-product support case creation: You can now open a support case directly within Cortex Cloud, making it easier to provide all the necessary context for a quicker resolution. This streamlined process allows you to record your screen to recreate the issue, and automatically includes relevant console logs and tenant details like license information. Providing these details upfront helps us resolve your issues even faster.
- Expanded Asset Group scoping: Scope-Based Access Control (SBAC) has been enhanced to provide more granular control over your access policies. You can now define Asset Groups that include the Business Application Names attribute for scoping definitions.
- Support for existing AWS CloudTrail and S3 buckets: To reduce extra costs and avoid data duplication, you can now onboard your AWS environment and configure Cortex Cloud to use your organization's existing CloudTrail and S3 buckets.
- Cortex Cloud log ingestion and licensing update: We’ve enhanced cloud log ingestion to align more closely with our licensing model, making data collection more streamlined and scalable. Customers now receive a GB allowance for log ingestion based on the number of licensed workloads, with Cortex Cloud customers able to purchase additional capacity. This update ensures log ingestion is tied directly to license entitlements while providing flexibility to scale log volume as organizational needs evolve.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Reports: Preserves all custom reports for immediate compliance and reporting.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Out-of-the-box policies labels are now categorized as default Application Security rules labels.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Custom policies are now categorized as custom Application Security rules.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Enforcement rules are now categorized as Application Security policies.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Developer suppressions remain categorized as Developer suppressions.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Git History &amp; Validate Secrets remain categorized as Git History &amp; Validate Secrets.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: Scanned branches remain categorized as Scanned branches.
- Reduced manual setup time with automated configuration transfers from Prisma Cloud: AppDNA Discovery criteria are now categorized as Applications Criteria.

**General - Vulnerability Management**

| Feature | Description |
| --- | --- |
| Cortex Vulnerability Block Grace Period | Enhancements to Cortex Vulnerability Management allow you to establish a block grace period when creating prevention policies. Grace periods are based on the fix date and temporarily override the blocking action of a policy when new vulnerabilities are found. You can configure a uniform grace period for all severities or provide different settings for each severity. When grace periods are configured, findings trigger as normal, notifying you that a vulnerability exists in your environment. The block action is suppressed for the number of days specified, giving you time to mitigate the vulnerability. |
| Cortex Vulnerability Risk Score | The Cortex Vulnerability Risk Score (CVRS) is a dynamic vulnerability risk-scoring approach that helps you prioritize vulnerabilities. CVRS uses critical organization-specific information along with public vulnerability intelligence to provide a tailored, accurate risk score for each vulnerability alert and finding. |
| Vulnerability Management Enhancements | Updates to the Vulnerability Management UI help you contextualize risk and prioritize remediations. The following enhancements are included: - The side-panel now includes actionable insights such as Issue Details, Recommended Actions, and Remediations to help you quickly triage and resolve issues. - Right click on any issue to take quick actions, and generate a CSV export if required. - You can access the Vulnerabilities tab on any Kubernetes worker or master node to view the max severity associated with the node, top three nodes by severity, plus a graphical view of vulnerabilities by severity. |

**CNAPP**

| Feature | Description |
| --- | --- |
| New one-click automations | Instantly resolve critical security risks and misconfigurations like publicly accessible S3 buckets. This new feature helps teams streamline their security operations by automatically correcting risks across AWS, GCP, and Azure. |
| Expanded cloud security playbooks | These playbooks provide automated, multi-step responses for cloud posture issues. They can be fully automated or include human approval, helping teams orchestrate comprehensive security responses. |
| Unified cloud security platform | This platform simplifies management and improves visibility across your entire environment. With an expanded asset inventory, 160+ new APIs and services, and a new XQL view-only feature for CSPM and CIEM rules, it's easier than ever to manage policies, track alerts, and ensure compliance for FedRAMP tenants and other security domains. |

**Data Classification**

| Feature | Description |
| --- | --- |
| False positive reporting | During the classification process, false positive classification can occur. You can now report any false positives directly from the specific object or in a new section in the Submit a Support Case feature of Cortex Cloud, located in the Help area. This feature will be available with Batch 4 (November 23, 2025). |

**Data Security**

| Feature | Description |
| --- | --- |
| Cortex Cloud Data Security for on-premise environments | The DSPM Fileshare applet is now available as part of the Broker VM applet options and supports the classification of NFS and SMB file shares. |
| Scanning settings updated with cadence | Setting the classification cadence for assets according to asset type is now available in Cortex Cloud Data Security. |

**Identity Security**

| Feature | Description |
| --- | --- |
| Role chaining permissions | Allows the creation of role chaining policies. Role chaining permits one role to allow the assumption of another role, therefore creating possibilities of lateral movements and privilege escalations. |
| Access table simple and advanced mode | An access table now meets the needs of two use cases: the high-level purpose of an asset, and a table that allows deeper investigations into which exact actions are granted. Access table views can now be switched accordingly from simple to advanced. |
| How to create custom identity detection rules | Now you can create custom detection rules, which allow you to customize identity and permissions scenarios. |

**Broker VM**

**Version 29.0.71 (reboot required)**

For more information on maintenance releases, see [Maintenance releases](../../maintenance-releases.md)

| Feature | Description |
| --- | --- |
| Broker VM support for Spain’s Esquema Nacional de Seguridad (ENS) National Security Framework | The Broker VM has been updated to comply with Spain’s Esquema Nacional de Seguridad (ENS) National Security Framework. You must enable the option Only use recommended cipher suites to meet the ENS regulation. This new setting is located in the Advanced Settings section, which you can access when configuring the Broker VM using its URL. |

**Cortex Query Language (XQL)**

| Feature | Description |
| --- | --- |
| Lookup datasets enhancement | Cortex Cloud has implemented a fix to improve lookup dataset queries and provide better flexibility with managing your data. Now, when you create or add data to a lookup dataset using the target stage, the _time field won't be included by default unless you explicitly add it with the fields stage. |

**API**

| Feature | Description |
| --- | --- |
| User and role APIs | We are introducing new APIs to give you greater flexibility to automate and scale your user management workflows. Included are new APIs that allow you to manage user roles, update API keys, and add or remove role and scope assignments for users. |

**CWP**

**New SBAC Support for Cloud Workload Policies**
- Description: Security administrators can now use Scope-Based Access Control (SBAC) to manage access to Cloud Workload Policies. This new functionality, used in conjunction with required RBAC permissions, ensures that when users are scoped they can only view policies.

**Secure your Windows VM disks (NTFS) in OCI before deployment**
- Description: Gain zero-day security for your Windows VM disk images in Oracle Cloud Infrastructure (OCI). The agentless scanning capability has been extended to analyze Windows (NTFS) disk images in OCI. This allows you to find and remediate vulnerabilities and misconfigurations in the base OS and software before an instance is ever run, reducing operational overhead and eliminating risk.

**Track image source and registry-related risks with the enhanced container information model**
- Description: Gain deep, actionable insight into your container supply chain by instantly tracing the exact registry and repository source for any running image. Enhancements to the container image model enable powerful, precise graph searches that immediately link runtime security findings back to their source repository and registry. This means you can now answer complex audit and security questions such as, which registry images are deployed in runtime, instantly.

**Improved scanning of GKE nodes with agentless scanning of Container-Optimized OS (COS) from Google**
- Description: Agentless Disk Scans (ADS) can now scan GKE nodes with COS partitions for vulnerabilities, malware, secrets, and compliance issues.

**Address security coverage blind spots with new filters for compute assets**
- Description: Gain immediate visibility into your workload security status and ensure zero gaps in coverage. The following new filters are available on the Container Images, VM Instances, and VM Images tabs of the Inventory. All Assets page: - Scanners: Filter assets that are being monitored by specific security scanners (example: Agentless, XDR for Cloud, Registry, and CI). If the asset has not been scanned by one of this scanners the column value will be empty. This column is hidden from the view by default. - Last Scan: Filter assets by when they were last scanned by any scanner. This allows you to pinpoint workloads that have not been scanned recently, ensuring continuous security and compliance. If the asset has not been scanned, this field is hidden from the view.

**Support for Scanning Azure legacy images.**
- Description: We have added support for scanning Azure legacy images. This update enhances image scanning coverage and helps ensure compliance across older VM images.

**Policies & Rules: Support CWP Collections Groups & Improved Policies Flow**
- Description: We've enhanced CWP Policy management with a streamlined user experience and enhanced integration of CWP Asset Groups. This update makes policy definition more intuitive, efficient, and easier to scope precisely to your cloud workloads. Key improvements include a redesigned UI, support for creating new asset groups, default predefined asset scopes, support for multi rules selection, and dynamic policy summaries.

**Agentless Scanning for Container Registries**
- Description: Cortex Cloud now supports direct integration with various container registries to enable agentless scanning of container images. This enhancement helps ensure consistent security and comprehensive protection for containerized applications across all environments by identifying vulnerabilities, malware, and secrets. The integrations are independent of the cloud account onboarding process and includes a streamlined, user-friendly connector configuration experience. You can now connect Cortex Cloud to the following container registries: - Docker Hub - GitLab Container Registry - Harbor Registry - Sonatype Nexus Repository Manager

**Registry Scanning for OCI Artifact Registry**
- Description: You can now enable and configure container registry scanning for Oracle Cloud Infrastructure (OCI) Artifact Registry when onboarding cloud accounts. This capability helps enhance security posture across your containerized workloads. With registry scanning enabled, you can: - Identify and remediate risks early in the development cycle. - Enforce security policies for container images. - Prevent non-compliant images from being deployed to production environments. You can configure registry scanning in two ways: - During onboarding: Select the Registry Scanning option under Additional Security Capabilities when adding a new OCI cloud account. - Post-onboarding: Edit the settings of an existing onboarded account to enable registry scanning.

**Defining container image trust compliance policies**
- Description: Using the new Trusted Images policy wizard, you can select the trust criteria that are important to your organization. Policies can be defined with criteria like the image source, base image, and security scan status. Cortex can alert you about attempts to run untrusted images, or even block untrusted images from running, ensuring your images meet your defined standards and align with security guidance.

**KSPM**

| Feature | Description |
| --- | --- |
| Support of self-managed OpenShift | We've expanded our Kubernetes Security Posture Management solution’s capabilities to include self-managed OpenShift clusters, enabling comprehensive discovery of their resources into the Unified Asset Inventory, and full support for CWP compliance rules. This enhancement provides greater discoverability and visibility and strengthens the security posture of your self-managed OpenShift environments. |
| Unified Kubernetes onboarding | We’ve streamlined the Kubernetes onboarding process into a single, easy-to-use wizard. Now you can discover all available security capabilities based on your license, configure everything in one flow, and deploy your entire solution with one consolidated installer. |
| Kubernetes support on ARM nodes | You can now extend your Kubernetes posture management solution’s coverage to environments running on ARM architecture. |
| Kubernetes support for proxy | Extend your security coverage to more of your clusters, regardless of their network configuration. The Kubernetes Security Posture Management solution can now be installed in Kubernetes environments behind an HTTP/HTTPS proxy gateway with no authentication, as well as with basic authentication. |

**Automations**

- Install content from Marketplace: You can now browse and install content packs directly from the Marketplace page, which provides improved visibility into all available content. This allows you to easily discover and install the right content packs to fit your specific security workflows.
- Dismiss alerts for non-configured playbook components: When setting up playbooks, you can now dismiss alerts for components you don't need, such as specific scripts, and commands, in addition to sub-playbooks. This allows you to reduce visual noise and makes it easier to focus on the tasks that require configuration. Alerts can be dismissed in both system and custom playbooks, and you do not need to edit or duplicate a system playbook to dismiss an alert.
- Recommended Quick Actions: Recommended Quick Actions enable you to receive contextual and diverse automation recommendations directly within issue response workflows. Recommendations accelerate issue response and drive automation adoption by guiding users to the most relevant and efficient actions.
- Auto populate command and Quick Action parameters: On-demand enrichment from the Unified Asset Inventory (UAI) enables commands and Quick Actions to remain dynamic and adaptable. Any attribute in the UAI, not just those hardcoded into the issue schema, can be accessed when needed for automation execution. This improves flexibility and reduces the need for playbooks to retrieve relevant data.
- Unique task logos: Boost clarity, quickly distinguish between integration commands, custom scripts, and system actions with playbooks that display unique logos and content pack indicators.
- Streamlined playbook development with drag-and-drop functionality: Streamline your playbook development using drag-and-drop to build automation flows. This enhancement enables creating and organizing your playbooks faster by simply dragging tasks from the side panel directly onto the canvas.
- Enhanced automation for cloud security: To expand your ability to automate responses in the cloud, new commands and Quick Actions are now available for AWS, GCP, and Azure integrations. This enables building more comprehensive playbooks to manage and remediate cloud security issues.
- AI Script Generator: Generate high-quality Python scripts quickly and efficiently with the AI Script Generator. Its built-in testing panel lets you validate and refine the code generated from natural language, ensuring accuracy and significantly reducing the time spent on manual development.
- Choose integration instance for Quick Actions: When running a Quick Action on demand or as part of an automation rule, you can now select a specific integration instance to use, enabling more efficient and targeted response.
- Automation Exclusion Center enhancements: Hard user remediation and soft user remediation automation exclusion policies can now reference asset groups. User accounts are automatically categorized into asset groups, eliminating the need for manual list updates and ensuring that automation exclusion policies remain up-to-date.
- Automation Exclusion Center enhancements: Reference multiple lists and asset groups in the same policy, providing maximum flexibility.
- Automation Exclusion Center enhancements: New role permissions enable you to allow non-admin users the ability to view or edit policies in the Automation Exclusion Center. This allows admins to delegate policy management to non-admin users without granting full admin level system access, and provides admins more time to focus on other critical responsibilities.
- Automation Exclusion Center enhancements: Automation Exclusion policy overrides provide greater control and responsiveness. You can now permit policy overrides on specific automation exclusion policies, enabling analysts to manually run commands on critical assets as needed. You can also configure policies without overrides, providing a balance of security and operational flexibility.
- Automation Exclusion Center enhancements: With RBAC for lists, you can now define one or more roles that can view or edit a list, mitigating the risk of unauthorized or accidental changes to lists of critical assets.
- Automation Exclusion Center enhancements: New condition-based policies offer more versatility and precision for enforcing automation exclusions. You can now use lists with dynamic matching operators, such as starts with, ends with, and doesn’t include. Dynamic matching operators allow you to apply automation exclusion policies to entire naming patterns, such as regional endpoints or internal domains, simplifying management and improving coverage.

**ASPM**

- Expanded Supply Chain security and visibility: **Added the Supply Chain Catalog**: Provides a centralized registry of recognized supply chain tools and their associated risk factors. You can cross-reference Cortex Cloud–recognized tools with those detected in your environment to identify coverage gaps and benchmark the effectiveness and security posture of your supply chain
- Expanded Supply Chain security and visibility: **Expanded tool coverage**: Expanded the supported tool types recognized within the catalog to provide comprehensive coverage across your cloud environments and custom scripts:
- **Azure Extensions**: Visibility and risk assessment for components integrated via Azure DevOps (ADO) extensions
- **Remote Scripts/URLs**: Recognition and analysis of security implications from external or remote scripts and URLs referenced in your pipelines
- **CircleCI Orbs**: Comprehensive scanning and cataloging of reusable CircleCI configuration components (Orbs)
- Expanded Supply Chain security and visibility: **Azure Extensions**: Visibility and risk assessment for components integrated via Azure DevOps (ADO) extensions
- Expanded Supply Chain security and visibility: **Remote Scripts/URLs**: Recognition and analysis of security implications from external or remote scripts and URLs referenced in your pipelines
- Expanded Supply Chain security and visibility: **CircleCI Orbs**: Comprehensive scanning and cataloging of reusable CircleCI configuration components (Orbs)
- Expanded Supply Chain security and visibility: **New risk assessment capabilities**: These new features to help you assess and manage your supply chain risks:
- **Risk Factors**: Identify and prioritize risks for cataloged tools and components by potential impact and exploitability
- **PAN Insights**: Mitigation recommendations based on risk factors to address relevant supply-chain threats
- **Comments**: Support for adding comments directly to catalog items, enabling collaboration and internal notes between security and development teams regarding component usage, justification, or deprecation status
- Expanded Supply Chain security and visibility: **Risk Factors**: Identify and prioritize risks for cataloged tools and components by potential impact and exploitability
- Expanded Supply Chain security and visibility: **PAN Insights**: Mitigation recommendations based on risk factors to address relevant supply-chain threats
- Expanded Supply Chain security and visibility: **Comments**: Support for adding comments directly to catalog items, enabling collaboration and internal notes between security and development teams regarding component usage, justification, or deprecation status
- Automated bulk application creation using cloud tags: **Automatic asset enrichment**: All generated applications are enriched with code, build, deploy, and runtime assets using a relationship algorithm
- Automated bulk application creation using cloud tags: **Dedicated Criteria page**: A single view allowing you to define and manage criteria with full transparency and traceability
- Automated bulk application creation using cloud tags: **Automated business metadata**: Map tags to automatically populate key business fields, such as criticality, owner, and business unit
- Application-based scope & policy enforcement: **Granular access control (Blacklisting)**: Users are implicitly denied access to any data they aren't explicitly entitled to. Permissions are consistently enforced across all actions, limiting access to authorized applications only
- Application-based scope & policy enforcement: **Application-level policy enforcement**: Policies can be scoped by Application Name, ensuring that findings become issues only when they are tied to assets that belong to an application. This allows users to reduce noise and control overhead by focusing enforcement on the most relevant assets
- Application-based scope & policy enforcement: **Richer contextual visibility**: An Application Name filter lets you scope dashboards, assets, issues, and scan results by a specific application, enabling focused investigations, faster remediation, and easier compliance monitoring
- Issue severity SLAs: **Flexible SLA definitions**: Set a number of days for an issue to become Overdue if not addressed
- Issue severity SLAs: **Approaching status**: Define how many days before an issue is overdue to mark it as Approaching. This acts as an early warning so you can prioritize issues before they become overdue
- Issue severity SLAs: **Track your progress**: Monitor the status of each issue to ensure it stays On Track. This provides a high-level overview of issue health, preventing them from falling through the cracks
- Issue severity SLAs: **New SLA Status column**: The Application Security issues tables now include a sortable and filterable SLA status column
- Issue severity SLAs: **Improved context**: Use the new SLA status alongside the existing Creation Time column to better understand which issues need immediate attention
- Runtime-context policies: **Improved policy flow in the policy wizard**: Added a clear distinction between code scanner and CI/CD configuration risks, and a summary stage, to better understand a policy's impact
- Runtime-context policies: **Efficiency summary in a policy side-card**: The new summary shows how many actions each policy has taken in total and in the last seven days
- Enhanced prioritization with the new Urgency metric: **Urgency details**: Explains the specific code-to-cloud data used to determine the issue's urgency
- Enhanced prioritization with the new Urgency metric: **Code-to-Cloud graph**: A new visualization that maps the relationships between your code and cloud assets, illustrating the exact connections that led to the urgency value

**Code Scanners**

- Added SCA support for PHP and Rust languages: Discovers dependencies by parsing `composer.json` and `composer.lock`
- Added SCA support for PHP and Rust languages: Provides full SBOM coverage, including transitive dependencies
- Added SCA support for PHP and Rust languages: Detects vulnerabilities and license risks
- Added SCA support for PHP and Rust languages: Offers guided remediation for identified vulnerabilities
- Added SCA support for PHP and Rust languages: Discovers dependencies by parsing `Cargo.toml` and `Cargo.lock`
- Added SCA support for PHP and Rust languages: Provides full SBOM coverage, including transitive dependencies
- Added SCA support for PHP and Rust languages: Detects vulnerabilities, licenses, and operational risks
- Added SCA support for PHP and Rust languages: Offers guided remediation for identified vulnerabilities
- Integrate Secrets scans into Git Hooks: **Pre-Commit hooks** (client-side): Integrate scanners as pre-commit hooks into your developer workflows to scan for secrets issues on your machine before you complete a local commit
- Integrate Secrets scans into Git Hooks: **Pre-Receive hooks** (server-side): Integrate scanners as pre-receive hooks into your repository settings to scan for secrets exposure before code is accepted into the remote repository

**Compliance**

- Compliance assessment now shows UAI-supported asset fields: The asset fields in your assessment profile reports now include fields from the Unified Asset Inventory (UAI). This enhancement provides a more comprehensive view of your assets, giving you more data to analyze and report on, which strengthens your compliance posture.
- New compliance standards: CIS Amazon Linux 2 STIG
- New compliance standards: CIS Microsoft Windows 11 Enterprise
- New compliance standards: CIS Windows Server 2016
- Updated compliance standards: CIS AKS Benchmark
- Updated compliance standards: CIS EKS Benchmark
- Updated compliance standards: CIS GKE Benchmark
- Immediate initial view of compliance results without configuration: You can now immediately view your compliance posture without any initial configuration. A new default policy automatically displays compliance results and generates issues according to common industry standards. Previously, you had to define an assessment profile before viewing compliance posture and generated issues in the Compliance Results view.
- New policy to generate issues for all workload security rules with "Critical & High" severity: A new, out-of-the-box misconfiguration policy automatically creates Issues for workload rules with Critical or High severity ratings. This feature allows you to immediately prioritize and address the most significant compliance risks, helping you improve your security posture with no configuration required.
- Improved compliance rule migration: When migrating rules from Prisma Cloud to Cortex Cloud, you'll now receive error codes for clearer troubleshooting. Additionally, the rule severity is now accurately based on the original rule definition, not the highest severity found in Prisma Cloud, ensuring your compliance data is more precise post-migration.

**Serverless**

| Feature | Description |
| --- | --- |
| Malware and secrets scanning for serverless functions | Enhancing your ability to detect and protect against threats in serverless functions, Cortex now provides malware and secrets scanning for serverless functions across AWS, GCP, and Azure. |
