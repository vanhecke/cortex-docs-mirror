# Zoom API JWT Secrets detected in code

ID: appsec/appsec_secret_139
Severity: Low
Tags: cortex-cloud, appsec

The Zoom API JWT Secrets component is used to sign the payload of a JWT. Leakage is a critical vulnerability allowing an attacker to generate tokens with administrator permissions, leading to security breaches, data leaks, and unauthorized manipulation of meetings and user accounts.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
