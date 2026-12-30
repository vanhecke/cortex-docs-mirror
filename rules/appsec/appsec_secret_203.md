# Keycloak API key detected in code

ID: appsec/appsec_secret_203
Severity: High
Tags: cortex-cloud, appsec

The Keycloak API key grants access to the centralized Identity and Access Management (IAM) system. Exposure allows an attacker to create, modify, or delete users, clients, and realms, leading to a widespread authentication bypass and account takeover.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
