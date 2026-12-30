# Get started with Exposure Management

Path: Cortex Cloud Runtime Security > Exposure Management > Get started with Exposure Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/exposure-management/exposure-management/get-started-with-exposure-management
Products: exposure-management, cortex-cloud, cortex-cloud-runtime
Summary: Set up Cortex Cloud Runtime Exposure Management with scanners, integrations, policies, security controls, and automation.
Complete the steps in this section to set up Exposure Management and begin to customize it to meet your organization's unique requirements. All of these steps are optional, but recommended.

- Step 1: Configure the Cortex Network Scanner and other Palo Alto Networks sensors: Attack Surface Testing
- Step 1: Configure the Cortex Network Scanner and other Palo Alto Networks sensors: [Cortex XDR agents](../../endpoint-security/install-and-manage-endpoints/manage-endpoint-protection.md)
- Step 1: Configure the Cortex Network Scanner and other Palo Alto Networks sensors: Cortex Cloud Agentless Scanner
- Step 1: Configure the Cortex Network Scanner and other Palo Alto Networks sensors: [Container Registry Scanning](../../registry-scanning/registry-scanning.md)
- Step 1: Configure the Cortex Network Scanner and other Palo Alto Networks sensors: [Cortex Serverless Function Scanner](../../serverless-function-posture-security/serverless-function-posture-security.md)
- Step 2: Configure third-party integrations: Exposure Management can ingest vulnerabilities from Tenable.io, Tenable.sc, Rapid7 InsightVM, and Qualys VMDR scanners. — [Ingest assets and vulnerabilities from third-party applications](ingest-assets-and-vulnerabilities-from-third-party-applications.md)
- Step 3: Ingest assets and vulnerabilities using the API: The Vulnerability Ingest API imports vulnerabilities and assets from your third-party tools directly into your asset inventory and vulnerability management workflows. — [Ingest assets and vulnerabilities from third-party applications](ingest-assets-and-vulnerabilities-from-third-party-applications.md)
- Step 4 Enable Attack Surface Testing (AST): AST validates that vulnerabilities are exposed to the internet and provides additional context for compensating controls. — Attack Surface Testing
- Step 5: Review vulnerability policies: Review the out-of-the-box vulnerability policies and create custom policies to define which vulnerabilities trigger creation of an issue or other actions. — [Vulnerability policies](../../vulnerability-management/vulnerability-policies.md)
- Step 6: Review attack surface rules: Attack surface rules determine which attack surface management (ASM) findings create issues. Review the default enabled attack surface rules and enable or modify rules as needed. — [Attack surface rules](../../cloud-attack-surface-management/attack-surface-management-detections/attack-surface-rules.md)
- Step 7: Set up asset groups: define the scope of vulnerability policies
- Step 7: Set up asset groups: configure scope-based access control (SBAC), so users only see vulnerabilities for the assets they own
- Step 8: Enable issue enrichment and remediation automation: Install the Exposure Management Content pack to enable remediation owner information to be added to some issues automatically and automated remediation of some ASM issues. — [Deploy ASM and Exposure Management enrichment and remediation automation functionality](../../cases-and-issues/investigation-and-response/automation.md)
