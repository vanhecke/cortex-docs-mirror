# OCI Block Storage Block Volume does not have backup enabled misconfiguration detected in code
RuleID: APPSEC_OCI_2
Sev: LOW
Cat: Storage
Subcat: Backups
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-oci-2

## Impact

This rule identifies the OCI Block Storage Volumes that are do not have backup enabled. It is recommended to have block volume backup policies on each block volume that the block volume can be restored during data loss events.

## How to Fix

Resource: oci_core_volum Arguments: backup_policy_id resource "oci_core_volume" "example" { ... + backup_policy_id = data.oci_core_volume_backup_policies.test_volume_backup_policies .... }
