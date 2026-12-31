# OCI Compute Instance has monitoring disabled misconfiguration detected in code
RuleID: APPSEC_OCI_6
Sev: LOW
Cat: Monitoring
Subcat: Performance Monitoring
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-oci-6

## Impact

This rule identifies the OCI Compute Instances that are configured with Monitoring disabled. It is recommended that Compute Instances should be configured with monitoring is enabled following security best practices.

## How to Fix

Resource: oci_core_instance Arguments: agent_config.is_monitoring_disabled resource "oci_core_instance" "pass" { ... agent_config { ... is_monitoring_disabled = false .... }
