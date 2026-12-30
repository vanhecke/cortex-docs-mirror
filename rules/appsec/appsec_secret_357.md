# Contributed Systems Sidekiq API Key detected in code

ID: appsec/appsec_secret_357
Severity: Low
Tags: cortex-cloud, appsec

The Sidekiq API Key (Contributed Systems) protects the Ruby background job dashboard. Exposure is a High Risk allowing an attacker to view job queues (often containing PII in arguments), kill critical jobs, or retry failed jobs that may have side effects.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
