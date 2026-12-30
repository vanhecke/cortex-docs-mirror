# Azure Subscription Key detected in code

ID: appsec/appsec_secret_178
Severity: High
Tags: cortex-cloud, appsec

An Azure Subscription Key grants programmatic access to a wide range of Azure services and APIs within the subscription boundary. Exposure of this key allows an attacker to provision, modify, and delete resources, leading to unauthorized infrastructure changes, severe financial liabilities, and large-scale data exfiltration. This is a Critical Compromise.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
