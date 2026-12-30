# Linear Personal API key was detected in code

ID: appsec/appsec_secret_331
Severity: High
Tags: cortex-cloud, appsec

The Linear Personal API Key grants access to the Linear issue tracking system. Exposure is a High Risk allowing an attacker to exfiltrate product roadmaps, read sensitive feature specs, or gain insights into unpatched security bugs being tracked as tasks.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
