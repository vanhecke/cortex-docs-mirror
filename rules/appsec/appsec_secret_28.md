# Buildkite Agent Token detected in code

ID: appsec/appsec_secret_28
Severity: Low
Tags: cortex-cloud, appsec

The Buildkite Agent Token is required for an agent to connect to the Buildkite service and receive work. Exposure allows an attacker to register a rogue agent or perform unauthorized actions, potentially leading to unauthorized execution of arbitrary code within your build environment and supply chain compromise.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
