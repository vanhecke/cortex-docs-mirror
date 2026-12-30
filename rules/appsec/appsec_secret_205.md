# Thycotic Secret Server credentials detected in code

ID: appsec/appsec_secret_205
Severity: High
Tags: cortex-cloud, appsec

Thycotic Secret Server Credentials grant access to the Secret Server platform. Exposure leads to a cascading security failure across all managed secrets and infrastructure due to unauthorized access to the vault.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
