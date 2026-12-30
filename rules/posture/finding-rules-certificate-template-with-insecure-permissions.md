# Certificate template with insecure permissions

ID: posture/finding-rules-certificate-template-with-insecure-permissions
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory Certificate Services (AD CS) certificate templates that have dangerous permissions (such as GenericAll, WriteDacl, WriteOwner, GenericWrite, or WriteProperty) granted to non-privileged identities. These permissions can allow attackers to modify certificate templates to enable privilege escalation (e.g., ESC4 attack).
