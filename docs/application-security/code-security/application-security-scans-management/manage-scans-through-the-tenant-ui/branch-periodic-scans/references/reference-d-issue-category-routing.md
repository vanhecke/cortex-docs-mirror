# Reference D: Issue category routing

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > Branch periodic scans > References > Reference D: Issue category routing
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/branch-periodic-scans/references/reference-d-issue-category-routing
Products: cortex-cloud, appsec
Summary: Prioritization and remediation guidance for each issue category in a scan.
.Each issue category tab in the scan side panel presents a distinct detection type that demands a distinct investigation. **Configurations** and **Package Integrity** each present two tables. Remediation is performed from the **Resolution** tab of the issue side card; use this table for the prioritization model and the full remediation lifecycle of each category.

****Vulnerabilities****
- Table: —
- Detection scope: Known CVE vulnerabilities in open-source dependencies, including transitive dependencies; detections originate from the native SCA scanner, from ingested third-party CVE findings, or from both
- First evidence to check: Whether a fix version exists, whether the vulnerable package is reachable from application code, and which source produced the detection — read the **Scanner** field in the issue side panel, as described in reference-g-scanner-to-issue-category-mapping
- Resolution guide: software-composition-analysis-sca-vulnerability-issues

****Configurations****
- Table: **IaC Misconfigurations**
- Detection scope: IaC misconfigurations in Terraform, CloudFormation, Kubernetes, and Helm templates
- First evidence to check: The specific resource block and attribute in the template, and whether the template is deployed
- Resolution guide: infrastructure-as-code-iac-misconfiguration-scanner

****Configurations****
- Table: **CI/CD Risks**
- Detection scope: Insecure CI/CD pipeline configuration detected in the repository, such as an unpinned action, an over-permissioned workflow token, or a poisoned pipeline execution path
- First evidence to check: How the configuration is reachable by an attacker, and what the pipeline can access if compromised
- Resolution guide: cicd-risks

****Secrets****
- Table: —
- Detection scope: Hardcoded credentials, API keys, and tokens in the working tree, and in commit history when Git History Scan is enabled
- First evidence to check: The validation status of the secret; a validated, active credential is a containment task with a rotation deadline, not a code-cleanup task
- Resolution guide: secrets-scans

****Package Integrity****
- Table: **Licenses**
- Detection scope: License miscompliance in open-source dependencies
- First evidence to check: The license obligation the dependency imposes, and whether the obligation conflicts with how the software is distributed
- Resolution guide: license-miscompliance-issues

****Package Integrity****
- Table: **Package Operational Risk**
- Detection scope: Operational risk in open-source dependencies, such as an unmaintained, deprecated, or outdated package
- First evidence to check: The operational risk rating of the package, and whether a maintained replacement exists
- Resolution guide: package-operational-risk-scanner

****Malicious Packages****
- Table: —
- Detection scope: Open-source dependencies matched against the malicious packages dataset — typosquatted names, backdoored libraries, and hijacked versions, covering direct and transitive dependencies; a malicious package carries no CVE, so vulnerability scanning does not detect it
- First evidence to check: Whether the package reached a deployed artifact, and whether the dependency is direct or transitive
- Resolution guide: malicious-packages

> **Note:** License Miscompliance, Package Operational Risk, and Malicious Packages issues do not receive Urgency classification. Prioritize a Package Integrity issue by the license obligation, the operational risk rating, and the presence of associated CVE vulnerabilities. Every malicious package issue is raised at Critical severity, so severity does not order one against another — prioritize by deployment status first, then by dependency type. See [Malicious packages issues](../../../../../software-supply-chain-security/risk-and-remediation/malicious-packages.md).
