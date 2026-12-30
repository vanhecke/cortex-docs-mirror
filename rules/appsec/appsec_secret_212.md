# Generic CLI key detected in code

ID: appsec/appsec_secret_212
Severity: Low
Tags: cortex-cloud, appsec

The Generic CLI Key is used for Command Line Interface (CLI) authentication with backend services. Exposure grants an attacker the ability to run administrative commands and maintain persistent access due to long-lived credentials.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
