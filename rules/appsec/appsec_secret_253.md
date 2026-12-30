# LaunchDarkly SDK key detected in code

ID: appsec/appsec_secret_253
Severity: Medium
Tags: cortex-cloud, appsec

The LaunchDarkly SDK Key is a confidential access key used to authenticate with the feature flagging service. Compromise of this key could allow an attacker to unauthorizedly access, modify, or disrupt feature flag configurations, potentially causing service instability or exposing critical business logic.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
