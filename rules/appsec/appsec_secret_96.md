# Crates API Token detected in code

ID: appsec/appsec_secret_96
Severity: Medium
Tags: cortex-cloud, appsec

The Crates API Token is used to authenticate publishing and managing packages on the Rust package registry (crates.io). Exposure of this token allows for the manipulation of published crates, creating a severe supply chain risk for Rust projects.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
