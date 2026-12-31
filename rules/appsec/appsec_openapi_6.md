# OpenAPI Security requirement not defined in the security definitions misconfiguration detected in co
RuleID: APPSEC_OPENAPI_6
Sev: HIGH
Cat: Public Exposure
Subcat: APIs
FW: OpenAPI
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-openapi-6

## Impact

Security definitions in the security section of a path or root should refer to an authentication scheme identified in the securityDefinitions section.

## How to Fix

OpenAPI Example: ... security: - petstore_auth: - write:pets - read:pets ...
