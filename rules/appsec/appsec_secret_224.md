# Encrypted Private Key detected in code

ID: appsec/appsec_secret_224
Severity: Medium
Tags: cortex-cloud, appsec

An Encrypted Private Key is a private key protected by a passphrase. Exposure is a High Risk because the passphrase may be weak, compromised, or discoverable. If the passphrase is leaked separately, the attacker gains full authentication and decryption capabilities.

## Response

To remediate a generic or high-entropy secret: Identify the service or resource protected by this secret (investigate variable names or surrounding code for context). Log in to the identified service and rotate the credentials. If the service cannot be identified, treat the secret as critical: check if it matches internal passwords or keys and rotate them as a precaution. Update your application configuration with the new value. Next, remove the secret from your codebase: Locate the exposed string in your codebase. Remove it or replace it with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
