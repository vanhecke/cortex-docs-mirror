# DigitalOcean Spaces secret detected in code

ID: appsec/appsec_secret_251
Severity: Medium
Tags: cortex-cloud, appsec

The DigitalOcean Spaces Secret Key is the highly confidential component granting S3-compatible programmatic access to object storage buckets. Exposure is a Critical Risk as it allows unauthorized parties to read, write, or delete data in the associated buckets, resulting in massive data leakage, corruption, or financial loss.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
