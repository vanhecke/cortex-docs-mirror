# GCP storage bucket is logging to itself misconfiguration detected in code
RuleID: APPSEC_GCP_63
Sev: LOW
Cat: Storage
Subcat: Alerting
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: f86eb55e-e113-4248-9471-774d5f0e7f0b
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-gcp-63

## Impact

A check to ensure that the specified logging bucket is not itself. A bucket must not log access to itself, logging requires a second separate bucket.

## How to Fix

Resource: google_storage_bucket This check will trigger if you attempt to self reference: resource "google_storage_bucket" "mylovelybucket" { name = "mylovelybucket" location = var.location uniform_bucket_level_access = true logging { log_bucket = "mylovelybucket" } }
