# OCI Block Storage Block Volumes are not encrypted with a Customer Managed Key (CMK) misconfiguration
RuleID: APPSEC_OCI_3
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-oci-3

## Impact

This rule identifies the OCI Block Storage Volumes that are not encrypted with a Customer Managed Key (CMK). It is recommended that Block Storage Volumes should be encrypted with a Customer Managed Key (CMK), using Customer Managed Key (CMK), provides an additional level of security on your data by allowing you to manage your own encryption key lifecycle management for the Block Storage Volume.

## How to Fix

Resource: oci_core_volum Arguments: kms_key_id resource "oci_core_volume" "pass" { ... + kms_key_id = oci_kms_key.test_key.id ... }
