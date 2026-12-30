# Third-Party SA provides a path to data destruction in database

ID: posture/graph-rules-third-party-sa-provides-a-path-to-data-destruction-in-database
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by a third-party vendor provides a path to data destruction in a database.

## Response

Restrict the vendor's ability to impersonate the service account. Tighten the permissions on the database and apply least-privilege.
