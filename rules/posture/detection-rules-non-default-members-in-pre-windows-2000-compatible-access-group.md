# Non-default members in Pre-Windows 2000 Compatible Access group
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP
Clouds: ON_PREM
GenFinding: no
Tactic: TA0007 (TA0007)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-default-members-in-pre-windows-2000-compatible-access-group

## Description

Identifies when the Pre-Windows 2000 Compatible Access group has members other than the default 'Authenticated Users' group. Adding additional members to this group grants them read access to Active Directory objects that may contain sensitive information. This is often done for legacy application compatibility but should be reviewed and minimized.

## Remediation

Review the members of the Pre-Windows 2000 Compatible Access group and remove any that are not required for legacy application compatibility. The default configuration should only include 'Authenticated Users'. Document any exceptions that are required for business purposes.
