# Exposed vulnerable VM provides a path to account takeover via code exec on admin function
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/exposed-vulnerable-vm-provides-a-path-to-account-takeover-via-code-exec-on-admin-function

## Description

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to account takeover by executing code on a serverless function that has an attached service account with administrative permissions.

## Remediation

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Remove the ability to execute code on the serverless function or reduce the attached service account's permissions.
