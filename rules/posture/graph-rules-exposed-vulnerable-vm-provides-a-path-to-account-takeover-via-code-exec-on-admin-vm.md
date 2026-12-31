# Exposed vulnerable VM provides a path to account takeover via code exec on admin VM
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-vm-provides-a-path-to-account-takeover-via-code-exec-on-admin-vm

## Description

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to account takeover by executing code on a VM that has an attached service account with administrative permissions.

## Remediation

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Remove the ability to execute code on the virtual machine (VM) or reduce the attached service account's permissions.
