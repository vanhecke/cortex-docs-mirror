# Guest account in a privileged group
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tech: T1078 (T1078); T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/guest-account-in-a-privileged-group

## Description

Identifies the built-in Guest account (RID 501) as a member of a privileged Active Directory group. Guest membership in high-privilege groups is a security risk that allows anonymous or low-privilege users to gain elevated domain access.

## Remediation

Remove the Guest account from all privileged groups immediately. The built-in Guest account should never be a member of groups such as Domain Admins, Enterprise Admins, or Schema Admins. Investigate how the Guest account was added to these groups, as it may indicate a compromise.
