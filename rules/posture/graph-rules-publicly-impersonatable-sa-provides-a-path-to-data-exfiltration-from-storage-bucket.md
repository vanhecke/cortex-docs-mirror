# Publicly impersonatable SA provides a path to data exfiltration from storage bucket

ID: posture/graph-rules-publicly-impersonatable-sa-provides-a-path-to-data-exfiltration-from-storage-bucket
Severity: Critical
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by everyone provides a path to data exfiltration from a storage bucket.

## Response

Restrict who can impersonate the service account. Tighten the permissions on the storage bucket and apply least-privilege.
