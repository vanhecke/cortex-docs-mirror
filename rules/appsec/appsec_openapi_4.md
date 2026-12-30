# OpenAPI Security object needs to have defined rules in its array and rules should be defined in the

ID: appsec/appsec_openapi_4
Severity: High
Tags: cortex-cloud, appsec

OpenAPI uses security schemes to reference authentication and authorization schemes. Your APIs should have authentication schemes in place and documented in the OpenAPI specification, as well as applied to individual operations or the entire API in the security details.

## Response

OpenAPI Ensure that you have a securityScheme component and application. For example: components: security:
