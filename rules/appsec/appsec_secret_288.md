# Base64 AWS IAM Access Key detected in code

ID: appsec/appsec_secret_288
Severity: High
Tags: cortex-cloud, appsec

A Base64 encoded AWS IAM Access Key is the public identifier component of the IAM credential pair. While less sensitive than the secret key, its exposure aids an attacker in profiling the targeted account, providing the necessary ID component to exploit a potential Secret Key leak. (Base64 encoding is not encryption).

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
