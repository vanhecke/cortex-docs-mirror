# GCP Kubernetes cluster shielded GKE node with Secure Boot disabled misconfiguration detected in code

ID: appsec/appsec_gcp_68
Severity: Low
Tags: cortex-cloud, appsec

Enable Secure Boot for Shielded GKE Nodes to verify the digital signature of node boot components. An attacker may seek to alter boot components to persist malware or root kits during system initialization. Secure Boot helps ensure that the system only runs authentic software by verifying the digital signature of all boot components, and halting the boot process if signature verification fails.

## Response

Resource: google_container_cluster / google_container_node_pool Arguments: node_config.shielded_instance_config.enable_secure_boot resource "google_container_cluster" "success" { name = var.name ... node_config { workload_metadata_config { node_metadata = "GKE_METADATA_SERVER" } shielded_instance_config { - enable_secure_boot = false } }
