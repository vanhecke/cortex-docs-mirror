# Unapproved MCP Server in Use in the Pipeline
RuleID: APPSEC_CICD_370
Sev: LOW
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-370

## Impact

An MCP Server invoked from a CI/CD pipeline references a server that has not yet been reviewed and approved by the AppSec team in the Cortex Cloud Supply Chain Tools portal. The server is in 'Pending' status — its security posture has not been formally evaluated.
