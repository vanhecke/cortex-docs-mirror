# GCP Firewall with Inbound rule overly permissive to All Traffic misconfiguration detected in code
RuleID: APPSEC2_GCP_12
Sev: LOW
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform
Prov: GCP
MappedRule: 33142dd4-733b-44d1-8320-8ccacf39adf9
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-gcp-12

## Impact

This rule identifies GCP Firewall rules which allows inbound traffic on all protocols from public internet. Doing so, may allow a bad actor to brute force their way into the system and potentially get access to the entire network.

## How to Fix

# pass resource "google_compute_firewall" "compute-firewall-ok-1" { name = "compute-firewall-ok-1" network = google_compute_network.example.name deny { protocol = "all" } source_ranges = ["0.0.0.0/0"] disabled = false }
