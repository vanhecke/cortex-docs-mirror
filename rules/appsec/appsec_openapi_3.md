# Cleartext credentials over unencrypted channel should not be accepted for the operation misconfigura

ID: appsec/appsec_openapi_3
Severity: High
Tags: cortex-cloud, appsec

Sending credentials over HTTP in cleartext exposes API calls to attacks including man-in-the-middle attacks. Ensure that you are using an encrypted channel for sending credentials.

## Response

OpenAPI Ensure that you aren’t using the unencryptedScheme. For example: components: securitySchemes: - unencryptedScheme: - type: http - scheme: basic paths: "/": get: security: - - unencryptedScheme: []
