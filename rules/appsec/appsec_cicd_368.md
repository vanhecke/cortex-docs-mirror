# MCP Server with Dangerous Capability Request is detected in a Pipeline

ID: appsec/appsec_cicd_368
Severity: High
Tags: cortex-cloud, appsec

An MCP Server invoked in a CI/CD pipeline uses high-risk flags that enable shell execution, root access, or file system modifications beyond standard scope. These capabilities allow the server to execute arbitrary system commands, modify build artifacts, or escalate privileges on the runner.
