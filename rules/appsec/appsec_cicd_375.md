# MCP Server with Dangerous Capability Request is detected in IDE
RuleID: APPSEC_CICD_375
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-375

## Impact

An MCP Server configured in a developer's IDE uses high-risk flags that enable shell execution, root access, or file system modifications beyond standard scope. These capabilities allow the server to execute arbitrary system commands, modify critical files, or escalate privileges.
