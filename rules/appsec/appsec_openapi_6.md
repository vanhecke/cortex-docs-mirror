# OpenAPI Security requirement not defined in the security definitions misconfiguration detected in co

ID: appsec/appsec_openapi_6
Severity: High
Tags: cortex-cloud, appsec

Security definitions in the security section of a path or root should refer to an authentication scheme identified in the securityDefinitions section.

## Response

OpenAPI Example: ... security: - petstore_auth: - write:pets - read:pets ...
