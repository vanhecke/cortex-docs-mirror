# Elliptic Curve Private Key Base64 detected in code

ID: appsec/appsec_secret_359
Severity: Low
Tags: cortex-cloud, appsec

The Elliptic Curve Private Key (Base64) is a raw cryptographic secret. Exposure is an Extremely Critical Risk allowing an attacker to sign data or code as your organization. Unlike an API key, this cannot be "revoked" on a server; the public key trust must be destroyed globally.

## Response

To remediate exposed Auth tokens or Signing Keys: Log in to your Identity Provider or OAuth provider settings. Rotate the compromised Client Secret, Private Key, or Signing Certificate. Update your application configuration with the new credentials. Redeploy your application to ensure the new keys are in effect. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Rotating signing keys or client secrets will likely invalidate active user sessions or tokens. Be prepared for users to be logged out.
