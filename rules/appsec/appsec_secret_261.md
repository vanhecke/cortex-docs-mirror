# HashiCorp Vault Unseal Key detected in code

ID: appsec/appsec_secret_261
Severity: Low
Tags: cortex-cloud, appsec

A HashiCorp Vault Unseal Key is a cryptographic share of the master key required to manually unlock the Vault server. Leakage of this share is an Extremely Critical Risk, as an attacker who gathers enough shares can Unseal the Vault, effectively gaining complete access to all secrets stored within the entire system.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
