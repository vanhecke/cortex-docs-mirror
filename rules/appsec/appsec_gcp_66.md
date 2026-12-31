# GCP Kubernetes Engine Clusters have binary authorization disabled misconfiguration detected in code
RuleID: APPSEC_GCP_66
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 7073068c-5abc-454a-b176-2ef92f09dff0
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-gcp-66

## Impact

Binary Authorization helps to protect supply-chain security by only allowing images with verifiable cryptographically signed metadata into the cluster. Binary Authorization provides software supply-chain security for images that you deploy to GKE from Google Container Registry (GCR) or another container image registry. Binary Authorization requires images to be signed by trusted authorities during the development process. These signatures are then validated at deployment time. By enforcing validation, you can gain tighter control over your container environment by ensuring only verified images are integrated into the build-and-release process.

## How to Fix

Resource: google_container_cluster Arguments: enable_binary_authorization resource "google_container_cluster" "success" { name = var.name location = var.location initial_node_count = 1 project = data.google_project.project.name + enable_binary_authorization = true ", }
