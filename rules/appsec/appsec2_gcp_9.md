# GCP Container Registry repositories are anonymously or publicly accessible misconfiguration detected
RuleID: APPSEC2_GCP_9
Sev: HIGH
Cat: Public Exposure
Subcat: Storage Buckets
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-gcp-9

## Impact

Ensure that Container Registry repositories are not anonymously or publicly accessible

## How to Fix

Resource: google_storage_bucket_iam_binding Field: members Resource: google_storage_bucket_iam_member Field: member Google Container Registry (GCR) does not have IAM-specific resources in Terraform. Instead, GCR IAM is handled via GCS IAM resources as seen in the below examples. resource "google_storage_bucket_iam_binding" "gcr_public_binding" { bucket = google_storage_bucket.default.name role = "roles/storage.viewer" members = [ - "allUsers", - "allAuthenticatedUsers", ] } --- resource "google_artifact_registry_repository_iam_member" "public_member" { provider = google-beta location = google_artifact_registry_repository.my-repo.location repository = google_artifact_registry_repository.my-repo.name role = "roles/artifactregistry.writer" - member = "allUsers" - member = "allAuthenticatedUsers" } --- resource "google_storage_bucket_iam_member" "gcr_public_member" { bucket = google_storage_bucket.default.name role = "roles/storage.viewer" - member = "allUsers" - member = "allAuthenticatedUsers" }
