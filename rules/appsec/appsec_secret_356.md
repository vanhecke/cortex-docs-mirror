# Checkout.com Sandbox API Secret Key detected in code

ID: appsec/appsec_secret_356
Severity: Low
Tags: cortex-cloud, appsec

The Checkout.com Sandbox API Secret Key is for test environments. Exposure is a Medium Risk; while no real money is lost, attackers can use the sandbox to validate stolen credit card numbers (carding) or disrupt your development team's testing workflows.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
