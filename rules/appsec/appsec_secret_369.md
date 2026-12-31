# Cursor API Key detected in code
RuleID: APPSEC_SECRET_369
Sev: CRITICAL
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-369

## Impact

Cursor API keys provide access to Cursor AI coding assistant services. If exposed, attackers could use your API quota, access your coding sessions, or potentially view code snippets processed through the service. Rotate the key immediately if exposed and implement proper secret management.

## How to Fix

Rotate the Cursor API key immediately and store it securely using environment variables or a secrets management service.
