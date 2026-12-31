# Archived or Deprecated MCP Server in Use is detected in IDE
RuleID: APPSEC_CICD_374
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-374

## Impact

An MCP Server configured in a developer's IDE has been archived or explicitly deprecated by its vendor or maintainer. Archived projects receive no security patches, bug fixes, or updates. Continued use on the developer's workstation exposes both the individual and the organization to unpatched vulnerabilities.
