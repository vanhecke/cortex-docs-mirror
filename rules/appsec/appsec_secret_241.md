# NX Cloud token detected in code

ID: appsec/appsec_secret_241
Severity: High
Tags: cortex-cloud, appsec

The NX Cloud token (read-write) grants access to the remote cache. Exposure risks cache poisoning by uploading modified output files, allowing attackers to run arbitrary code on developer machines or CI systems.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
