# GKE control plane is public misconfiguration detected in code
RuleID: APPSEC_GCP_18
Sev: LOW
Cat: Kubernetes
Subcat: Management Services Exposure
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-18

## Impact

The GKE cluster control plane and nodes have internet routable addresses that can be accessed from any IP address by default. Direct internet access to nodes can be disabled by specifying the Gcloud tool option enable-private-nodes at cluster creation. We recommend you disable direct internet access to nodes at cluster creation and ensure clusters use master authorized networks and private nodes to reach the control plane by whitelisted CIDRs, nodes within the cluster VPC and Google management jobs. We also recommend you limit the exposure of the cluster control plane and nodes to the internet. These settings can only be set at cluster creation time and help ensure sensitive controllers are not exposed to external access.

## How to Fix

resource "google_container_cluster" "primary" { name = "marcellus-wallace" location = "us-central1-a" initial_node_count = 3 private_cluster_config { enable_private_nodes = true } }
