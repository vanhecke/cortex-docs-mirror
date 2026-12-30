# Exposed vulnerable K8s workload provides a path to account takeover via impersonation of admin SA

ID: posture/graph-rules-exposed-vulnerable-k8s-workload-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An internet-exposed Kubernetes workload, with an exploitable RCE vulnerability and a privileged container, provides a path to account takeover by breaking out to its node VM and impersonating a service account that has administrative permissions.

## Response

Patch the RCE vulnerability on the workload and remove privileged container settings. If possible, restrict internet access. Remove the node VM service account's ability to impersonate the privileged service account or reduce its permissions.
