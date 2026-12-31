# GCP Kubernetes cluster intra-node visibility disabled misconfiguration detected in code
RuleID: APPSEC_GCP_61
Sev: LOW
Cat: Kubernetes
Subcat: Network Policies
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 21c101a0-ef0f-46b6-901e-7284abc6258a
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-gcp-61

## Impact

Enable VPC Flow Logs and Intranode Visibility to see pod-level traffic, even for traffic within a worker node. With this feature, you can use VPC Flow Logs or other VPC features for intranode traffic.

## How to Fix

Resource: google_container_cluster Arguments: enable_intranode_visibility resource "google_container_cluster" "example" { name = var.name location = var.location project = data.google_project.project.name + enable_intranode_visibility = true ", }
