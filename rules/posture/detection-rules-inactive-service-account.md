# Inactive service account
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/inactive-service-account

## Description

Identifies service accounts that have not authenticated for over 180 days. Inactive accounts increase the attack surface and can be exploited by attackers to maintain persistence.

## Remediation

Review the inactive service account and determine if it is still needed. If the account is no longer required, disable it immediately and schedule it for deletion after a monitoring period. If the account is still needed, investigate why it has not authenticated and update its credentials.
