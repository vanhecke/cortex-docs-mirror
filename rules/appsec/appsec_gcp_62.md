# GCP Storage Bucket does not have Access and Storage Logging enabled misconfiguration detected in cod

ID: appsec/appsec_gcp_62
Severity: Low
Tags: cortex-cloud, appsec

Some resources require a record of who access them and when.

## Response

Resource: google_storage_bucket Arguments: logging/log_bucket to specify a Bucket to store access log in. resource "google_storage_bucket" "logging" { name = "jgwloggingbucket" location = var.location uniform_bucket_level_access = true + logging { + log_bucket = "mylovelybucket" + } }
