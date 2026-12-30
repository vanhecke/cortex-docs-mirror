# Artifactory Credentials detected in code

ID: appsec/appsec_secret_1
Severity: Medium
Tags: cortex-cloud, appsec

Artifactory Credentials are used to authenticate and authorize access to your artifact repository, managing proprietary libraries and binary resources. Exposure of this secret grants an attacker unauthorized access to the artifact repository, potentially leading to supply chain compromise, unauthorized publication of malicious artifacts, or theft of intellectual property.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
