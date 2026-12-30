# Atlassian Access Token detected in code

ID: appsec/appsec_secret_274
Severity: Low
Tags: cortex-cloud, appsec

An Atlassian Access Token is a long-lived token used to authenticate programmatic access to Atlassian services like Jira, Confluence, or Bitbucket. A leaked token grants the attacker the ability to impersonate the token owner and access project data, modify issue statuses, or download source code.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
