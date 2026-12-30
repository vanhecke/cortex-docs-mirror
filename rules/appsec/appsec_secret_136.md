# Lacework API Secrets detected in code

ID: appsec/appsec_secret_136
Severity: Medium
Tags: cortex-cloud, appsec

The Lacework API Secret is the confidential credential used with the KeyID to authenticate API requests to the cloud security platform. Exposure is a Critical Risk as it allows an attacker to impersonate your security application, granting them the ability to read sensitive cloud security and compliance data, disable security policies, or manipulate core security configurations.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
