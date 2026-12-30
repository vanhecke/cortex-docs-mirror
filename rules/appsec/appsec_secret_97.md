# Shopify Private App Token detected in code

ID: appsec/appsec_secret_97
Severity: Medium
Tags: cortex-cloud, appsec

The Shopify Private App Token grants programmatic access to store data. Exposure is a Critical Risk allowing an attacker to read or modify sensitive store data (customer lists, sales, products), leading to a major data breach or e-commerce fraud.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
