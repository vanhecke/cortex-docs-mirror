# Artifactory Basic Auth Credentials detected in code

ID: appsec/appsec_secret_338
Severity: Low
Tags: cortex-cloud, appsec

Artifactory Basic Auth Credentials (User/Pass) often belong to service accounts with broad privileges. Exposure is a Critical Risk allowing an attacker to log in to the UI or API, potentially deleting repositories or altering permission targets for other users.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
