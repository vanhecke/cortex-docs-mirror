# Infracost API Key was detected in code

ID: appsec/appsec_secret_327
Severity: High
Tags: cortex-cloud, appsec

The Infracost API Key connects to cloud cost estimation services. Exposure is a Low Risk primarily affecting your account's query quota, though it could prevent engineers from receiving accurate cost diffs in pull requests, obscuring potential cloud bill spikes.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
