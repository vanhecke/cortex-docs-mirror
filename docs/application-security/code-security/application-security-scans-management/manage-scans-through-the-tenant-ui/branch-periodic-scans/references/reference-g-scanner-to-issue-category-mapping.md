# Reference G: Scanner to issue category mapping

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Branch periodic scans > References > Reference G: Scanner to issue category mapping
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/branch-periodic-scans/references/reference-g-scanner-to-issue-category-mapping
Products: cortex-cloud, appsec
Summary: Which issue categories each scanner setting produces.
Use this mapping to relate a configuration setting to the results the setting produces.

| Configured scanner | Issue category produced | Note |
| --- | --- | --- |
| **IaC** | Configurations | Produces IaC misconfiguration detections in Terraform, CloudFormation, Kubernetes, and Helm templates. |
| **SCA** | Vulnerabilities, license miscompliance and package operational risk | One scanner produces three issue categories. CVE vulnerability detections appear under Vulnerabilities; package operational risk and license miscompliance |
| **Secrets** | Secrets | Detects credentials in the working tree, and in commit history when **Git History Scan** is enabled. |

> **Note:** A repository with the SCA scanner disabled produces no Vulnerabilities issues and no Package Integrity issues. Confirm the enabled scanner set before interpreting an empty category as a clean result.
