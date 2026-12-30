# Customer.io Track Keys detected in code

ID: appsec/appsec_secret_118
Severity: Low
Tags: cortex-cloud, appsec

The Customer.io Track Key grants access to track user engagement metrics and send customer data. Exposure allows unauthorized parties to manipulate or extract sensitive customer data, risking a data breach or inaccurate marketing metrics.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
