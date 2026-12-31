# Domain allows normal users to add computer accounts
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-allows-normal-users-to-add-computer-accounts

## Description

Identifies Active Directory domains where normal users are allowed to add computer accounts. This configuration is a common vector for privilege escalation and persistence attacks.

## Remediation

Set ms-DS-MachineAccountQuota to 0 to prevent normal users from adding computer accounts to the domain. Use PowerShell: Set-ADDomain -Identity -Replace @{'ms-DS-MachineAccountQuota'='0'}. Delegate computer account creation to specific administrators or service accounts as needed.
