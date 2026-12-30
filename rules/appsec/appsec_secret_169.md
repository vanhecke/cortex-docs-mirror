# Azure Service Management Certificate detected in code

ID: appsec/appsec_secret_169
Severity: High
Tags: cortex-cloud, appsec

An Azure Service Management Certificate is an X.509 certificate used for authentication and management tasks across Azure services. Exposure of an unprotected certificate is a Critical Vulnerability, enabling an attacker to gain unauthorized, high-privilege management access to a wide array of Azure resources, leading to mass infrastructure compromise.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
