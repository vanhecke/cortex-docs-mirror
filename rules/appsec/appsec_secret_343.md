# Azure Logic App Shared Access Signature detected in code

ID: appsec/appsec_secret_343
Severity: Low
Tags: cortex-cloud, appsec

The Azure Logic App Shared Access Signature (SAS) is a URI-based token. Exposure is a High Risk allowing anyone with the link to trigger serverless workflows (HTTP triggers) without further authentication, potentially abusing business logic or incurring execution costs.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
