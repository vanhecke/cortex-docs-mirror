# Reference A: Workflows
> Malicious package capabilities available in each channel.
Applies to: APPSEC
Other versions: APPSEC `../../../code-security/code-security-scanners/malicious-packages/reference-a-workflows.md`
src: application-security/software-supply-chain-security/risk-and-remediation/malicious-packages/reference-a-workflows

### Reference A: Workflows

| Capability | Tenant (UI) | API | CLI | IDE | Pull request |
|---|:---:|:---:|:---:|:---:|:---:|
| Detect malicious packages (periodic scan) | Platform | ✗ | ✗ | ✗ | ✗ |
| Detect malicious packages (PR scan) | Platform | ✗ | ✗ | ✗ | ✓ |
| Detect malicious packages (CI scan) | Platform | ✗ | ✓ | ✗ | ✗ |
| View malicious package findings | ✓ | ✗ | ✓ | ✓ | ✓ |
| View malicious package issues | ✓ | ✗ | ✗ | ✗ | ✗ |
| Prioritize issues by Urgency and SLA | ✓ | ✗ | ✗ | ✗ | ✗ |
| Manage backlog status | ✓ | ✗ | ✗ | ✗ | ✗ |
| Filter assets by Is Malicious / Malicious Code tab | ✓ | ✗ | ✗ | ✗ | ✗ |
| View dashboard widgets | ✓ | ✗ | ✗ | ✗ | ✗ |
| Review malicious packages per scan (scan management) | ✓ | ✗ | ✗ | ✗ | ✗ |
| Create / configure malicious package policies | ✓ | ✗ | ✗ | ✗ | ✗ |
| Block on malicious package (policy enforcement) | Platform | ✗ | ✓ | ✗ | ✓ |
| Check packages for malicious status | ✗ | ✓ | ✓ | ✗ | ✗ |
| Query full malicious package details | ✗ | ✓ | ✓ | ✗ | ✗ |

**Note:** Platform indicates the platform performs the capability automatically rather than through a direct user action. "✗" indicates the capability is not available. The CLI surfaces malicious package detection results during CI scans and dedicated commands let you check a package's malicious status or retrieve full details on demand.
