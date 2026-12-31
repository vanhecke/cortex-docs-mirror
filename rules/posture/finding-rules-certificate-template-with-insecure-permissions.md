# Certificate template with insecure permissions
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_CERTIFICATE_TEMPLATE
Clouds: ON_PREM
FID: 90000025
FType: Certificate template with insecure permissions
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/certificate-template-with-insecure-permissions

## Description

Identifies Active Directory Certificate Services (AD CS) certificate templates that have dangerous permissions (such as GenericAll, WriteDacl, WriteOwner, GenericWrite, or WriteProperty) granted to non-privileged identities. These permissions can allow attackers to modify certificate templates to enable privilege escalation (e.g., ESC4 attack).
