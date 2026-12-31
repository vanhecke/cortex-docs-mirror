# Exposed vulnerable K8s workload provides a path to data exfiltration from datastore
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-k8s-workload-provides-a-path-to-data-exfiltration-from-datastore

## Description

An internet-exposed Kubernetes workload, with an exploitable RCE vulnerability and a privileged container, provides a path to break out to its node VM and exfiltrate data from a datastore using the node VM's service account.

## Remediation

Patch the RCE vulnerability on the workload and remove privileged container settings. If possible, restrict internet access. Apply least-privilege to the node VM's service account and tighten the permissions on the datastore.
