# GCP VPC Network subnets have Private Google access disabled misconfiguration detected in code
RuleID: APPSEC_GCP_74
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform
Prov: GCP
MappedRule: 899e01c6-9092-44a8-ae43-1f8a891b01b6
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-74

## Impact

Enabling private IP Google access for your Google Cloud Platform (GCP) subnet can help improve the security and performance of your network. Private IP Google access allows resources in your subnet to access Google APIs and services over a private IP connection, rather than a public connection.

## How to Fix

resource "google_compute_subnetwork" "pass" { name = "example" ip_cidr_range = "10.0.0.0/16" network = "google_compute_network.vpc.self_link" log_config { aggregation_interval = "INTERVAL_10_MIN" flow_sampling = 0.5 metadata = "INCLUDE_ALL_METADATA" } + private_ip_google_access = true }
