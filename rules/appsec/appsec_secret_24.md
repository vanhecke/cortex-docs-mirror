# Asana Key detected in code

ID: appsec/appsec_secret_24
Severity: Low
Tags: cortex-cloud, appsec

The Asana Key grants access to task management, project data, and sensitive configurations. Exposure allows an attacker to exfiltrate proprietary project information, manipulate project timelines, or cause operational disruption.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
