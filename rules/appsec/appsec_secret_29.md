# CircleCI Personal Token detected in code

ID: appsec/appsec_secret_29
Severity: Medium
Tags: cortex-cloud, appsec

A CircleCI Personal Token grants full read and write permissions for API interaction with CI/CD services. Exposure of this token allows an attacker to execute unauthorized workflows, manipulate build processes, or access sensitive environment variables, leading to supply chain disruption or data exfiltration.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
