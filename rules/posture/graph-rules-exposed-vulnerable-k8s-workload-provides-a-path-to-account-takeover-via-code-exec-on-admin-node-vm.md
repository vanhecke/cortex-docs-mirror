# Exposed vulnerable K8s workload provides a path to account takeover via code exec on admin node VM
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-k8s-workload-provides-a-path-to-account-takeover-via-code-exec-on-admin-node-vm

## Description

An internet-exposed Kubernetes workload, with an exploitable RCE vulnerability and a privileged container, provides a path to account takeover by breaking out to its node VM, which has an attached service account with administrative permissions.

## Remediation

Patch the RCE vulnerability on the workload and remove privileged container settings. If possible, restrict internet access. Reduce the permissions of the service account attached to the node VM.
