# GCP Cloud storage does not have versioning enabled misconfiguration detected in code

ID: appsec/appsec_gcp_78
Severity: Low
Tags: cortex-cloud, appsec

Ensure Cloud storage has versioning enabled

## Response

resource "google_storage_bucket" "pass" { name = "foo" location = "EU" versioning = { enabled = true }= }
