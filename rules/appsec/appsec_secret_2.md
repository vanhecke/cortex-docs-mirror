# AWS Credentials detected in code

ID: appsec/appsec_secret_2
Severity: High
Tags: cortex-cloud, appsec

An AWS Access Key and Secret Key pair grants programmatic access to the entire range of AWS resources available to the associated IAM identity. Exposure allows an attacker to impersonate the IAM user, leading to unauthorized infrastructure modification, data theft from S3 buckets, financial abuse of services, and potential full account compromise. This is a Critical Risk.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
