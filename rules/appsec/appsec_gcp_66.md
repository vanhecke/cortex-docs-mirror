# GCP Kubernetes Engine Clusters have binary authorization disabled misconfiguration detected in code

ID: appsec/appsec_gcp_66
Severity: Low
Tags: cortex-cloud, appsec

Binary Authorization helps to protect supply-chain security by only allowing images with verifiable cryptographically signed metadata into the cluster. Binary Authorization provides software supply-chain security for images that you deploy to GKE from Google Container Registry (GCR) or another container image registry. Binary Authorization requires images to be signed by trusted authorities during the development process. These signatures are then validated at deployment time. By enforcing validation, you can gain tighter control over your container environment by ensuring only verified images are integrated into the build-and-release process.

## Response

Resource: google_container_cluster Arguments: enable_binary_authorization resource "google_container_cluster" "success" { name = var.name location = var.location initial_node_count = 1 project = data.google_project.project.name + enable_binary_authorization = true ", }
