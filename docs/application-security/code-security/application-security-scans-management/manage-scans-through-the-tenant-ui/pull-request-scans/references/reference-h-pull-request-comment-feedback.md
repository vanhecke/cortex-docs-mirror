# Reference H: Pull request comment feedback

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Pull Request scans > References > Reference H: Pull request comment feedback
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/pull-request-scans/references/reference-h-pull-request-comment-feedback
Products: cortex-cloud, appsec
Summary: How scan results are posted as pull request comments.
Cortex Cloud posts pull request scan results as comments. This gives authors feedback at the point of introduction without Cortex Cloud access.

| Detection type | Comment content |
| --- | --- |
| **SCA vulnerabilities** | The affected package and version, plus vulnerability IDs, fixed version, CVSS, EPSS, and CISA KEV status. Direct and transitive dependencies are reported separately |
| **Secrets** | The detected credential finding, presented for removal and rotation |
| **IaC misconfigurations** | The misconfigured resource and matched detection |
| **License miscompliance** | The package and license obligation that triggered the detection |
| **Malicious packages** | The package name and version, Malware ID with advisory link, and required removal action |

The comment records remediation progress across commits. It records fixes and regressions for previously reported vulnerabilities. When a scanner fails, the comment lists each scan error below the result line, with the error code, the reason, and the resolution. An error without customer-facing text prints a generic message and the error code. Warnings are labeled as warnings and do not fail the scan. A **Passed** result on a scan in which a scanner failed is unproven. See scan-health.

> **Note:** Pull request comments require VCS pull request write access. GitHub requires `pull_requests: Write`. Azure DevOps requires pull request thread access.
