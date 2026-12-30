# Brave Search API Key detected in code

ID: appsec/appsec_secret_329
Severity: High
Tags: cortex-cloud, appsec

The Brave Search API Key grants programmatic access to Brave's search index. Exposure is a Medium Risk that allows an attacker to exhaust your paid search query limits, causing denial-of-service for features in your application that rely on web search results.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
