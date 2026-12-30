# Azure Search Admin Key detected in code

ID: appsec/appsec_secret_301
Severity: Medium
Tags: cortex-cloud, appsec

The Azure Search Admin Key grants full administrative control over the search index, data sources, and indexers. Exposure allows an attacker to access, modify, or delete the indexed data.

## Response

To remediate exposed Database credentials: Log in to your database administration tool or console. Identify the database user associated with the exposed connection string. Rotate the password for that specific database user immediately. Update the connection strings in your application configuration or secrets manager. Restart your application instances if necessary to apply the new connection string. Next, remove the secret from your codebase: Locate the exposed connection string in your codebase. Replace the hardcoded value with a secure variable or reference. Finally, clean your version control history: Permanently remove the sensitive data from your version control history to ensure it cannot be retrieved.
