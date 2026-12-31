# Cleartext credentials over unencrypted channel should not be accepted for the operation misconfigura
RuleID: APPSEC_OPENAPI_3
Sev: HIGH
Cat: Public Exposure
Subcat: APIs
FW: OpenAPI
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-openapi-3

## Impact

Sending credentials over HTTP in cleartext exposes API calls to attacks including man-in-the-middle attacks. Ensure that you are using an encrypted channel for sending credentials.

## How to Fix

OpenAPI Ensure that you aren’t using the unencryptedScheme. For example: components: securitySchemes: - unencryptedScheme: - type: http - scheme: basic paths: "/": get: security: - - unencryptedScheme: []
