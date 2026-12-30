# Reference G: Scanner to issue category mapping

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Pull Request scans > References > Reference G: Scanner to issue category mapping
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/pull-request-scans/references/reference-g-scanner-to-issue-category-mapping
Products: cortex-cloud, appsec
Summary: Which issue categories each scanner produces.
Configured scanners do not correspond one-to-one with the issue categories in scan results.

| Configured scanner | Issue category produced | Note |
| --- | --- | --- |
| **IaC** | Configurations | Produces IaC misconfiguration detections in Terraform, CloudFormation, Kubernetes, and Helm templates |
| **SCA** | Vulnerabilities **and** Package Integrity | CVE detections appear under Vulnerabilities. Package operational risk and license miscompliance appear under Package Integrity |
| **Secrets** | Secrets | Detects credentials introduced by the pull request diff |
