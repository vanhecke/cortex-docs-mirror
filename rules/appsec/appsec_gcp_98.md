# GCP Dataproc clusters are anonymously or publicly accessible misconfiguration detected in code

ID: appsec/appsec_gcp_98
Severity: High
Tags: cortex-cloud, appsec

Ensure that Dataproc clusters are not anonymously or publicly accessible

## Response

Resource: google_dataproc_cluster_iam_member Field: member Resource: google_dataproc_cluster_iam_binding Field: members //Option 1 resource "google_dataproc_cluster_iam_member" "editor" { cluster = "your-dataproc-cluster" role = "roles/editor" - member = "allUsers" - member = "allAuthenticatedUsers" } //Option 2 resource "google_dataproc_cluster_iam_binding" "editor" { cluster = "your-dataproc-cluster" role = "roles/editor" members = [ - "allUsers", - "allAuthenticatedUsers" ] }
