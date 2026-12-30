# Exposed vulnerable K8s workload provides a path to account takeover via code exec on admin compute

ID: posture/graph-rules-exposed-vulnerable-k8s-workload-provides-a-path-to-account-takeover-via-code-exec-on-admin-compute
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An internet-exposed Kubernetes workload, with an exploitable RCE vulnerability and a privileged container, provides a path to account takeover by breaking out to its node VM and executing code on a VM or serverless function that has an attached service account with administrative permissions.

## Response

Patch the RCE vulnerability on the workload and remove privileged container settings. If possible, restrict internet access. Remove the node VM service account's ability to execute code on the compute resource or reduce the attached service account's permissions.
