# Publicly impersonatable SA provides a path to account takeover via impersonation of admin SA

ID: posture/graph-rules-publicly-impersonatable-sa-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa
Severity: Critical
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by everyone provides a path to account takeover by impersonating a service account that has administrative permissions.

## Response

Restrict who can impersonate the service account. Remove the ability to impersonate the privileged service account or reduce the service account's permissions.
