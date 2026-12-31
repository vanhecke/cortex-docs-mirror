# Inactive computer account
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/inactive-computer-account

## Description

Identifies computer accounts that have not authenticated for over 180 days. Inactive computer accounts increase the attack surface and can be exploited by attackers to maintain persistence.

## Remediation

Review the inactive computer account. If the machine is decommissioned, remove the account from Active Directory. If the machine should be active, investigate why it has not authenticated and restore connectivity. Regularly audit and clean up stale computer accounts to reduce the attack surface.
