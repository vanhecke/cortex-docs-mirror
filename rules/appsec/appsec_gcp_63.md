# GCP storage bucket is logging to itself misconfiguration detected in code

ID: appsec/appsec_gcp_63
Severity: Low
Tags: cortex-cloud, appsec

A check to ensure that the specified logging bucket is not itself. A bucket must not log access to itself, logging requires a second separate bucket.

## Response

Resource: google_storage_bucket This check will trigger if you attempt to self reference: resource "google_storage_bucket" "mylovelybucket" { name = "mylovelybucket" location = var.location uniform_bucket_level_access = true logging { log_bucket = "mylovelybucket" } }
