# GCP PostgreSQL instance database flag log_disconnections is disabled misconfiguration detected in co

ID: appsec/appsec_gcp_53
Severity: Low
Tags: cortex-cloud, appsec

Enabling the log_disconnections database flag logs the end of each session, including the session duration. PostgreSQL does not log session details by default, including duration and session end details. Enabling the log_disconnections database flag creates log entries at the end of each session, useful when troubleshooting issues and determining unusual activity across a time period. The log_disconnections and log_connections work hand in hand and usually the pair would be enabled/disabled together. We recommended you set the log_disconnections flag for a PostgreSQL instance to On.

## Response

Resource: google_sql_database_instance Arguments: database_version = "POSTGRES_* " settings::database_flags: key:"log_disconnections", value: by default set to "off" resource "google_sql_database_instance" "default" { name = "master-instance" database_version = "POSTGRES_11" region = "us-central1" settings { + database_flags { + name = "log_disconnections" + value = "on" } } }
