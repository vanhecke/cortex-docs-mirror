# Azure OpenAI API key detected in code

ID: appsec/appsec_secret_238
Severity: Medium
Tags: cortex-cloud, appsec

The Azure OpenAI API Key is the confidential credential used to authenticate requests to your proprietary AI model capabilities. Exposure of this key is a Critical Risk, granting an attacker the "front door" to the service, enabling billing fraud, resource consumption abuse, and potential access to enterprise data pipelines and model outputs.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
