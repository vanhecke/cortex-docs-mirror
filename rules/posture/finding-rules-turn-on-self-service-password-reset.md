# Turn on Self Service Password Reset
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000257
FType: Self Service Password Reset is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-self-service-password-reset

## Description

With self-service password reset in Azure Active Directory users no longer need to engage help desk to reset passwords. This feature works well with Azure AD dynamically banned passwords which prevents easily guessable passwords from being used. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Turn on Self Service Password Reset”. Click on the tab titled “Implementation” for remediation instructions.
