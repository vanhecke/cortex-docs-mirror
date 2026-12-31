# Group with insecure membership
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_GROUP
Clouds: ON_PREM
FID: 90000043
FType: Group with insecure membership
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/group-with-insecure-membership

## Description

Identifies Active Directory groups that have members which may represent a security misconfiguration. Targets specific built-in groups by well-known SID: Domain Admins, Operator groups (Account Operators, Server Operators, Backup Operators, Print Operators), Schema Admins, and Pre-Windows 2000 Compatible Access. These groups should either be empty or have strictly controlled membership.
