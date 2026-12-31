# Unmaintained MCP Server is detected in an SCM Repository
RuleID: APPSEC_CICD_359
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-359

## Impact

An MCP Server configured in the development environment has not received updates or security patches for more than 180 days. Unmaintained software is vulnerable to known exploits and may contain unpatched CVEs.
