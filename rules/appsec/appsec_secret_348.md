# Alchemy API Key V2 detected in code

ID: appsec/appsec_secret_348
Severity: Low
Tags: cortex-cloud, appsec

The Alchemy API Key V2 offers enhanced blockchain development tools. Exposure is a High Risk similar to V1, allowing an attacker to hijack the project's infrastructure allocation, disrupting the connection between your frontend and the blockchain network.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
