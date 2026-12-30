# Nessus Agent Key detected in code

ID: appsec/appsec_secret_269
Severity: Medium
Tags: cortex-cloud, appsec

The Nessus Agent Key is used by an Agent to link itself to the Manager console for vulnerability scanning. Exposure grants an attacker the ability to impersonate a legitimate agent or gain insights into the organization's vulnerability scanning schedule and results.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
