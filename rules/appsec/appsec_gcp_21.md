# GCP Kubernetes Engine Clusters without any label information misconfiguration detected in code

ID: appsec/appsec_gcp_21
Severity: Low
Tags: cortex-cloud, appsec

Labels are key, value pairs that are attached to objects intended to be used to specify identifying attributes of objects that are meaningful and relevant to users, but do not directly imply semantics to the core system. Labels can be used to organize and select subsets of objects. Labels can be attached to objects at creation time and subsequently added and modified at any time. Each object can have a set of key/value labels defined. Each Key must be unique for a given object. Labels enable users to map their own organizational structures onto system objects in a loosely coupled fashion, without requiring clients to store these mappings. We recommend you configure GKE clusters with labels.

## Response

Resource: google_container_cluster Arguments: resource_labels Ensure your google_container_cluster has at least one resource_labels value. resource "google_container_cluster" "example" { ... + resource_labels = { + environment = "production" + team = "backend" + } ... }
