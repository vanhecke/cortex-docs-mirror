# Groq API Key detected in code

ID: appsec/appsec_secret_320
Severity: High
Tags: cortex-cloud, appsec

The Groq API Key grants access to the Groq LPU (Language Processing Unit) inference engine. Exposure is a High Risk allowing an attacker to hijack ultra-low latency compute resources for their own AI workloads, rapidly depleting budget quotas intended for real-time production applications.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
