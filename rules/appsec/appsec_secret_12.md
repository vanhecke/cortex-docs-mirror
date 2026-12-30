# NPM Token detected in code

ID: appsec/appsec_secret_12
Severity: Low
Tags: cortex-cloud, appsec

The NPM Token authenticates the user or system to the NPM registry for operations like publishing, modifying, and deleting packages. Compromise of this token enables an attacker to perform unauthorized package management operations, which could result in malicious code injection into downstream dependencies or complete package takeover.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
