# Jenkins API Token detected in code

ID: appsec/appsec_secret_268
Severity: Low
Tags: cortex-cloud, appsec

The Jenkins API Token is generated for programmatic API access to the CI/CD controller. An exposed token can be exploited to achieve Remote Code Execution (RCE) on the controller, extract encrypted secrets, or trigger unauthorized build and deployment processes.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
