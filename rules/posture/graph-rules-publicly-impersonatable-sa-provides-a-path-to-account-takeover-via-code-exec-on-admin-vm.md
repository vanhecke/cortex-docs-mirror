# Publicly impersonatable SA provides a path to account takeover via code exec on admin VM

ID: posture/graph-rules-publicly-impersonatable-sa-provides-a-path-to-account-takeover-via-code-exec-on-admin-vm
Severity: Critical
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A service account that can be impersonated by everyone provides a path to account takeover by executing code on a VM that has an attached service account with administrative permissions.

## Response

Restrict who can impersonate the service account. Remove the ability to execute code on the virtual machine (VM) or reduce the attached service account's permissions.
