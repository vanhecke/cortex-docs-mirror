# Exposed vulnerable VM provides a path to account takeover via code exec on admin function

ID: posture/graph-rules-exposed-vulnerable-vm-provides-a-path-to-account-takeover-via-code-exec-on-admin-function
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to account takeover by executing code on a serverless function that has an attached service account with administrative permissions.

## Response

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Remove the ability to execute code on the serverless function or reduce the attached service account's permissions.
