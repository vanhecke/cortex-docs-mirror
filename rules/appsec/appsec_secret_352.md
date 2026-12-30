# Firecrawl API Key detected in code

ID: appsec/appsec_secret_352
Severity: Low
Tags: cortex-cloud, appsec

The Firecrawl API Key is used for turning websites into LLM-ready data. Exposure is a Medium Risk allowing an attacker to use your credits to scrape massive amounts of data from the web, potentially violating terms of service and incurring costs on your account.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
