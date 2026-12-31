# Exposed vulnerable K8s workload provides a path to account takeover via impersonation of admin SA
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-k8s-workload-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa

## Description

An internet-exposed Kubernetes workload, with an exploitable RCE vulnerability and a privileged container, provides a path to account takeover by breaking out to its node VM and impersonating a service account that has administrative permissions.

## Remediation

Patch the RCE vulnerability on the workload and remove privileged container settings. If possible, restrict internet access. Remove the node VM service account's ability to impersonate the privileged service account or reduce its permissions.
