# NuGet API Key detected in code

ID: appsec/appsec_secret_99
Severity: Medium
Tags: cortex-cloud, appsec

A NuGet API Key is a token used for publishing packages and managing the NuGet gallery. Compromise enables an attacker to perform unauthorized package management operations, including injecting malicious payloads into packages consumed by the .NET ecosystem.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
