# Rejected MCP Server in Use in the Pipeline
RuleID: APPSEC_CICD_369
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-369

## Impact

An MCP Server invoked from a CI/CD pipeline references a server that has been explicitly marked as 'Rejected' in the Cortex Cloud Supply Chain Tools portal. The AppSec team has formally evaluated and determined this server unsafe or non-compliant for use.
