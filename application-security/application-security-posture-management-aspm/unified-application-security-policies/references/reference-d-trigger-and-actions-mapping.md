---
description: When policies evaluate findings and which actions each trigger supports.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: Trigger and actions mapping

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

    <br>

**Note**: When the conditions mix finding types that a trigger supports with finding types it does not, the trigger stays available, and it evaluates only the supported finding types.

### Code scanners triggers

| Trigger              | Available actions                                           | Default behavior                 |
| -------------------- | ----------------------------------------------------------- | -------------------------------- |
| **PR scan**          | Block PR, PR Comment, Create an issue (+ Override Severity) | No action is selected by default |
| **CI Code Scan**     | Block CI, CLI Report, Create an Issue (+ Override Severity) | No action is selected by default |
| **Periodic scan**    | Create an Issue (+ Override Severity)                       | —                                |
| **IDE scan**         | Report                                                      | No action is selected by default |
| **Pre-Receive scan** | Block, Report                                               | No action is selected by default |

**Note**: The **Report** action shows the result to the developer only. It creates no issue, sends no notification, and opens no ticket.

### Image-category triggers

Available when image-related finding types are selected.

| Trigger                 | SDLC stage             | Shift-left value                                                                                                                           | Available actions                             | Use when                                                                                                                                                         |
| ----------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CI Image scan**       | Build pipeline (image) | High: Scans container images built during CI before they are pushed to a registry or deployed                                              | Block CI, Create an issue (select a severity) | Enable when CI/CD pipelines build container images. CI Image Scan detects vulnerabilities, secrets, malware, and image misconfigurations in images at build time |
| **Image Registry scan** | Image registry         | Image registry \| Baseline: Scans container images stored in registries for vulnerabilities, secrets, malware, and image misconfigurations | Create an issue (select a severity)           | Enable when monitoring container image registries for newly disclosed vulnerabilities in existing images                                                         |

### CI/CD Configuration Scanners triggers

* The Periodic Scan trigger is the only available trigger. PR Scan and CI Code Scan triggers are not available
* **Important**: CI/CD Configuration Scanners policies cannot include non-CI/CD finding types (such as Secrets, Vulnerabilities, or IaC Misconfigurations). The CI/CD Risks finding type is exclusive to the CI/CD Configuration Scanners policy type. To create policies for non-CI/CD finding types, select the Code Scanners policy type

| Trigger           | Available actions                     | Default behavior                                                               |
| ----------------- | ------------------------------------- | ------------------------------------------------------------------------------ |
| **Periodic scan** | Create an Issue (+ Override Severity) | he Periodic Scan trigger and the Create an issue action are enabled by default |

### Drift Detection Scanner triggers

* The Periodic Scan trigger is the only available trigger. PR Scan and CI Code Scan triggers are not available
* **Important**: Drift Detection Scanner policies cannot include non-drift finding types (such as Secrets, Vulnerabilities, or CI/CD Risks). The IaC Drift finding type is exclusive to the Drift Detection Scanner policy type. To create policies for non-drift finding types, select the Code Scanners or CI/CD Configuration Scanners policy type

| Trigger           | Available actions                     | Default behavior                                                               |
| ----------------- | ------------------------------------- | ------------------------------------------------------------------------------ |
| **Periodic scan** | Create an Issue (+ Override Severity) | he Periodic Scan trigger and the Create an issue action are enabled by default |
