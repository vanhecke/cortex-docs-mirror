# GitLab Token detected in code

ID: appsec/appsec_secret_44
Severity: Medium
Tags: cortex-cloud, appsec

A GitLab Token (Personal Access Token) is used for API authentication and Git access via HTTP Basic Auth. A leaked token allows an attacker to impersonate the user, gaining access to private repositories, group assets, and the ability to tamper with the software development lifecycle.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
