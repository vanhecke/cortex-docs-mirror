# GCP Kubernetes engine clusters have client certificate disabled misconfiguration detected in code
RuleID: APPSEC_GCP_13
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-gcp-13

## Impact

Kubernetes uses client certificates, bearer tokens, an authenticating proxy, HTTP basic auth or OAuth app to authenticate API requests through authentication plugins. As HTTP requests are made to the API server, plugins attempt to associate the following attributes with the request. We recommend you ensure Kubernetes engine clusters are authenticated using OAuth method and not using client certificates as before after service latest upgrade.

## How to Fix

{ "resource "google_container_cluster" "primary" { name = "marcellus-wallace" location = "us-central1-a" initial_node_count = 3 master_auth { client_certificate_config { issue_client_certificate = false } } node_config { # Google recommends custom service accounts that have cloud-platform scope and permissions granted via IAM Roles. service_account = google_service_account.default.email oauth_scopes = [ "https://www.googleapis.com/auth/cloud-platform" ] labels = { foo = "bar" } tags = ["foo", "bar"] } timeouts { create = "30m" update = "40m" } } ", }
