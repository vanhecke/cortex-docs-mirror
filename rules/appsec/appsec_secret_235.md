# GitHub App Keys detected in code

ID: appsec/appsec_secret_235
Severity: Medium
Tags: cortex-cloud, appsec

GitHub App Keys are sensitive developer or build credentials (such as a Personal Access Token or an app’s Client ID/Secret) used to authenticate CI runners or publishing pipelines. Exposure allows attackers to impersonate a developer or automation system, leading to a critical supply chain attack.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
