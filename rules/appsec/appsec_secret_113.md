# MonkeyLearn API Key detected in code

ID: appsec/appsec_secret_113
Severity: Medium
Tags: cortex-cloud, appsec

The MonkeyLearn API Key grants access to machine learning models for text data analysis. Exposure allows for unauthorized usage of high-cost services, leading to billing fraud, and potential exfiltration or manipulation of sensitive training/inference data.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
