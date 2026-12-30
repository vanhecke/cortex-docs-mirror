# GCP Firewall rule allows all traffic on FTP port (21) misconfiguration detected in code

ID: appsec/appsec_gcp_75
Severity: Low
Tags: cortex-cloud, appsec

This policy identifies GCP Firewall rules which allow all inbound traffic on FTP port (21). Allowing access from arbitrary IP addresses to this port increases the attack surface of your network. It is recommended that the FTP port (21) should be allowed to specific IP addresses.

## Response

# pass resource "google_compute_firewall" "restricted" { name = "example" network = "google_compute_network.vpc.name" allow { protocol = "tcp" ports = ["21"] } source_ranges = ["172.1.2.3/32"] target_tags = ["ftp"] }
