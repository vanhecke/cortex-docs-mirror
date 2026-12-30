# Azure DevOps personal access token detected in code

ID: appsec/appsec_secret_197
Severity: Medium
Tags: cortex-cloud, appsec

An Azure DevOps Personal Access Token (PAT) is a long-lived credential used to authenticate programmatic access to the DevOps platform. A leaked token grants an attacker the ability to impersonate the user, enabling them to access, modify, or delete code repositories, work items, and build pipelines, leading to significant supply chain and intellectual property risk.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
