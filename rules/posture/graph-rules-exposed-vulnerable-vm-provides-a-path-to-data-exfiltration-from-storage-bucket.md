# Exposed vulnerable VM provides a path to data exfiltration from storage bucket

ID: posture/graph-rules-exposed-vulnerable-vm-provides-a-path-to-data-exfiltration-from-storage-bucket
Severity: High
Type: Graph
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An internet-exposed VM, with an exploitable RCE vulnerability, provides a path to data exfiltration from a storage bucket.

## Response

Patch the RCE vulnerability on the VM. If possible, restrict internet access. Tighten the permissions on the storage bucket and apply least-privilege.
