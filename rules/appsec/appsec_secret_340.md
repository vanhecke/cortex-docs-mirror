# Hashicorp Vault AppRole Authentication detected in code

ID: appsec/appsec_secret_340
Severity: Low
Tags: cortex-cloud, appsec

The HashiCorp Vault AppRole (RoleID/SecretID) is the standard method for machine authentication. Exposure is a Critical Risk enabling an attacker to impersonate a trusted workload and request every secret (DB passwords, API keys) that the specific AppRole is authorized to access.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
