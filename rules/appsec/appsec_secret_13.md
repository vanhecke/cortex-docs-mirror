# Private Key detected in code

ID: appsec/appsec_secret_13
Severity: Medium
Tags: cortex-cloud, appsec

A Private Key (e.g., RSA, EC, SSH) is a foundational cryptographic material used to decrypt data, sign transactions, or establish secure connections. Exposure is a Catastrophic Risk that leads to unauthorized decryption of sensitive information, impersonation of the key owner, and compromise of secure communications.

## Response

To remediate a generic or high-entropy secret: Identify the service or resource protected by this secret (investigate variable names or surrounding code for context). Log in to the identified service and rotate the credentials. If the service cannot be identified, treat the secret as critical: check if it matches internal passwords or keys and rotate them as a precaution. Update your application configuration with the new value. Next, remove the secret from your codebase: Locate the exposed string in your codebase. Remove it or replace it with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
