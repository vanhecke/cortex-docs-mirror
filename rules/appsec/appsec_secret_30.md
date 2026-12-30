# Codecov API key detected in code

ID: appsec/appsec_secret_30
Severity: Low
Tags: cortex-cloud, appsec

The Codecov API key grants access to code coverage reports. Exposure allows unauthorized access to coverage data and reports, potentially leading to the exposure of sensitive code information and the misuse of coverage data.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
