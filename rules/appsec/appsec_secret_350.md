# Azure Event Grid Access Key detected in code

ID: appsec/appsec_secret_350
Severity: Low
Tags: cortex-cloud, appsec

The Azure Event Grid Access Key secures the event delivery pipeline. Exposure is a Medium Risk allowing an attacker to inject spoofed events into the grid, triggering downstream Azure Functions or Logic Apps with malicious payloads designed to corrupt data.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
