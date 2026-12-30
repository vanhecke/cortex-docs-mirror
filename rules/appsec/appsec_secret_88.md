# Firebase Cloud Messaging API key detected in code

ID: appsec/appsec_secret_88
Severity: Low
Tags: cortex-cloud, appsec

The Firebase Cloud Messaging API key authorizes server-to-server communication for sending messages. Exposure can lead to unauthorized messaging and misuse of the notification services.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
