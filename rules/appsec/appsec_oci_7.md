# OCI Object Storage bucket does not emit object events misconfiguration detected in code

ID: appsec/appsec_oci_7
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the OCI Object Storage buckets that are disabled with object events emission. Monitoring and alerting on object events of bucket objects will help in identifying changes bucket objects. It is recommended that buckets should be enabled to emit object events.

## Response

Resource: oci_objectstorage_bucket Arguments: agent_config.is_monitoring_disabled resource "oci_objectstorage_bucket" "pass" { ... object_events_enabled = true ... }
