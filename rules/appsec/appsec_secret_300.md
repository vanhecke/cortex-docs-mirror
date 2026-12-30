# Azure Entra ID Token detected in code

ID: appsec/appsec_secret_300
Severity: Medium
Tags: cortex-cloud, appsec

The Azure Entra ID Token (OAuth or Actor token) is an identity credential for the entire Microsoft 365/Azure tenant. Compromise is an Extremely Critical Risk that can bypass MFA, Conditional Access, and logging, allowing an attacker to impersonate any user (including Global Administrators) across the entire tenant, leading to a massive infrastructure takeover.

## Response

To remediate exposed Auth tokens or Signing Keys: Log in to your Identity Provider or OAuth provider settings. Rotate the compromised Client Secret, Private Key, or Signing Certificate. Update your application configuration with the new credentials. Redeploy your application to ensure the new keys are in effect. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Rotating signing keys or client secrets will likely invalidate active user sessions or tokens. Be prepared for users to be logged out.
