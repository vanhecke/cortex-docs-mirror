# MSSQL Credentials detected in code

ID: appsec/appsec_secret_281
Severity: Low
Tags: cortex-cloud, appsec

MSSQL Credentials (username/password) grant a Microsoft SQL Server login. Exposure is a Critical Risk that allows an attacker to gain unauthorized data access, modification, or deletion at the database layer.

## Response

To remediate exposed Database credentials: Log in to your database administration tool or console. Identify the database user associated with the exposed connection string. Rotate the password for that specific database user immediately. Update the connection strings in your application configuration or secrets manager. Restart your application instances if necessary to apply the new connection string. Next, remove the secret from your codebase: Locate the exposed connection string in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
