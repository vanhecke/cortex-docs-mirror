# LDAP Credentials detected in code

ID: appsec/appsec_secret_157
Severity: Medium
Tags: cortex-cloud, appsec

LDAP Credentials (username/password) grant authentication access to the directory service. Exposure allows an attacker to gain unauthorized access and data leakage of sensitive organizational directory information and user attributes.

## Response

To remediate exposed Database credentials: Log in to your database administration tool or console. Identify the database user associated with the exposed connection string. Rotate the password for that specific database user immediately. Update the connection strings in your application configuration or secrets manager. Restart your application instances if necessary to apply the new connection string. Next, remove the secret from your codebase: Locate the exposed connection string in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
