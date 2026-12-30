# OCI Block Storage Block Volumes are not encrypted with a Customer Managed Key (CMK) misconfiguration

ID: appsec/appsec_oci_3
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the OCI Block Storage Volumes that are not encrypted with a Customer Managed Key (CMK). It is recommended that Block Storage Volumes should be encrypted with a Customer Managed Key (CMK), using Customer Managed Key (CMK), provides an additional level of security on your data by allowing you to manage your own encryption key lifecycle management for the Block Storage Volume.

## Response

Resource: oci_core_volum Arguments: kms_key_id resource "oci_core_volume" "pass" { ... + kms_key_id = oci_kms_key.test_key.id ... }
