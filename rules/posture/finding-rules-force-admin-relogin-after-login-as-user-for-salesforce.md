# Force (admin) relogin after Login-As-User for Salesforce
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000394
FType: Force (admin) relogin after Login-As-User for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/force-admin-relogin-after-login-as-user-for-salesforce

## Description

Require administrators to re-login after using the Login-As-User feature in Salesforce to maintain security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Force relogin after Login-As-Use..
