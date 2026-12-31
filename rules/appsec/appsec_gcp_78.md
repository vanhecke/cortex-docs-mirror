# GCP Cloud storage does not have versioning enabled misconfiguration detected in code
RuleID: APPSEC_GCP_78
Sev: LOW
Cat: Storage
Subcat: Versioning
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-gcp-78

## Impact

Ensure Cloud storage has versioning enabled

## How to Fix

resource "google_storage_bucket" "pass" { name = "foo" location = "EU" versioning = { enabled = true }= }
