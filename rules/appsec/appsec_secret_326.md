# Shippo API token was detected in code

ID: appsec/appsec_secret_326
Severity: High
Tags: cortex-cloud, appsec

The Shippo API Token connects your application to multi-carrier shipping networks. Exposure is a High Financial Risk allowing an attacker to generate fraudulent shipping labels on your account or harvest customer physical address data from shipment histories.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
