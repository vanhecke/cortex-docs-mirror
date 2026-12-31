# Non-Containerized MCP Server is detected in a Pipeline
RuleID: APPSEC_CICD_365
Sev: HIGH
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-365

## Impact

An MCP Server invoked in a CI/CD pipeline runs directly on the pipeline runner (via npx, node, python, or uvx) without container isolation. If compromised, the server has full access to the runner's file system, environment variables (including CI secrets), network, and any credentials available to the pipeline.
