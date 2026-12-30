# Publicly impersonatable SA provides a path to data destruction in database

ID: posture/graph-rules-publicly-impersonatable-sa-provides-a-path-to-data-destruction-in-database
Severity: Critical
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by everyone provides a path to data destruction in a database.

## Response

Restrict who can impersonate the service account. Tighten the permissions on the database and apply least-privilege.
