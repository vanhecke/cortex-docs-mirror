# GCP Firewall rule allows all traffic on FTP port (21) misconfiguration detected in code
RuleID: APPSEC_GCP_75
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: Terraform
Prov: GCP
MappedRule: fab6a8ee-dc82-49f0-8c2c-a2a5c7666539
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-75

## Impact

This policy identifies GCP Firewall rules which allow all inbound traffic on FTP port (21). Allowing access from arbitrary IP addresses to this port increases the attack surface of your network. It is recommended that the FTP port (21) should be allowed to specific IP addresses.

## How to Fix

# pass resource "google_compute_firewall" "restricted" { name = "example" network = "google_compute_network.vpc.name" allow { protocol = "tcp" ports = ["21"] } source_ranges = ["172.1.2.3/32"] target_tags = ["ftp"] }
