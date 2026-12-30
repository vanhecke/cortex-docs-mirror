# Slack application credentials detected in code

ID: appsec/appsec_secret_227
Severity: Low
Tags: cortex-cloud, appsec

Slack Application Credentials (generic combination of sensitive keys/tokens) lead to unauthorized access, credential leakage, and potential ability for the attacker to bypass authorization across all integrated apps.

## Response

To remediate exposed Auth tokens or Signing Keys: Log in to your Identity Provider or OAuth provider settings. Rotate the compromised Client Secret, Private Key, or Signing Certificate. Update your application configuration with the new credentials. Redeploy your application to ensure the new keys are in effect. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Rotating signing keys or client secrets will likely invalidate active user sessions or tokens. Be prepared for users to be logged out.
