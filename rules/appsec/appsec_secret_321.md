# Artifactory Access Token detected in code

ID: appsec/appsec_secret_321
Severity: High
Tags: cortex-cloud, appsec

The Artifactory Access Token authenticates to the JFrog ecosystem. Exposure is a Critical Supply Chain Risk allowing an attacker to overwrite binary artifacts or inject malicious dependencies (e.g., into npm/maven repos), which are then automatically pulled by downstream build pipelines.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
