# Google Bard API Key detected in code

ID: appsec/appsec_secret_177
Severity: Medium
Tags: cortex-cloud, appsec

The Google Bard API Key authenticates requests to costly and proprietary AI models. Exposure is an Extremely Critical Risk, enabling an attacker to trigger massive consumption and billing fraud, and potentially access or poison enterprise data pipelines connected to the models.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
