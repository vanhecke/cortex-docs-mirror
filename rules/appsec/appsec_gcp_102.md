# GCP Cloud Run services are anonymously or publicly accessible misconfiguration detected in code
RuleID: APPSEC_GCP_102
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-102

## Impact

Ensure that GCP Cloud Run services are not anonymously or publicly accessible

## How to Fix

Resource: google_cloud_run_service_iam_binding Field: members Resource: google_cloud_run_service_iam_member Field: member resource "google_cloud_run_service_iam_binding" "public_binding" { location = google_cloud_run_service.default.location service = google_cloud_run_service.default.name role = "roles/run.invoker" members = [ - "allUsers", - "allAuthenticatedUsers", ] } resource "google_cloud_run_service_iam_member" "public_member" { location = google_cloud_run_service.default.location service = google_cloud_run_service.default.name role = "roles/run.invoker" - member = "allUsers" - member = "allAuthenticatedUsers" }
