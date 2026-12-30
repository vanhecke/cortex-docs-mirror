# OCI Compute Instance has Legacy MetaData service endpoint enabled misconfiguration detected in code

ID: appsec/appsec_oci_5
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies the OCI Compute Instances that are configured with Legacy MetaData service (IMDSv1) endpoints enabled. It is recommended that Compute Instances should be configured with legacy v1 endpoints (Instance Metadata Service v1) being disabled, and use Instance Metadata Service v2 instead following security best practices.

## Response

Resource: oci_core_instance Arguments: instance_options.are_legacy_imds_endpoints_disabled resource "oci_core_instance" "pass" { ... instance_options { are_legacy_imds_endpoints_disabled = true } ... }
