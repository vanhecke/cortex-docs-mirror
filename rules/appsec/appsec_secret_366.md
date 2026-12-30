# VirusTotal API Key detected in code

ID: appsec/appsec_secret_366
Severity: Low
Tags: cortex-cloud, appsec

The VirusTotal API Key grants access to malware intelligence. Exposure is a Medium Risk allowing an attacker to burn through your daily query limits, leaving your SOC (Security Operations Center) unable to vet suspicious files during an actual incident.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
