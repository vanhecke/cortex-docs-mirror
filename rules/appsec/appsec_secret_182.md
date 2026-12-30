# SMTP credentials Password detected in code

ID: appsec/appsec_secret_182
Severity: Medium
Tags: cortex-cloud, appsec

The SMTP credentials Password grants authentication to the email server. Exposure allows an attacker to impersonate the organization to send emails, leading to widespread phishing, domain blacklisting, and severe reputation damage.

## Response

To remediate exposed Database credentials: Log in to your database administration tool or console. Identify the database user associated with the exposed connection string. Rotate the password for that specific database user immediately. Update the connection strings in your application configuration or secrets manager. Restart your application instances if necessary to apply the new connection string. Next, remove the secret from your codebase: Locate the exposed connection string in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
