# MongoDB Atlas Keys ID detected in code

ID: appsec/appsec_secret_117
Severity: Low
Tags: cortex-cloud, appsec

The MongoDB Atlas Keys ID is the public key component. When exposed with the Private Key (Secret), it completes the credential set, granting attackers full, unauthorized control over the database system, enabling catastrophic data breaches.

## Response

To remediate exposed Database credentials: Log in to your database administration tool or console. Identify the database user associated with the exposed connection string. Rotate the password for that specific database user immediately. Update the connection strings in your application configuration or secrets manager. Restart your application instances if necessary to apply the new connection string. Next, remove the secret from your codebase: Locate the exposed connection string in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
