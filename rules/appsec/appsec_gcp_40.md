# GCP VM instance with the external IP address misconfiguration detected in code
RuleID: APPSEC_GCP_40
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: bfd3c912-521f-4280-ab5c-4a49d67f3df7
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-40

## Impact

To reduce your attack surface Compute instances should not have public IP addresses. To minimize the instance's exposure to the internet configure instances behind load balancers. We recommend you ensure compute instances are not configured to have external IP addresses.

## How to Fix

Resource: google_compute_instance Field: access_config resource "google_compute_instance" "example" { name = "test" machine_type = "n1-standard-1" zone = "us-central1-a" boot_disk {} - access_config { ... } }
