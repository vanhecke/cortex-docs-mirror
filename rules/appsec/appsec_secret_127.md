# Pusher Channels Key detected in code

ID: appsec/appsec_secret_127
Severity: Low
Tags: cortex-cloud, appsec

The Pusher Channels Key is the public identifier used to authenticate the application connecting to the real-time messaging service. When combined with the Secret, it allows an attacker to compromise private channels and potentially intercept and manipulate messages.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
