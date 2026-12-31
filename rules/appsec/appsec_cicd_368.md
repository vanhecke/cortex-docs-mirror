# MCP Server with Dangerous Capability Request is detected in a Pipeline
RuleID: APPSEC_CICD_368
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-368

## Impact

An MCP Server invoked in a CI/CD pipeline uses high-risk flags that enable shell execution, root access, or file system modifications beyond standard scope. These capabilities allow the server to execute arbitrary system commands, modify build artifacts, or escalate privileges on the runner.
