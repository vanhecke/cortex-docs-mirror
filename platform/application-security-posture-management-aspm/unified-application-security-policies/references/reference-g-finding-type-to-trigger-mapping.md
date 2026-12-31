# Reference G: Finding type to trigger mapping
> Which triggers are available for each finding type.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/unified-application-security-policies/references/reference-g-finding-type-to-trigger-mapping

### Code scanners

| Finding Type | PR Scan | CI Code Scan | Periodic Scan |
|---|---|---|---|
| **Vulnerabilities** | ✓ | ✓ | ✓ |
| **Secrets** | ✓ | ✓ | ✓ |
| **IaC Misconfigurations** | ✓ | ✓ | ✓ |
| **Code Weaknesses** | ✗ | ✗ | ✓ |
| **License Issues** | ✓ | ✓ | ✓ |
| **Operational Risks** | ✓ | ✓ | ✓ |
| **Malicious Package** | ✓ | ✓ | ✓ |
| **Dynamic application testing** | ✗ | ✗ | ✓ |
| **Malware** | ✗ | ✗ | ✗ |
| **Image Misconfigurations** | ✗ | ✗ | ✗ |

**Note:**
Code Weaknesses and Dynamic application testing come from third-party scanners, so the wizard offers only the Periodic Scan trigger for them. Malware and Image Misconfigurations are image finding types. The wizard does not offer Malware to the PR Scan, CI Code Scan, or Periodic Scan triggers, and the platform rejects code triggers for a condition group that contains only Image Misconfigurations. Both are evaluated by the CI Image Scan and Registry Image Scan triggers.

### Code scanners: Image triggers

| Finding Type | CI Image Scan | Registry Image Scan |
|---|---|---|
| **Malware** | ✓ | ✓ |
| **Image misconfigurations** | ✓ | ✓ |

### Code scanners: IDE and pre-receive triggers

| Finding Type | IDE Scan | Pre-Receive Scan |
|---|---|---|
| **Secrets** | ✓ | ✓ |
| **IaC Misconfigurations** | ✓ | ✗ |
| **Vulnerabilities** | ✓ | ✗ |
| **License Issues** | ✓ | ✗ |
| **Operational Risks** | ✓ | ✗ |
| **Malicious Package** | ✓ | ✗ |
| **Image Misconfigurations** | ✗ | ✗ |
| **Dynamic application testing** | ✗ | ✗ |
| **All other finding types** | ✗ | ✗ |

### CI/CD Configuration scanners

| Finding Type | Periodic Scan | PR Scan | CI Code Scan |
|---|---|---|---|
| **CI/CD Risks** | ✓ | ✗ | ✗ |
| **Attestation** | ✓ | ✗ | ✗ |

**Note:**
CI/CD Configuration Scanners policies support only the Periodic Scan trigger for both CI/CD Risks and Attestation. PR Scan and CI Code Scan triggers are not available for the CI/CD Configuration Scanners policy type.

### Drift Detection scanner

| Finding Type | Periodic Scan | PR Scan | CI Code Scan |
|---|---|---|---|
| **IaC Drift** | ✓ | ✗ | ✗ |

**Note:**
Drift Detection Scanner policies support only the Periodic Scan trigger. PR Scan and CI Code Scan triggers are not available for the Drift Detection Scanner policy type.
