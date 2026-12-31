# Exposed vulnerable VM provides a path to account takeover via impersonation of admin SA
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-vm-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa

## Description

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to account takeover by impersonating a service account that has administrative permissions.

## Remediation

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Remove the ability to impersonate the privileged service account or reduce the service account's permissions.
