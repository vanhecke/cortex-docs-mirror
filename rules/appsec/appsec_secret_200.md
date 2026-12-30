# Kubernetes cluster credentials detected in code

ID: appsec/appsec_secret_200
Severity: Medium
Tags: cortex-cloud, appsec

Kubernetes Cluster Credentials (e.g., tokens, kubeconfig) grant an attacker the ability to interact with the API server. Exposure leads to full control over the cluster's workload, allowing an attacker to deploy malicious containers, steal secrets (from K8s Secrets), or execute container escape attacks, posing a Critical Risk to the application environment.

## Response

To remediate exposed Cloud & Infrastructure credentials: Log in to your cloud provider's console. Locate the identity or service account associated with the compromised credentials. Revoke or deactivate the compromised keys immediately. Generate a new set of credentials. Update your environment variables, secrets manager, or pipelines with the new values. Next, remove the secret from your codebase: Locate the exposed secret in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved. Warning: Revoking infrastructure keys may cause immediate downtime. Ensure you have identified all dependent services before revoking.
