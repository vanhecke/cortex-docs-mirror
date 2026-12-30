# GCP Artifact Registry repositories are anonymously or publicly accessible misconfiguration detected

ID: appsec/appsec_gcp_101
Severity: High
Tags: cortex-cloud, appsec

Ensure that Artifact Registry repositories are not anonymously or publicly accessible

## Response

Resource: google_artifact_registry_repository_iam_binding Field: members Resource: google_storage_bucket_iam_member Field: member resource "google_artifact_registry_repository_iam_binding" "public_binding" { provider = google-beta location = google_artifact_registry_repository.my-repo.location repository = google_artifact_registry_repository.my-repo.name role = "roles/artifactregistry.writer" members = [ - "allUsers", - "allAuthenticatedUsers", ] } --- resource "google_artifact_registry_repository_iam_member" "public_member" { provider = google-beta location = google_artifact_registry_repository.my-repo.location repository = google_artifact_registry_repository.my-repo.name role = "roles/artifactregistry.writer" - member = "allUsers" - member = "allAuthenticatedUsers" }
