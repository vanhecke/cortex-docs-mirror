# Vapi API Key was detected in code

ID: appsec/appsec_secret_328
Severity: High
Tags: cortex-cloud, appsec

The Vapi API Key controls voice AI infrastructure. Exposure is a High Risk allowing an attacker to route unauthorized voice traffic through your account, incurring high telephony and processing costs, or to inject malicious audio into voice-agent interactions.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
