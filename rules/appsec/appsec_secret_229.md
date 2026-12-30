# Base64 AWS IAM Secret Key detected in code

ID: appsec/appsec_secret_229
Severity: High
Tags: cortex-cloud, appsec

A Base64 encoded AWS IAM Secret Key is the confidential credential component used for programmatic access to AWS resources. Exposure allows an attacker to impersonate the IAM user, leading to unauthorized infrastructure modification, data theft, or financial abuse across the AWS account. (The Base64 encoding offers no security benefit and is treated as plaintext exposure). This is a Critical Risk.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
