# Zoom API JWT Keys detected in code

ID: appsec/appsec_secret_138
Severity: Low
Tags: cortex-cloud, appsec

The Zoom API JWT Keys (Key/ID component) aid an attacker in generating a JWT for server-to-server authentication. Exposure, when paired with the Secret, grants account-level access and the ability to manipulate sensitive data within the platform.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
