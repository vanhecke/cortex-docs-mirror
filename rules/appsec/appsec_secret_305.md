# Trendmicro Cloudone Apikey v2 detected in code

ID: appsec/appsec_secret_305
Severity: Medium
Tags: cortex-cloud, appsec

The Trendmicro Cloudone Apikey grants access to the cloud security platform API. Exposure allows an attacker to read or manipulate security configurations, potentially bypassing detection or gaining insight into your security posture.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
