# GitGuardian Public Monitoring API Key detected in code

ID: appsec/appsec_secret_121
Severity: Medium
Tags: cortex-cloud, appsec

The GitGuardian Monitoring API Key provides internal security data and analytics. Exposure grants an attacker insights into your security posture and prioritized vulnerabilities, which they can use to optimize their exploitation efforts.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
