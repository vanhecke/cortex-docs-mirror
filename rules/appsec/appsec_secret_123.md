# Elastic Cloud Credentials detected in code

ID: appsec/appsec_secret_123
Severity: Medium
Tags: cortex-cloud, appsec

Elastic Cloud Credentials (API keys or passwords) authenticate access to your hosted Elasticsearch clusters and Kibana instances. Compromise of these credentials grants an attacker unauthorized access to your deployment configurations, allowing them to read sensitive security logs, exfiltrate application data, or potentially disrupt the core clusters.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
