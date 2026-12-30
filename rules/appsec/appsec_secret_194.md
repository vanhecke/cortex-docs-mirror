# Django secret key detected in code

ID: appsec/appsec_secret_194
Severity: Medium
Tags: cortex-cloud, appsec

The Django Secret Key is a critical, confidential setting used for cryptographic signing, session integrity, and security features within the application. Exposure of this key is Critical, allowing an attacker to forge session cookies (account takeover), decrypt sensitive data, and potentially execute unauthorized operations.

## Response

To remediate exposed Auth tokens or Signing Keys: Log in to your Identity Provider or OAuth provider settings. Rotate the compromised Client Secret, Private Key, or Signing Certificate. Update your application configuration with the new credentials. Redeploy your application to ensure the new keys are in effect. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Rotating signing keys or client secrets will likely invalidate active user sessions or tokens. Be prepared for users to be logged out.
