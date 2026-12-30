# RubyGems API Key detected in code

ID: appsec/appsec_secret_64
Severity: Low
Tags: cortex-cloud, appsec

The RubyGems API Key is used for package management, including publishing and deleting Ruby libraries. Exposure of this key creates a critical supply chain vulnerability, enabling an attacker to tamper with published packages and distribute malicious code to consumers.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
