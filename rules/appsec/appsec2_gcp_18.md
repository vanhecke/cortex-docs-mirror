# Google Cloud Platform network is not ensured to define a firewall misconfiguration detected in code

ID: appsec/appsec2_gcp_18
Severity: Medium
Tags: cortex-cloud, appsec

This rule is verifying that a Google Cloud Platform (GCP) network has a defined firewall and is not using the default firewall settings. By using the default firewall settings, a network may expose vulnerabilities or unnecessary access points, thereby increasing the risk of unauthorized access and potential data breaches. Therefore, it is essential to define a custom firewall rule that aligns with the specific security needs of the network.

## Response

Resource: google_compute_network, google_compute_firewall To fix this issue, you need to create a new firewall in the GCP network and make sure it does not use the default firewall. You can do this by defining it in your Terraform scripts. resource "google_compute_firewall" "default" { name = "test-firewall" network = google_compute_network.default.self_link allow { protocol = "icmp" } allow { protocol = "tcp" ports = ["80", "443"] } }
