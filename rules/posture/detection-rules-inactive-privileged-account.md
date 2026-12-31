# Inactive privileged account
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/inactive-privileged-account

## Description

Identifies highly privileged accounts that have not authenticated for over 180 days. Dormant privileged accounts increase the attack surface and can be exploited by attackers to maintain persistence.

## Remediation

Disable the inactive privileged account and remove it from privileged groups. Review whether the account is still needed. If not, schedule it for deletion after a monitoring period. If the account is still required, investigate why it has not been used and update its credentials.
