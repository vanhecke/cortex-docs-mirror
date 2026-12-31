# MCP Server with Dangerous Capability Request is detected in SCM Repository
RuleID: APPSEC_CICD_361
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-361

## Impact

An MCP Server is configured with high-risk flags that enable shell execution, root access, or file system modifications beyond standard scope. These capabilities allow the server to execute arbitrary system commands, modify critical files, or escalate privileges.
