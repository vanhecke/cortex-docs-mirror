# GCP Kubernetes Engine Clusters have Legacy Authorization enabled misconfiguration detected in code

ID: appsec/appsec_gcp_7
Severity: Low
Tags: cortex-cloud, appsec

Kubernetes RBAC (Role-Based Access Control) can be used to grant permissions to resources at the cluster and namespace level. It allows defining roles with rules containing a set of permissions. RBAC has significant security advantages and is now stable in Kubernetes, superseding the benefits of legacy authorization with ABAC (Attribute-Based Access Control). We recommend you disable ABAC authorization and use RBAC in GKE instead.

## Response

resource "google_container_cluster" "primary" { name = "my-gke-cluster" location = "us-central1" remove_default_node_pool = true initial_node_count = 1 logging_service = "logging.googleapis.com/kubernetes" enable_legacy_abac = false }
