# GCP VM instance with the external IP address misconfiguration detected in code

ID: appsec/appsec_gcp_40
Severity: Low
Tags: cortex-cloud, appsec

To reduce your attack surface Compute instances should not have public IP addresses. To minimize the instance's exposure to the internet configure instances behind load balancers. We recommend you ensure compute instances are not configured to have external IP addresses.

## Response

Resource: google_compute_instance Field: access_config resource "google_compute_instance" "example" { name = "test" machine_type = "n1-standard-1" zone = "us-central1-a" boot_disk {} - access_config { ... } }
