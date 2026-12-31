# GCP PostgreSQL instance with log_checkpoints database flag is disabled misconfiguration detected in
RuleID: APPSEC_GCP_51
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 56f48aa7-73c7-4b85-bb71-2b4d063864d5
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-gcp-51

## Impact

Enabling log_checkpoints causes checkpoints and restart points to be logged in the server log. Some statistics are included in the log messages, including the number of buffers written, and the time spent writing them. This parameter can only be set in the postgresql.conf file or on the server command line. We recommended you set the log_checkpoints database flag for the Cloud SQL PostgreSQL instance to on.

## How to Fix

Resource: google_sql_database_instance Arguments: database_version = "POSTGRES_* " settings::database_flags: key:"log_checkpoints", value: by default set to "off" resource "google_sql_database_instance" "default" { name = "master-instance" database_version = "POSTGRES_11" region = "us-central1" settings { + database_flags { + name = "log_checkpoints" + value = "on" } } }
