# Base64 Midtrans API Key detected in code

ID: appsec/appsec_secret_273
Severity: Medium
Tags: cortex-cloud, appsec

The Base64 Midtrans API Key carries the same Extremely Critical Risk as the plaintext key. The attacker simply decodes the string to gain access to the payment gateway for fraudulent transactions, theft of funds, and data breaches.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
