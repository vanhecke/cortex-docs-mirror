# IBM Cloud IAM Key detected in code

ID: appsec/appsec_secret_7
Severity: High
Tags: cortex-cloud, appsec

An IBM Cloud IAM Key grants programmatic access to manage resources and configurations within the IBM Cloud environment. Exposure allows an attacker to unauthorizedly manage resources, modify configurations, and potentially access sensitive data across various IBM Cloud services.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
