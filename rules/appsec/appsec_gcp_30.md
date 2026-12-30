# GCP VM instance configured with default service account misconfiguration detected in code

ID: appsec/appsec_gcp_30
Severity: Low
Tags: cortex-cloud, appsec

The default Compute Engine service account has Editor role on the project, allowing read and write access to most Google Cloud Services. We recommend you configure your instance to not use the default Compute Engine service account. You should create a new service account and assign only the permissions needed by your instance. This helps defend against compromised VM privilege escalations and prevent an attacker from gaining access to all of your project. The default Compute Engine service account is named: [PROJECT_NUMBER]-compute@developer.gserviceaccount.com.

## Response

Resource: google_compute_instance Field: service_account Arguments: email = <email other than the default service_account's> resource "google_compute_instance" "default" { name = "test" machine_type = "n1-standard-1" zone = "us-central1-a" + service_account { scopes = ["userinfo-email", "compute-ro", "storage-ro"] - email = "[PROJECT_NUMBER]-compute@developer.gserviceaccount.com" + email = "example@email.com" } }
