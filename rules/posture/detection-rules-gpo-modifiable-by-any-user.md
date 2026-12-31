# GPO modifiable by any user
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0008 (TA0008)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gpo-modifiable-by-any-user

## Description

Identifies Group Policy Objects where Everyone or Authenticated Users have modify permissions. This allows any domain user to push malicious settings via the GPO.

## Remediation

Remove modify permissions from Everyone and Authenticated Users on the GPO. Only authorized administrators should have write access to Group Policy Objects. Use Group Policy Management Console to review and fix the delegation settings.
