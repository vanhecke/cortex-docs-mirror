# Aiven API Key detected in code

ID: appsec/appsec_secret_289
Severity: High
Tags: cortex-cloud, appsec

The Aiven API Key grants administrative access for managing data services (e.g., Kafka, PostgreSQL, M3) across multiple cloud providers. Exposure allows an attacker to manage the cloud data infrastructure, leading to database compromises, massive data exfiltration, or the deletion/disruption of critical production data services.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
