# GCP Storage Bucket does not have Access and Storage Logging enabled misconfiguration detected in cod
RuleID: APPSEC_GCP_62
Sev: LOW
Cat: Storage
Subcat: Alerting
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 5c1b3dec-df2d-4254-8c7d-37425f2c617a
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-gcp-62

## Impact

Some resources require a record of who access them and when.

## How to Fix

Resource: google_storage_bucket Arguments: logging/log_bucket to specify a Bucket to store access log in. resource "google_storage_bucket" "logging" { name = "jgwloggingbucket" location = var.location uniform_bucket_level_access = true + logging { + log_bucket = "mylovelybucket" + } }
