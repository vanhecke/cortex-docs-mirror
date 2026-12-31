# Computer with non-standard primary group ID
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/computer-with-non-standard-primary-group-id

## Description

Identifies enabled computer accounts with non-standard Primary Group IDs (PGIDs). The default PGID for domain computers is 515 (Domain Computers). Non-default PGIDs can hide group membership as the primarygroupid attribute is not reflected in the member/memberOf attributes, and may be used by attackers to escalate privileges or evade auditing.

## Remediation

Unless strongly justified, change the primary group ID to its default value of 515 (Domain Computers). The primary group can be edited by opening the computer account in 'Active Directory Users and Computers', selecting the 'Member Of' tab, and clicking 'Set Primary Group'. Investigate why the primary group was changed and whether it was done by an authorized administrator.
