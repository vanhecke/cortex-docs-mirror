# Artifactory Reference Token With Host detected in code

ID: appsec/appsec_secret_336
Severity: Low
Tags: cortex-cloud, appsec

The Artifactory Reference Token (With Host) is a specialized token containing the target instance URL. Exposure is a Critical Risk as it provides both the credentials and the exact location of the artifact registry, removing the need for an attacker to perform reconnaissance.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
