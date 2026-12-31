# User with non-standard primary group ID
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-non-standard-primary-group-id

## Description

Identifies enabled user accounts with non-standard Primary Group IDs (PGIDs). The default PGID for domain users is 513 (Domain Users). Non-default PGIDs can hide group membership as the primarygroupid attribute is not reflected in the member/memberOf attributes, and may be used by attackers to escalate privileges or evade auditing.

## Remediation

Unless strongly justified, change the primary group ID to its default value of 513 (Domain Users). The primary group can be edited by opening the account in 'Active Directory Users and Computers', selecting the 'Member Of' tab, and clicking 'Set Primary Group'. Investigate why the primary group was changed and whether it was done by an authorized administrator.
