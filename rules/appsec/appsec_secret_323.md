# GitLab Deploy Token was detected in code

ID: appsec/appsec_secret_323
Severity: High
Tags: cortex-cloud, appsec

The GitLab Deploy Token is typically a scoped credential for CI/CD operations. Exposure is a High Risk granting an attacker read-access to pull proprietary source code or container images from the registry, facilitating IP theft and reconnaissance of internal architecture.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
