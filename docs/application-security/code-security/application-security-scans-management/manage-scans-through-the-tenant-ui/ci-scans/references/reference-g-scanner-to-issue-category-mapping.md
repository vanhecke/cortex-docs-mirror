# Reference G: Scanner to issue category mapping

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > CI Code scans > References > Reference G: Scanner to issue category mapping
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/ci-scans/references/reference-g-scanner-to-issue-category-mapping
Products: cortex-cloud, appsec
Summary: Which issue categories each scanner produces.
Configured scanners do not map one-to-one with issue categories in scan results.

| Configured scanner | Issue category produced | Note |
| --- | --- | --- |
| **IaC** | Configurations | Produces IaC misconfiguration detections in Terraform, CloudFormation, Kubernetes, and Helm templates. |
| **SCA** | Vulnerabilities **and** Package Integrity | One scanner produces two categories. CVEs appear under Vulnerabilities. Package operational risk and license miscompliance appear under Package Integrity. |
| **Secrets** | Secrets | Detects credentials in the scanned code. |
