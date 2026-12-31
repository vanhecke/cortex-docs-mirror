# Default Service Account is used at organization level misconfiguration detected in code
RuleID: APPSEC_GCP_47
Sev: HIGH
Cat: IAM
Subcat: Overly Permissive
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-gcp-47

## Impact

A service account is a special Google account that belongs to an application or a VM, not to an individual end-user. The application uses the service account to call the service's Google API so that users are not directly involved. Service accounts represent service-level security of application or VM Resources, determined by the roles assigned to them. The use of Default service accounts should be avoided, see below for details. We recommend you do not set IAM role bindings using the default Compute Engine and App Engine service account. Default Compute Engine Service Account: Used by GKE, Compute, DataProc, DataFlow, Composer. project-number-compute@developer.gserviceaccount.com Default Appspot Service Account: Used by App Engine, Cloud Functions, App Engine based services. project-id@appspot.gserviceaccount.com

## How to Fix

Resource: google_organization_iam_member google_organization_iam_binding Arguments: member resource "google_organization_iam_member" "organization" { org_id = "your-org-id" role = "roles/owner" - member = "project-number-compute@developer.gserviceaccount.com" - member = "project-id@appspot.gserviceaccount.com" } --- resource "google_organization_iam_member" "organization" { org_id = "your-org-id" role = "roles/owner" - members = [ "project-number-compute@developer.gserviceaccount.com", "project-id@appspot.gserviceaccount.com" ] }
