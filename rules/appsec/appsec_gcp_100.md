# GCP BigQuery Tables are anonymously or publicly accessible misconfiguration detected in code
RuleID: APPSEC_GCP_100
Sev: HIGH
Cat: Public Exposure
Subcat: Storage Buckets
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-100

## Impact

Ensure that BigQuery Tables are not anonymously or publicly accessible

## How to Fix

Resource: google_bigquery_table_iam_member Field: member Resource: google_bigquery_table_iam_binding Field: members //Option 1 resource "google_bigquery_table_iam_member" "member" { dataset_id = google_bigquery_table.default.dataset_id table_id = google_bigquery_table.default.table_id role = "roles/bigquery.dataOwner" - member = "allUsers" - member = "allAuthenticatedUsers" } //Option 2 resource "google_bigquery_table_iam_binding" "binding" { dataset_id = google_bigquery_table.default.dataset_id table_id = google_bigquery_table.default.table_id role = "roles/bigquery.dataOwner" members = [ - "allUsers", - "allAuthenticatedUsers" ] }
