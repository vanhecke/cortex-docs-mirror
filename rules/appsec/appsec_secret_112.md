# Azure Functions HTTP Trigger Key detected in code

ID: appsec/appsec_secret_112
Severity: Low
Tags: cortex-cloud, appsec

An Azure Functions HTTP Trigger Key is essential for securing serverless resources and restricting public access to HTTP-triggered Azure Functions. Exposure of this key grants an attacker unauthorized access to function execution, potentially leading to data exposure, denial of service (DoS) via resource exhaustion, or unauthorized backend operations.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
