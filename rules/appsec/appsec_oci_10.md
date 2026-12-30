# OCI Object Storage bucket is publicly accessible misconfiguration detected in code

ID: appsec/appsec_oci_10
Severity: High
Tags: cortex-cloud, appsec

This rule identifies the OCI Object Storage buckets that are publicly accessible. Monitoring and alerting on publicly accessible buckets will help in identifying changes to the security posture and thus reduces risk for sensitive data being leaked. It is recommended that no bucket be publicly accessible.

## Response

Resource: oci_objectstorage_bucket Arguments: access_type resource "oci_objectstorage_bucket" "pass2" { ... access_type = "NoPublicAccess" ... }
