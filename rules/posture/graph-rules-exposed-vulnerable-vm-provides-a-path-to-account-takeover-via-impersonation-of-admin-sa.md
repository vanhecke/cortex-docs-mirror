# Exposed vulnerable VM provides a path to account takeover via impersonation of admin SA

ID: posture/graph-rules-exposed-vulnerable-vm-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to account takeover by impersonating a service account that has administrative permissions.

## Response

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Remove the ability to impersonate the privileged service account or reduce the service account's permissions.
