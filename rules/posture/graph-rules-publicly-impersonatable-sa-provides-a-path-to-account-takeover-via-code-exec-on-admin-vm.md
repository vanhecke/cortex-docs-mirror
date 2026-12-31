# Publicly impersonatable SA provides a path to account takeover via code exec on admin VM
Sev: Critical
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/publicly-impersonatable-sa-provides-a-path-to-account-takeover-via-code-exec-on-admin-vm

## Description

A service account that can be impersonated by everyone provides a path to account takeover by executing code on a VM that has an attached service account with administrative permissions.

## Remediation

Restrict who can impersonate the service account. Remove the ability to execute code on the virtual machine (VM) or reduce the attached service account's permissions.
