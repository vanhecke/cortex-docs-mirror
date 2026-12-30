# OCI Object Storage Bucket has object Versioning disabled misconfiguration detected in code

ID: appsec/appsec_oci_8
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the OCI Object Storage buckets that are not configured with a Object Versioning. It is recommended that Object Storage buckets should be configured with Object Versioning to minimize data loss because of inadvertent deletes by an authorized user or malicious deletes.

## Response

Resource: oci_objectstorage_bucket Arguments: versioning resource "oci_objectstorage_bucket" "pass" { ... versioning = "Enabled" }
