# Docker Swarm Unlock Key detected in code

ID: appsec/appsec_secret_171
Severity: High
Tags: cortex-cloud, appsec

The Docker Swarm Unlock Key is essential for cryptographic operations, including unlocking encrypted data and maintaining cluster integrity. Exposure of this key is a Critical Risk, allowing an attacker to bypass security controls, join unauthorized nodes, and potentially manipulate or shut down the entire containerized environment, leading to operational and data disruption.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
