# Contentful Content Delivery API Key detected in code

ID: appsec/appsec_secret_143
Severity: Low
Tags: cortex-cloud, appsec

The Contentful Content Delivery API Key is a read-only token for published content. Exposure grants a malicious actor read-only access to all published entries, risking unauthorized data exfiltration and potential Denial of Service (DoS) attack via unexpected server bills.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
