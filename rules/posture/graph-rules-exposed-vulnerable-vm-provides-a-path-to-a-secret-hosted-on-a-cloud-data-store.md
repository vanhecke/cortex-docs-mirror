# Exposed vulnerable VM provides a path to a secret hosted on a cloud data store
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-vm-provides-a-path-to-a-secret-hosted-on-a-cloud-data-store

## Description

A developer secret is stored in plain text on a cloud data store that an internet-exposed VM with an exploitable RCE vulnerability can access. The secret is exposed to anyone who exploits the VM.

## Remediation

Remove the secret from the data store and rotate it, since it should be treated as compromised. Store secrets in a secrets manager instead of in plain text. Then patch the RCE vulnerability on the VM and restrict its internet access if possible, and tighten the permissions on the data store applying least-privilege.
