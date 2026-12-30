# Splunk authentication token detected in code

ID: appsec/appsec_secret_198
Severity: Medium
Tags: cortex-cloud, appsec

The Splunk Authentication Token grants access to sensitive operational data, security logs (SIEM data), and application metrics. An attacker can use this data for reconnaissance, or manipulate/delete logs to mask their activities.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
