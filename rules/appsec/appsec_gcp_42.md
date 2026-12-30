# GCP IAM Service account does have admin privileges misconfiguration detected in code

ID: appsec/appsec_gcp_42
Severity: High
Tags: cortex-cloud, appsec

Ensure that Service Account has no Admin privileges

## Response

Resource: google_project_iam_member Arguments: role + member resource "google_project_iam_member" "project" { project = "your-project-id" - role = "roles/owner" - member = "user:test@example-project.iam.gserviceaccount.com" }
