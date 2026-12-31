# The GKE metadata server is disabled misconfiguration detected in code
RuleID: APPSEC_GCP_69
Sev: LOW
Cat: Kubernetes
Subcat: Management Services Exposure
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-gcp-69

## Impact

Running the GKE Metadata Server prevents workloads from accessing sensitive instance metadata and facilitates Workload Identity. Every node stores its metadata on a metadata server. Some of this metadata, such as kubelet credentials and the VM instance identity token, is sensitive and should not be exposed to a Kubernetes workload. Enabling the GKE Metadata server prevents pods (that are not running on the host network) from accessing this metadata and facilitates Workload Identity. When unspecified, the default setting allows running pods to have full access to the node's underlying metadata server.

## How to Fix

Resource: google_container_cluster / google_container_node_pool Arguments: node_config.workload_metadata_config.node_metadata resource "google_container_cluster" "example" { name = var.name location = var.location initial_node_count = 1 project = data.google_project.project.name + node_config { + workload_metadata_config { + node_metadata = "GKE_METADATA_SERVER" + } + } } ", }
