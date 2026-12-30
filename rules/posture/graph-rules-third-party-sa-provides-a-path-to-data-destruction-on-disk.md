# Third-Party SA provides a path to data destruction on disk

ID: posture/graph-rules-third-party-sa-provides-a-path-to-data-destruction-on-disk
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by a third-party vendor provides a path to data destruction on a disk volume.

## Response

Restrict the vendor's ability to impersonate the service account. Tighten the permissions on the disk volume and apply least-privilege.
