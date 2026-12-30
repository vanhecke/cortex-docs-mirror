# OpenAI Project API Key V2 detected in code

ID: appsec/appsec_secret_363
Severity: Low
Tags: cortex-cloud, appsec

The OpenAI Project API Key V2 is a scoped credential for specific AI projects. Exposure is a High Risk allowing an attacker to consume the budget allocated to that specific project, but the impact is limited compared to a User API Key if scopes are set correctly.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
