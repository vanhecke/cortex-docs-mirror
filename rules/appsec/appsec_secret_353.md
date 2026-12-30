# GitLab Feature Flags Client Token detected in code

ID: appsec/appsec_secret_353
Severity: Low
Tags: cortex-cloud, appsec

The GitLab Feature Flags Client Token grants read-only access to flag configurations. Exposure is a Low-to-Medium Risk allowing an attacker to enumerate hidden features before they are released, aiding in competitive intelligence or finding unreleased attack surfaces.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
