# krbtgt account with RBCD enabled
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/krbtgt-account-with-rbcd-enabled

## Description

Identifies KRBTGT accounts configured for Resource-Based Constrained Delegation (RBCD). Compromised KRBTGT accounts with RBCD can be used to forge tickets and impersonate any user.

## Remediation

Remove the RBCD configuration from the KRBTGT account immediately. Clear the msDS-AllowedToActOnBehalfOfOtherIdentity attribute on the KRBTGT account. Investigate how this configuration was set, as it may indicate a compromise.
