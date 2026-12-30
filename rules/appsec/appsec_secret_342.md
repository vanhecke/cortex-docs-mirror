# Artifactory Reference Token detected in code

ID: appsec/appsec_secret_342
Severity: Low
Tags: cortex-cloud, appsec

The Artifactory Reference Token is a lightweight token used for authentication. Exposure is a High Risk allowing an attacker to interact with the Artifactory API to pull dependencies or push malicious packages, compromising the integrity of the software supply chain.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
