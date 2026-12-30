# GCP Kubernetes cluster shielded GKE node with integrity monitoring disabled misconfiguration detecte

ID: appsec/appsec_gcp_72
Severity: Low
Tags: cortex-cloud, appsec

Enable Integrity Monitoring for Shielded GKE Nodes to be notified of inconsistencies during the node boot sequence. Integrity Monitoring provides active alerting for Shielded GKE nodes which allows administrators to respond to integrity failures and prevent compromised nodes from being deployed into the cluster.

## Response

Resource: google_container_cluster / google_container_node_pool Arguments: node_config.shielded_instance_config.enable_integrity_monitoring resource "google_container_cluster" "fail" { name = var.name location = var.location initial_node_count = 1 project = data.google_project.project.name node_config { shielded_instance_config { - enable_integrity_monitoring = false } }
