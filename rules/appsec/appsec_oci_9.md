# OCI Object Storage Bucket is not encrypted with a Customer Managed Key (CMK) misconfiguration detect
RuleID: APPSEC_OCI_9
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-oci-9

## Impact

This rule identifies the OCI Object Storage buckets that are not encrypted with a Customer Managed Key (CMK). It is recommended that Object Storage buckets should be encrypted with a Customer Managed Key (CMK), using Customer Managed Key (CMK), provides an additional level of security on your data by allowing you to manage your own encryption key lifecycle management for the bucket.

## How to Fix

Resource: oci_objectstorage_bucket Arguments: kms_key_id resource "oci_objectstorage_bucket" "pass" { ... kms_key_id = var.oci_kms_key.id ... }
