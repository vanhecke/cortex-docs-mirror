# Stripe Access Key detected in code

ID: appsec/appsec_secret_17
Severity: Medium
Tags: cortex-cloud, appsec

The Stripe Access Key (Secret API Key) grants unrestricted access to all Stripe API requests. Exposure is an Extremely Critical Risk, allowing an attacker to initiate fraudulent transactions, manipulate billing subscriptions, and potentially exfiltrate sensitive financial and customer data.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
