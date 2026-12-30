# Bitbucket Key detected in code

ID: appsec/appsec_secret_27
Severity: Medium
Tags: cortex-cloud, appsec

A Bitbucket Key (Client ID/Secret) is used to authenticate programmatic access to Bitbucket Cloud APIs and repositories. Exposure of this secret allows an attacker to tamper with version control, steal proprietary code, or perform unauthorized actions on Bitbucket resources.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
