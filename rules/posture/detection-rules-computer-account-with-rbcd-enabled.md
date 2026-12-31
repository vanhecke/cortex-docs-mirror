# Computer account with RBCD enabled
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0008 (TA0008)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/computer-account-with-rbcd-enabled

## Description

Identifies computer accounts configured for Resource-Based Constrained Delegation (RBCD). Compromised accounts with RBCD can be used to impersonate any user to access services on the configured computer.

## Remediation

Review the RBCD configuration on this computer account. If delegation is not required, clear the msDS-AllowedToActOnBehalfOfOtherIdentity attribute. If delegation is necessary, verify that only authorized principals are listed and that the configuration follows the principle of least privilege.
