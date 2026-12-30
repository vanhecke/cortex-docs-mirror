# Zendesk Token detected in code

ID: appsec/appsec_secret_137
Severity: High
Tags: cortex-cloud, appsec

The Zendesk Token grants programmatic access to customer support data. Exposure leads to a data breach of sensitive customer data, allowing an attacker to manipulate helpdesk data, delete tickets, or engage in customer phishing campaigns.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
