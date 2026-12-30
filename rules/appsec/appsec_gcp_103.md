# GCP Dataproc Clusters have public IPs misconfiguration detected in code

ID: appsec/appsec_gcp_103
Severity: High
Tags: cortex-cloud, appsec

Ensure Dataproc Clusters do not have public IPs

## Response

Resource: google_dataproc_cluster Field: internal_ip_only resource "google_dataproc_cluster" "accelerated_cluster" { name = "my-cluster-with-gpu" region = "us-central1" cluster_config { gce_cluster_config { zone = "us-central1-a" - internal_ip_only = false + internal_ip_only = true } master_config { accelerators { accelerator_type = "nvidia-tesla-k80" accelerator_count = "1" } } } }
