# GCP BigQuery Tables are anonymously or publicly accessible misconfiguration detected in code

ID: appsec/appsec_gcp_100
Severity: High
Tags: cortex-cloud, appsec

Ensure that BigQuery Tables are not anonymously or publicly accessible

## Response

Resource: google_bigquery_table_iam_member Field: member Resource: google_bigquery_table_iam_binding Field: members //Option 1 resource "google_bigquery_table_iam_member" "member" { dataset_id = google_bigquery_table.default.dataset_id table_id = google_bigquery_table.default.table_id role = "roles/bigquery.dataOwner" - member = "allUsers" - member = "allAuthenticatedUsers" } //Option 2 resource "google_bigquery_table_iam_binding" "binding" { dataset_id = google_bigquery_table.default.dataset_id table_id = google_bigquery_table.default.table_id role = "roles/bigquery.dataOwner" members = [ - "allUsers", - "allAuthenticatedUsers" ] }
