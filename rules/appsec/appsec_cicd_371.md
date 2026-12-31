# Unverified MCP Server Vendor is detected in IDE
RuleID: APPSEC_CICD_371
Sev: MEDIUM
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-371

## Impact

An MCP Server configured in a developer's IDE could not be verified as published by the approved vendor listed in the Palo Alto Supply Chain Catalog. The server's package namespace, repository origin, or registry verification status does not match the expected vendor identity.
