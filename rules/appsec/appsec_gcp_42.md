# GCP IAM Service account does have admin privileges misconfiguration detected in code
RuleID: APPSEC_GCP_42
Sev: HIGH
Cat: IAM
Subcat: Overly Permissive
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-gcp-42

## Impact

Ensure that Service Account has no Admin privileges

## How to Fix

Resource: google_project_iam_member Arguments: role + member resource "google_project_iam_member" "project" { project = "your-project-id" - role = "roles/owner" - member = "user:test@example-project.iam.gserviceaccount.com" }
