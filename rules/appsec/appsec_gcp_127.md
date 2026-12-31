# GCP Vertex AI Workbench user-managed notebook has Integrity monitoring disabled misconfiguration det
RuleID: APPSEC_GCP_127
Sev: LOW
Cat: Compute
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 2e0650dd-63e5-4e5a-9fb9-1a4cca316fd6
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-gcp-127

## Impact

This rule identifies GCP Vertex AI Workbench user-managed notebooks that have Integrity monitoring disabled. Integrity Monitoring continuously monitors the boot integrity, kernel integrity, and persistent data integrity of the underlying VM of the shielded user-managed notebooks. It detects unauthorized modifications or tampering, enhancing security by verifying the trusted state of VM components throughout their lifecycle. It provides active alerting allowing administrators to respond to integrity failures and prevent compromised nodes from being deployed into the cluster. It is recommended to enable integrity monitoring for user-managed notebooks to detect and mitigate advanced threats like rootkits and bootkit malware.

## How to Fix

Ensure that integrity monitoring is enabled for your Shielded Vertex AI Notebook Instances by setting the enable_integrity_monitoring argument to true in your Terraform configuration. This setting helps improve the security posture of your Notebook Instances by ensuring that the integrity of the instance is monitored. resource "google_notebooks_instance" "example" { ... shielded_instance_config { - enable_integrity_monitoring = false } }
