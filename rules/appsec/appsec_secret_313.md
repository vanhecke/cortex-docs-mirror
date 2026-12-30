# Sourcegraph Access Token v3 detected in code

ID: appsec/appsec_secret_313
Severity: Medium
Tags: cortex-cloud, appsec

The Sourcegraph Access Token grants unauthenticated programmatic access to your organization's entire codebase, search history, and code insights. Exposure is a Critical Risk that can lead to massive intellectual property theft and aids in reconnaissance to find other hardcoded credentials or vulnerabilities across your entire source code history.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
