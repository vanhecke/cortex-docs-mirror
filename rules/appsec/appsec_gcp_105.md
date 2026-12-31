# GCP DataFusion does not have stack driver monitoring enabled misconfiguration detected in code
RuleID: APPSEC_GCP_105
Sev: LOW
Cat: Monitoring
Subcat: Performance Monitoring
FW: Terraform
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-gcp-105

## Impact

Ensure Datafusion has stack driver monitoring enabled

## How to Fix

resource "google_data_fusion_instance" "pass" { project = "examplea" provider = google-beta name = "my-instance" description = "My Data Fusion instance" region = "us-central1" type = "BASIC" enable_stackdriver_logging = true enable_stackdriver_monitoring = true labels = { example_key = "example_value" } //private_instance = false network_config { network = "default" ip_allocation = "10.89.48.0/22" } version = "6.3.0" dataproc_service_account = data.google_app_engine_default_service_account.default.email }
