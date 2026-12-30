# Akamai API client secret detected in code

ID: appsec/appsec_secret_210
Severity: Medium
Tags: cortex-cloud, appsec

The Akamai API Client Secret is the confidential credential granting programmatic access to content delivery and security configuration services. Exposure allows an attacker to impersonate the client and unauthorizedly modify CDN configurations or alter core WAF security policies, leading to service disruption or a bypass of perimeter defenses.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
