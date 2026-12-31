# OU with delegation granted to Everyone
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_ORGANIZATIONAL_UNIT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ou-with-delegation-granted-to-everyone

## Description

Identifies Organizational Units where delegation has been granted to Everyone or Authenticated Users. This misconfiguration allows all domain users to modify objects within the OU.

## Remediation

Review and remove the delegation granted to Everyone or Authenticated Users on the OU. Use Active Directory Users and Computers to open the Delegation tab on the OU and remove entries for these groups. Replace with a more targeted security group if delegation is needed.
