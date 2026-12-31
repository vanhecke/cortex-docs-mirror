# GCP Kubernetes Engine private cluster has private endpoint disabled misconfiguration detected in cod
RuleID: APPSEC_GCP_25
Sev: MEDIUM
Cat: Kubernetes
Subcat: Management Services Exposure
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: f698d4a8-6ee8-40b4-9cf1-211901b00ca3
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-gcp-25

## Impact

Private clusters enable isolation of nodes from any inbound and outbound connectivity to the public internet. This is achieved as the nodes have internal RFC 1918 IP addresses only. In private clusters, the cluster master has private and public endpoints. You can configure which endpoint should be enabled or disabled to control access to the public internet. We recommend you enable private cluster when creating Kubernetes clusters. By creating a private cluster, the nodes will have a reserved set of IP addresses, ensuring their workloads are isolated from the public internet.

## How to Fix

Add Block: private_cluster_config with attribute enable_private_nodes set to true. resource "google_container_cluster" "cluster" { ... + private_cluster_config { + enable_private_nodes=true + } ... }
