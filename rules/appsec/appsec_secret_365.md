# PayPal OAuth2 Keys detected in code

ID: appsec/appsec_secret_365
Severity: Low
Tags: cortex-cloud, appsec

The PayPal OAuth2 Key allows an app to act on behalf of a PayPal account. Exposure is an Extremely Critical Risk allowing an attacker to initiate payouts, issue refunds to their own accounts, or view sensitive transaction histories involving real money.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
