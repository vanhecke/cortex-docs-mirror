# OCI Compute Instance has monitoring disabled misconfiguration detected in code

ID: appsec/appsec_oci_6
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the OCI Compute Instances that are configured with Monitoring disabled. It is recommended that Compute Instances should be configured with monitoring is enabled following security best practices.

## Response

Resource: oci_core_instance Arguments: agent_config.is_monitoring_disabled resource "oci_core_instance" "pass" { ... agent_config { ... is_monitoring_disabled = false .... }
