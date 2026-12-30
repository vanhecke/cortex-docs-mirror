# Databricks Authentication Token With Hostname detected in code

ID: appsec/appsec_secret_119
Severity: High
Tags: cortex-cloud, appsec

A Databricks Authentication Token (PAT) grants scoped access to a Databricks workspace for data analytics and processing. Exposure of this token provides an attacker with unauthorized access to your Databricks environment, potentially resulting in data exfiltration from Delta Lakes, unauthorized computational resource usage, or manipulation of critical data pipelines.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
