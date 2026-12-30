# Reference H: Action availability by trigger

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy references > Reference H: Action availability by trigger
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/references/reference-h-action-availability-by-trigger
Products: cortex-cloud, appsec
Summary: Which actions are available for each trigger.
### Code scanners

| Action | PR Scan | CI Code Scan | Periodic Scan |
| --- | --- | --- | --- |
| **Block PR** | ✓ | ✗ | ✗ |
| **PR Comment** | ✓ | ✗ | ✗ |
| **Block CI** | ✗ | ✓ | ✗ |
| **CI Report** | ✗ | ✓ | ✗ |
| **Create an Issue** | ✓ | ✓ | ✓ |
| **Override Severity** | ✓ | ✓ | ✓ |

### Code scanners: IDE and pre-receive triggers

| Action | IDE Scan | Pre-Receive Scan |
| --- | --- | --- |
| **Block** | ✗ | ✓ |
| **Report** | ✓ | ✓ |
| **Create an Issue** | ✗ | ✗ |

### Code scanners: Image triggers

| Action | CI Image Scan | Registry Image Scan |
| --- | --- | --- |
| **Block CI** | ✓ | ✗ |
| **Report CI** | ✗ | ✗ |
| **Create an issue** | ✓ | ✓ |

When you select Create an issue on an image trigger, select the issue severity for that trigger.

### CI/CD Configuration scanners

| Action | Periodic Scan |
| --- | --- |
| **Create an Issue** | ✓ |
| **Override Severity** | ✓ |

### Drift Detection scanner

| Action | Periodic Scan |
| --- | --- |
| **Create an Issue** | ✓ |
| **Override Severity** | ✓ |
