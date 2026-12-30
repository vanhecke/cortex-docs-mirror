# Clojars Deploy Token detected in code

ID: appsec/appsec_secret_106
Severity: Medium
Tags: cortex-cloud, appsec

A Clojars Deploy Token authenticates individuals to publish or manage artifacts in the Clojars repository. Exposure of this secret allows an attacker to impersonate an authorized user, leading to unauthorized publication, modification, or deletion of library artifacts, which is a severe form of supply chain attack.

## Response

To remediate exposed Source Control or CI/CD tokens: Log in to the relevant system or provider. Navigate to the settings menu to locate the exposed credential. Revoke or delete the compromised token immediately. Generate a new token if continued access is required. Update any dependent systems or services with the new credential. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
