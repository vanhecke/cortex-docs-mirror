# MSSQL Connection String detected in code

ID: appsec/appsec_secret_282
Severity: Low
Tags: cortex-cloud, appsec

The MSSQL Connection String exposes cleartext user credentials (UID/PWD). This is a Catastrophic Risk providing an attacker with all components needed for a full, unauthenticated database takeover.

## Response

To remediate exposed Database credentials: Log in to your database administration tool or console. Identify the database user associated with the exposed connection string. Rotate the password for that specific database user immediately. Update the connection strings in your application configuration or secrets manager. Restart your application instances if necessary to apply the new connection string. Next, remove the secret from your codebase: Locate the exposed connection string in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
