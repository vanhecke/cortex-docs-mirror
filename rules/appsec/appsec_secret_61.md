# Python Package Index Key detected in code

ID: appsec/appsec_secret_61
Severity: High
Tags: cortex-cloud, appsec

The Python Package Index (PyPI) Key is an API token used for publishing, modifying, or deleting Python packages. Compromise of this key represents a critical supply chain risk, allowing an attacker to inject malicious code into widely consumed libraries.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
