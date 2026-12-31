# Investigate issues with C2C
> Investigate security issues using Code-to-Cloud lineage and runtime context.
Applies to: CLOUD-PM CLOUD-RT APPSEC
src: cortex-cloud-posture-management/code-to-cloud/code-to-cloud/investigate-issues-with-c2c, cortex-cloud-runtime-security/code-to-cloud/code-to-cloud/investigate-issues-with-c2c, application-security/code-to-cloud/code-to-cloud/investigate-issues-with-c2c

**Vulnerabilities** and **IaC Misconfiguration** issues include a **Code to Cloud** tab in the issue side panel. The tab traces the specific defect from the code file to the impacted runtime resource, helping the investigator verify whether a vulnerability is actively deployed before prioritizing remediation.

When to investigate issues: Because the trace originates from the specific issue rather than from the asset as a whole, issue investigation is the surface to use when the question is **is this specific vulnerability live in production**, as distinct from i**s this asset fully traced** (the Code-to-Cloud tab) or **how many assets like this one are untraced** (the Coverage dashboard).

For information on CVE vulnerabilities, refer to [Investigate, prioritize and remediate vulnerability issues](../../code-security/code-security-scanners/software-composition-analysis-sca-scanners/software-composition-analysis-sca-vulnerability-issues/investigate-and-remediate-cve-vulnerability-issues.md).

For information on IaC misconfiguration issues, refer to [Investigate, prioritize, and remediate IaC misconfiguration issues](../../code-security/code-security-scanners/infrastructure-as-code-iac-misconfiguration-scanner/investigate-and-remediate-iac-misconfiguration-issues.md).
