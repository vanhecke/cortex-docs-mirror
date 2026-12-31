# Archived or Deprecated MCP Server is detected in a Pipeline
RuleID: APPSEC_CICD_367
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-367

## Impact

An MCP Server invoked in a CI/CD pipeline has been archived or explicitly deprecated by its vendor or maintainer. Archived projects receive no security patches, bug fixes, or updates. Every pipeline run continues to pull and execute abandoned software.
