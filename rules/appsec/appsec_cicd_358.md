# Non-Containerized MCP Server is detected in an SCM Repository
RuleID: APPSEC_CICD_358
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-358

## Impact

An MCP Server is configured to run directly on the developer's host machine (via npx, node, python, or uvx) without container isolation. If compromised, the server has full access to the user's file system, environment variables, network, and credentials.
