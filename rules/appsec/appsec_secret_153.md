# Azure Active Directory Client Secret detected in code

ID: appsec/appsec_secret_153
Severity: High
Tags: cortex-cloud, appsec

The Azure Active Directory (AAD) Client Secret (now Microsoft Entra ID) is used by an application to prove its identity and request access tokens. Exposure grants an attacker the ability to impersonate the application identity, inheriting all of its delegated permissions. This is a Critical Compromise that can lead to unauthorized resource access and potential full account takeover within the organization.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
