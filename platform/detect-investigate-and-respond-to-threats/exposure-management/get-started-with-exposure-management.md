# Get started with Exposure Management
> Set up Cortex Exposure Management with scanners, integrations, policies, security controls, and automation.
Applies to: XSIAM XDR CLOUD-RT
Topics: exposure-management
src: cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/get-started-with-exposure-management, cortex-xdr/detect-investigate-and-respond-to-threats/exposure-management/get-started-with-exposure-management, cortex-cloud-runtime-security/exposure-management/exposure-management/get-started-with-exposure-management

Complete the steps in this section to set up Exposure Management and begin to customize it to meet your organization's unique requirements. All of these steps are optional, but recommended.

| Step | Description | More information |
|---|---|---|
| Step 1: Configure the Cortex Network Scanner and other Palo Alto Networks sensors | These sensors scan your environment and ingest vulnerabilities so you can review, prioritize, and take action on them from one central location. |

[only XSIAM XDR]

- [Attack Surface Testing](../attack-surface-management/attack-surface-management-detections/attack-surface-testing.md)

[/only]

[only CLOUD-RT]

- Attack Surface Testing

[/only]

- [Cortex XDR agents](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents.md)

- Cortex Agentless Scanner

[only XSIAM CLOUD-RT]

- [Container Registry Scanning](../../cloud-security/container-registry-scanning.md)

[/only]

[only XSIAM]

- Cortex Serverless Function Scanner

[/only]

[only XDR]

- Cortex Container Registry Scanner

- [Cortex Serverless Function Scanner:](../../cloud-security/overview-1/set-up-serverless-function-protection.md)

[/only]

[only XSIAM XDR]

|
| Step 2: Configure third-party integrations | Exposure Management can ingest vulnerabilities from Tenable.io, Tenable.sc, Rapid7 InsightVM, and Qualys VMDR scanners. | [Ingest assets and vulnerabilities from third-party applications](ingest-assets-and-vulnerabilities-from-third-party-applications.md) |
| Step 3: Ingest assets and vulnerabilities using the API | The Vulnerability Ingest API imports vulnerabilities and assets from your third-party tools directly into your asset inventory and vulnerability management workflows. | [Ingest assets and vulnerabilities from third-party applications](ingest-assets-and-vulnerabilities-from-third-party-applications.md) |
| Step 4 Enable Attack Surface Testing (AST) | AST validates that vulnerabilities are exposed to the internet and provides additional context for compensating controls. | [Attack Surface Testing](../attack-surface-management/attack-surface-management-detections/attack-surface-testing.md) |
| Step 5: Review vulnerability policies | Review the out-of-the-box vulnerability policies and create custom policies to define which vulnerabilities trigger creation of an issue or other actions. | [Vulnerability policies](../vulnerability-management/vulnerability-policies.md) |
| Step 6: Review attack surface rules | Attack surface rules determine which attack surface management (ASM) findings create issues. Review the default enabled attack surface rules and enable or modify rules as needed. | [Attack surface rules](../attack-surface-management/attack-surface-management-detections/attack-surface-rules.md) |
| Step 7: Set up asset groups | Asset groups can be used to:

[/only]

[only CLOUD-RT]

- [Cortex Serverless Function Scanner](../../serverless-function-posture-security/serverless-function-posture-security.md)

|
| Step 2: Configure third-party integrations | Exposure Management can ingest vulnerabilities from Tenable.io, Tenable.sc, Rapid7 InsightVM, and Qualys VMDR scanners. | [Ingest assets and vulnerabilities from third-party applications](ingest-assets-and-vulnerabilities-from-third-party-applications.md) |
| Step 3: Ingest assets and vulnerabilities using the API | The Vulnerability Ingest API imports vulnerabilities and assets from your third-party tools directly into your asset inventory and vulnerability management workflows. | [Ingest assets and vulnerabilities from third-party applications](ingest-assets-and-vulnerabilities-from-third-party-applications.md) |
| Step 4 Enable Attack Surface Testing (AST) | AST validates that vulnerabilities are exposed to the internet and provides additional context for compensating controls. | Attack Surface Testing |
| Step 5: Review vulnerability policies | Review the out-of-the-box vulnerability policies and create custom policies to define which vulnerabilities trigger creation of an issue or other actions. | [Vulnerability policies](../../vulnerability-management/vulnerability-policies.md) |
| Step 6: Review attack surface rules | Attack surface rules determine which attack surface management (ASM) findings create issues. Review the default enabled attack surface rules and enable or modify rules as needed. | [Attack surface rules](../attack-surface-management/attack-surface-management-detections/attack-surface-rules.md) |
| Step 7: Set up asset groups | Asset groups can be used to:

[/only]

- define the scope of vulnerability policies

- configure scope-based access control (SBAC), so users only see vulnerabilities for the assets they own

| [Asset Groups](../asset-management/asset-groups.md) |
| Step 8: Enable issue enrichment and remediation automation | Install the Exposure Management Content pack to enable remediation owner information to be added to some issues automatically and automated remediation of some ASM issues. | [Deploy ASM and Exposure Management enrichment and remediation automation functionality](../attack-surface-management/deploy-asm-and-exposure-management-enrichment-and-remediation-automation.md) |
