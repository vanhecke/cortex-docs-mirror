# GCP GCR Container Vulnerability Scanning is disabled misconfiguration detected in code
RuleID: APPSEC2_GCP_11
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: GCP
MappedRule: 71151e4f-b104-43c7-84e1-008d0811d61d
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec2-gcp-11

## Impact

This rule identifies GCP accounts where GCR Container Vulnerability Scanning is not enabled. GCR Container Analysis and other third party products allow images stored in GCR to be scanned for known vulnerabilities. Vulnerabilities in software packages can be exploited by hackers or malicious users to obtain unauthorized access to local cloud resources. It is recommended to enable vulnerability scanning for images stored in Google Container Registry.

## How to Fix

Terraform { "resource "google_project_services" "pass_1" { project = "your-project-id" services = ["iam.googleapis.com", "cloudresourcemanager.googleapis.com", "containerscanning.googleapis.com"] } ", }
