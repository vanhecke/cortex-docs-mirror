# Zoom API Secrets detected in code

ID: appsec/appsec_secret_142
Severity: Low
Tags: cortex-cloud, appsec

The Zoom API Secret is the confidential credential used to request an Access Token. Exposure allows an attacker to generate an Access Token, granting them the ability to make API requests and modify resources based on the app's scopes.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
