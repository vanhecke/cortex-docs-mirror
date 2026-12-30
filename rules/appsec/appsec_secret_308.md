# DigitalOcean Personal Access Token v1 detected in code

ID: appsec/appsec_secret_308
Severity: Medium
Tags: cortex-cloud, appsec

The DigitalOcean Personal Access Token (PAT) grants programmatic access to manage resources like Droplets, Networks, and Kubernetes clusters. Exposure allows an attacker to unauthorizedly manage or destroy infrastructure, resulting in data breaches, operational disruption, and financial abuse of cloud resources. This is a Critical Compromise.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
