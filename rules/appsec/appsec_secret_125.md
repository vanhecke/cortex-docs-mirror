# Mailjet Keys ID detected in code

ID: appsec/appsec_secret_125
Severity: Low
Tags: cortex-cloud, appsec

The Mailjet Keys ID is the API Key component acting as the unique identifier. Exposure, especially when paired with the Secret, enables a security breach, giving unauthorized access and the ability to send fraudulent emails.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
