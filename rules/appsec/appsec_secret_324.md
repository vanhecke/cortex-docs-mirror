# GitLab Runner Authentication Token was detected in code

ID: appsec/appsec_secret_324
Severity: High
Tags: cortex-cloud, appsec

The GitLab Runner Authentication Token connects a build agent to the GitLab instance. Exposure is a High Risk allowing an attacker to register a "rogue runner" that intercepts legitimate build jobs, stealing environment variables and secrets meant for production deployments.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
