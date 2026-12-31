# Unverified MCP Server Vendor is detected in a Pipeline
RuleID: APPSEC_CICD_364
Sev: MEDIUM
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-364

## Impact

An MCP Server invoked from a CI/CD pipeline could not be verified as published by the approved vendor listed in the Palo Alto Supply Chain Catalog. The server's package namespace, repository origin, or registry verification status does not match the expected vendor identity.
