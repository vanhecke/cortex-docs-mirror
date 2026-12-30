# GCP Vertex AI instances are not private misconfiguration detected in code

ID: appsec/appsec_gcp_89
Severity: High
Tags: cortex-cloud, appsec

Vertex AI Workbench is a data science service offered by GCP that leverages JupyterLab to explore and access data. Workbenches have public IPs assigned by default which can increase your attack surface and expose sensitive data. We recommend you only assign private IPs to Vertex AI Workbenches.

## Response

Resource: google_notebooks_instance Field: no_public_ip resource "google_notebooks_instance" "public_instance" { name = "my-notebook" location = "us-west1-a" machine_type = "e2-medium" vm_image { project = "deeplearning-platform-release" image_family = "tf-latest-cpu" - no_public_ip = false + no_public_ip = true } }
