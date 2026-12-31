# Kerberos krbtgt account with old password
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/kerberos-krbtgt-account-with-old-password

## Description

Identifies a Kerberos KRBTGT account whose password hasn't changed in over 180 days. An unchanged KRBTGT key increases the blast radius of a forged Golden Ticket attack.

## Remediation

Reset the KRBTGT account password. Note that the KRBTGT password must be reset twice (with a waiting period between resets equal to the maximum ticket lifetime) to fully invalidate all existing tickets. Plan this operation carefully as it will invalidate all existing Kerberos tickets in the domain.
