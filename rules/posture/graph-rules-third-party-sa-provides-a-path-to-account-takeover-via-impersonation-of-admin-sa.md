# Third-Party SA provides a path to account takeover via impersonation of admin SA

ID: posture/graph-rules-third-party-sa-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by a third-party vendor provides a path to account takeover by impersonating a service account that has administrative permissions.

## Response

Restrict the vendor's ability to impersonate the service account. Remove the ability to impersonate the privileged service account or reduce the service account's permissions.
