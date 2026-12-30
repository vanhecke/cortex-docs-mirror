# GCP Kubernetes cluster intra-node visibility disabled misconfiguration detected in code

ID: appsec/appsec_gcp_61
Severity: Low
Tags: cortex-cloud, appsec

Enable VPC Flow Logs and Intranode Visibility to see pod-level traffic, even for traffic within a worker node. With this feature, you can use VPC Flow Logs or other VPC features for intranode traffic.

## Response

Resource: google_container_cluster Arguments: enable_intranode_visibility resource "google_container_cluster" "example" { name = var.name location = var.location project = data.google_project.project.name + enable_intranode_visibility = true ", }
