# Third-Party SA provides a path to data destruction in storage bucket

ID: posture/graph-rules-third-party-sa-provides-a-path-to-data-destruction-in-storage-bucket
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by a third-party vendor provides a path to data destruction in a storage bucket.

## Response

Restrict the vendor's ability to impersonate the service account. Tighten the permissions on the storage bucket and apply least-privilege.
