# GCP Storage bucket is anonymously or publicly accessible misconfiguration detected in code
RuleID: APPSEC_GCP_28
Sev: HIGH
Cat: Public Exposure
Subcat: Storage Buckets
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-28

## Impact

Allowing anonymous or public access to a Cloud Storage bucket grants permissions to anyone to access the bucket's content. If you are storing sensitive data in the bucket anonymous and public access may not be desired. We recommend you ensure anonymous and public access to a bucket is not allowed.

## How to Fix

Resource: google_storage_bucket_iam_member Arguments: member Resource: google_storage_bucket_iam_binding Field: members //Option 1 resource "google_storage_bucket_iam_member" "member" { bucket = google_storage_bucket.default.name role = "roles/storage.admin" - member = "allUsers" - member = "allAuthenticatedUsers" } //Option 2 resource "google_storage_bucket_iam_binding" "binding" { bucket = google_storage_bucket.default.name role = "roles/storage.admin" members = [ - "allAuthenticatedUsers", - "allUsers" ] }
