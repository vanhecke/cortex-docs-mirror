# Non-admin with dangerous ACL on privileged objects
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GENERIC_PRINCIPAL; AD_GROUP; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-admin-with-dangerous-acl-on-privileged-objects

## Description

Identifies non-admin identities with dangerous ACLs (GenericAll, WriteDacl, WriteOwner, GenericWrite) on privileged Active Directory objects.

## Remediation

Remove the dangerous permissions from the non-admin identity. Review and remove ACEs that grant GenericAll, WriteDacl, WriteOwner, or GenericWrite to non-admin users or groups.
