# Certificate template writable by low-privileged groups
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CERTIFICATE_TEMPLATE
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0006 (TA0006)
Tech: T1649 (T1649)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/certificate-template-writable-by-low-privileged-groups

## Description

Identifies AD CS certificate templates that have dangerous write permissions granted to low-privileged groups such as Everyone, Authenticated Users, Domain Users, or Domain Computers. These permissions can allow attackers to modify certificate templates to enable privilege escalation (e.g., ESC4 attack), potentially allowing them to request certificates for any user including domain administrators.

## Remediation

Review and restrict the permissions on the certificate template. Remove Write, GenericAll, WriteDacl, WriteOwner, and WriteProperty permissions from low-privileged groups such as 'Authenticated Users', 'Domain Users', 'Domain Computers', and 'Everyone'. Use the Certificate Templates MMC snap-in (certtmpl.msc) or PowerShell to audit and modify the template's security descriptor. Only grant write permissions to dedicated PKI administrators.
