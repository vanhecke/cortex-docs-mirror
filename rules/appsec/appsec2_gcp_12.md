# GCP Firewall with Inbound rule overly permissive to All Traffic misconfiguration detected in code

ID: appsec/appsec2_gcp_12
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies GCP Firewall rules which allows inbound traffic on all protocols from public internet. Doing so, may allow a bad actor to brute force their way into the system and potentially get access to the entire network.

## Response

# pass resource "google_compute_firewall" "compute-firewall-ok-1" { name = "compute-firewall-ok-1" network = google_compute_network.example.name deny { protocol = "all" } source_ranges = ["0.0.0.0/0"] disabled = false }
