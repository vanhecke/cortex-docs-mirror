# GCP Dataproc clusters are anonymously or publicly accessible misconfiguration detected in code
RuleID: APPSEC_GCP_98
Sev: HIGH
Cat: Public Exposure
Subcat: Database Endpoints
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-98

## Impact

Ensure that Dataproc clusters are not anonymously or publicly accessible

## How to Fix

Resource: google_dataproc_cluster_iam_member Field: member Resource: google_dataproc_cluster_iam_binding Field: members //Option 1 resource "google_dataproc_cluster_iam_member" "editor" { cluster = "your-dataproc-cluster" role = "roles/editor" - member = "allUsers" - member = "allAuthenticatedUsers" } //Option 2 resource "google_dataproc_cluster_iam_binding" "editor" { cluster = "your-dataproc-cluster" role = "roles/editor" members = [ - "allUsers", - "allAuthenticatedUsers" ] }
