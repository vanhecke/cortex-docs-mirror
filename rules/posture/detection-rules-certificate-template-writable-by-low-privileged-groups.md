# Certificate template writable by low-privileged groups

ID: posture/detection-rules-certificate-template-writable-by-low-privileged-groups
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0004 (TA0004) (TA0004), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AD CS certificate templates that have dangerous write permissions granted to low-privileged groups such as Everyone, Authenticated Users, Domain Users, or Domain Computers. These permissions can allow attackers to modify certificate templates to enable privilege escalation (e.g., ESC4 attack), potentially allowing them to request certificates for any user including domain administrators.

## Response

Review and restrict the permissions on the certificate template. Remove Write, GenericAll, WriteDacl, WriteOwner, and WriteProperty permissions from low-privileged groups such as 'Authenticated Users', 'Domain Users', 'Domain Computers', and 'Everyone'. Use the Certificate Templates MMC snap-in (certtmpl.msc) or PowerShell to audit and modify the template's security descriptor. Only grant write permissions to dedicated PKI administrators.
