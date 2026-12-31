# Non-Containerized MCP Server is detected in IDE
RuleID: APPSEC_CICD_372
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-372

## Impact

An MCP Server configured in a developer's IDE runs directly on the developer's host machine (via npx, node, python, or uvx) without container isolation. If compromised, the server has full access to the developer's file system, environment variables, network, credentials, and potentially the corporate network.
