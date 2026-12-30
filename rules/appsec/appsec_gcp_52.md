# GCP PostgreSQL instance database flag log_connections is disabled misconfiguration detected in code

ID: appsec/appsec_gcp_52
Severity: Low
Tags: cortex-cloud, appsec

PostgreSQL does not log attempted connections by default. Enabling the log_connections setting creates log entries for each attempted connection to the server, along with successful completion of client authentication. This information can be useful in troubleshooting issues and to determine any unusual connection attempts to the server. We recommend you set the log_connections database flag for Cloud SQL PostgreSQL instances to on.

## Response

Resource: google_sql_database_instance Arguments: database_version = "POSTGRES_* " settings::database_flags: key:"log_connections", value: by default set to "off" resource "google_sql_database_instance" "default" { name = "master-instance" database_version = "POSTGRES_11" region = "us-central1" settings { + database_flags { + name = "log_connections" + value = "on" } } }
