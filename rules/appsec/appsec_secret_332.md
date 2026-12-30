# Trendmicro Cloudone Apikey v1 detected in code

ID: appsec/appsec_secret_332
Severity: Medium
Tags: cortex-cloud, appsec

The Trend Micro Cloud One API Key grants control over cloud workload security. Exposure is a Critical Risk allowing an attacker to disable intrusion prevention systems (IPS), modify firewall rules, or whitelist malicious file hashes across your server fleet.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
