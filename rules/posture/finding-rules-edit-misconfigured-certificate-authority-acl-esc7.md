# Edit misconfigured Certificate Authority ACL (ESC7)

ID: posture/finding-rules-edit-misconfigured-certificate-authority-acl-esc7
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Edit misconfigured Certificate Authority ACL (ESC7) to ensure that only authorized users and groups have the necessary permissions to manage or modify certificate authorities, preventing unauthorized changes or misuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Identify the misconfigured ACL entry (for example - “Manage CA” permission granted to the “authenticated users” built-in group) and remove any unnecessary permissions granting built-in groups “Mange CA” or/and “Manage certificates” permissions.
