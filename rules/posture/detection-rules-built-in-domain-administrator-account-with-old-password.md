# Built-in domain Administrator account with old password
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/built-in-domain-administrator-account-with-old-password

## Description

Identifies the built-in domain Administrator account whose password has not been changed for over 180 days. Static passwords on the built-in Administrator account increase the risk of compromise and persistence if the credential is ever exposed.

## Remediation

Reset the password of the built-in domain Administrator account immediately. Establish a policy to rotate this password at least every 180 days. Consider using a Privileged Access Management (PAM) solution to automate credential rotation.
