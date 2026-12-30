# Cursor API Key detected in code

ID: appsec/appsec_secret_369
Severity: Critical
Tags: cortex-cloud, appsec

Cursor API keys provide access to Cursor AI coding assistant services. If exposed, attackers could use your API quota, access your coding sessions, or potentially view code snippets processed through the service. Rotate the key immediately if exposed and implement proper secret management.

## Response

Rotate the Cursor API key immediately and store it securely using environment variables or a secrets management service.
