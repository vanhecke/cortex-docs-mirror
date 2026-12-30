# Razorpay API key detected in code

ID: appsec/appsec_secret_231
Severity: Medium
Tags: cortex-cloud, appsec

The Razorpay API key authenticates API requests to the payment services. Exposure is an Extremely Critical Risk, allowing malicious actors to gain unauthorized access to your payment gateway, resulting in fraudulent transactions, theft of funds, and data breaches of customer financial information.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
