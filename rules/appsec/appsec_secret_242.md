# Plaid access token detected in code

ID: appsec/appsec_secret_242
Severity: Medium
Tags: cortex-cloud, appsec

The Plaid access token grants an application access to a user's sensitive financial data (bank accounts, transaction history). Exposure is a Critical Risk leading to unauthorized financial data exfiltration and severe privacy violations.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
