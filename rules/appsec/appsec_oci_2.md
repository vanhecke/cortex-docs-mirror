# OCI Block Storage Block Volume does not have backup enabled misconfiguration detected in code

ID: appsec/appsec_oci_2
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the OCI Block Storage Volumes that are do not have backup enabled. It is recommended to have block volume backup policies on each block volume that the block volume can be restored during data loss events.

## Response

Resource: oci_core_volum Arguments: backup_policy_id resource "oci_core_volume" "example" { ... + backup_policy_id = data.oci_core_volume_backup_policies.test_volume_backup_policies .... }
