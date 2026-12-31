# Microsoft Entra Connect account with old password
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-entra-connect-account-with-old-password

## Description

Identifies Microsoft Entra Connect (MSOL_) accounts whose password has not been rotated in over 90 days. Microsoft recommends changing the password of MSOL accounts every 90 days to prevent attackers from maintaining access to these highly privileged synchronization accounts.

## Remediation

Rotate the password of the Microsoft Entra Connect synchronization account. Use the Azure AD Connect wizard or PowerShell to reset the MSOL_ account password. Establish a policy to rotate this password at least every 90 days as recommended by Microsoft.
