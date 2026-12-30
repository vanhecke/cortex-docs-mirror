# Mailjet Keys Secret detected in code

ID: appsec/appsec_secret_126
Severity: Medium
Tags: cortex-cloud, appsec

The Mailjet Keys Secret is the confidential component required for full authentication. Exposure is a critical breach that grants unauthorized parties access to the account, enabling them to send spam or phishing campaigns using the organization's identity.

## Response

To remediate exposed API & Service Keys: Log in to the service provider's dashboard. Navigate to the API or credentials settings to locate the exposed key. Rotate or regenerate the compromised key immediately. Update your application configuration or environment variables with the new key. Next, remove the secret from your codebase: Locate the exposed key in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
