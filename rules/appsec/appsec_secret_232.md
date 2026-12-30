# PGP Private Key detected in code

ID: appsec/appsec_secret_232
Severity: Medium
Tags: cortex-cloud, appsec

The PGP Private Key is used to decrypt messages and digitally sign messages or files. Exposure is a Catastrophic Risk that allows an attacker to decrypt sensitive information, impersonate the key owner by forging digital signatures, and compromise the confidentiality and integrity of data.

## Response

To remediate a generic or high-entropy secret: Identify the service or resource protected by this secret (investigate variable names or surrounding code for context). Log in to the identified service and rotate the credentials. If the service cannot be identified, treat the secret as critical: check if it matches internal passwords or keys and rotate them as a precaution. Update your application configuration with the new value. Next, remove the secret from your codebase: Locate the exposed string in your codebase. Remove it or replace it with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
