# OCI Object Storage Bucket has object Versioning disabled misconfiguration detected in code
RuleID: APPSEC_OCI_8
Sev: LOW
Cat: Storage
Subcat: Versioning
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-oci-8

## Impact

This rule identifies the OCI Object Storage buckets that are not configured with a Object Versioning. It is recommended that Object Storage buckets should be configured with Object Versioning to minimize data loss because of inadvertent deletes by an authorized user or malicious deletes.

## How to Fix

Resource: oci_objectstorage_bucket Arguments: versioning resource "oci_objectstorage_bucket" "pass" { ... versioning = "Enabled" }
