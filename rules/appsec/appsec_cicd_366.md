# Unmaintained MCP Server is detected in a Pipeline
RuleID: APPSEC_CICD_366
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-366

## Impact

An MCP Server invoked in a CI/CD pipeline has not received updates or security patches for more than 180 days. Unmaintained software is vulnerable to known exploits and may contain unpatched CVEs that will execute on every pipeline run.
