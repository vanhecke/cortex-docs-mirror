# Exposed vulnerable VM provides a path to data exfiltration from database
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-vm-provides-a-path-to-data-exfiltration-from-database

## Description

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to data exfiltration from a database.

## Remediation

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Tighten the permissions on the database and apply least-privilege.
