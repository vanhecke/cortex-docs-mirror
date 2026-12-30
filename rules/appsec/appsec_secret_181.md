# Generic Terraform Variable Secret detected in code

ID: appsec/appsec_secret_181
Severity: Medium
Tags: cortex-cloud, appsec

A Generic Terraform Variable Secret contains sensitive data (e.g., credentials, keys, PII) used to provision and configure cloud infrastructure. Exposure of this variable secret directly leaks the sensitive credential, granting an attacker unauthorized access to the provisioned cloud resources or the ability to modify the infrastructure state via code.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
