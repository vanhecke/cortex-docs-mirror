# Reference D: Trigger and actions mapping

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy references > Reference D: Trigger and actions mapping
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/references/reference-d-trigger-and-actions-mapping
Products: cortex-cloud, appsec
Summary: When policies evaluate findings and which actions each trigger supports.
Triggers define when the policy evaluates findings. Actions define what the policy does when a finding matches

### Code Scanners configuration rules

* Select at least **one trigger** and at least **one action per trigger**
* If no code-related finding types are selected in the conditions, code-related triggers are disabled
* If no image-related finding types are selected in the conditions, image-related triggers are disabled
* When the conditions select only Code Weaknesses, Dynamic application testing, or both, **only the Periodic Scan trigger** is available. These finding types come from third-party scanners and are not offered for the PR Scan, CI Code Scan, IDE Scan, or Pre-Receive Scan triggers. Third-party scanners can create issues only; they cannot block
* The **IDE Scan** trigger is available in the wizard when the conditions select IaC Misconfigurations, Secrets, Vulnerabilities, License Issues, Operational Risks, or Malicious Package
* The **Pre-Receive Scan** trigger is available in the wizard when the conditions select Secrets
* With **Pre-Receive Scan**, Block rejects the push, and Report accepts the push and reports the finding to the developer. Pushes to repositories outside the policy scope are not affected
* When a condition group contains only Image Misconfigurations, only the CI Image Scan and Registry Image Scan triggers are available. Image Misconfigurations filters cannot share a condition group with code-only filters; place them in a separate condition group joined with OR
*   When every condition group contains a Reachability filter, only the Periodic Scan trigger is available

    

**Note**: When the conditions mix finding types that a trigger supports with finding types it does not, the trigger stays available, and it evaluates only the supported finding types.

### Code scanners triggers

| Trigger | Available actions | Default behavior |
| --- | --- | --- |
| **PR scan** | Block PR, PR Comment, Create an issue (+ Override Severity) | No action is selected by default |
| **CI Code Scan** | Block CI, CLI Report, Create an Issue (+ Override Severity) | No action is selected by default |
| **Periodic scan** | Create an Issue (+ Override Severity) | — |
| **IDE scan** | Report | No action is selected by default |
| **Pre-Receive scan** | Block, Report | No action is selected by default |

**Note**: The **Report** action shows the result to the developer only. It creates no issue, sends no notification, and opens no ticket.

### Image-category triggers

Available when image-related finding types are selected.

****CI Image scan****
- SDLC stage: Build pipeline (image)
- Shift-left value: High: Scans container images built during CI before they are pushed to a registry or deployed
- Available actions: Block CI, Create an issue (select a severity)
- Use when: Enable when CI/CD pipelines build container images. CI Image Scan detects vulnerabilities, secrets, malware, and image misconfigurations in images at build time

****Image Registry scan****
- SDLC stage: Image registry
- Shift-left value: Image registry \
- Available actions: Baseline: Scans container images stored in registries for vulnerabilities, secrets, malware, and image misconfigurations
- Use when: Create an issue (select a severity)

### CI/CD Configuration Scanners triggers

* The Periodic Scan trigger is the only available trigger. PR Scan and CI Code Scan triggers are not available
* **Important**: CI/CD Configuration Scanners policies cannot include non-CI/CD finding types (such as Secrets, Vulnerabilities, or IaC Misconfigurations). The CI/CD Risks finding type is exclusive to the CI/CD Configuration Scanners policy type. To create policies for non-CI/CD finding types, select the Code Scanners policy type

| Trigger | Available actions | Default behavior |
| --- | --- | --- |
| **Periodic scan** | Create an Issue (+ Override Severity) | he Periodic Scan trigger and the Create an issue action are enabled by default |

### Drift Detection Scanner triggers

* The Periodic Scan trigger is the only available trigger. PR Scan and CI Code Scan triggers are not available
* **Important**: Drift Detection Scanner policies cannot include non-drift finding types (such as Secrets, Vulnerabilities, or CI/CD Risks). The IaC Drift finding type is exclusive to the Drift Detection Scanner policy type. To create policies for non-drift finding types, select the Code Scanners or CI/CD Configuration Scanners policy type

| Trigger | Available actions | Default behavior |
| --- | --- | --- |
| **Periodic scan** | Create an Issue (+ Override Severity) | he Periodic Scan trigger and the Create an issue action are enabled by default |
