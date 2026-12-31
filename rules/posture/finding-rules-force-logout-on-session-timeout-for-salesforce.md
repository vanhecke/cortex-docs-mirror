# Force logout on session timeout for Salesforce
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000393
FType: Force logout on session timeout for Salesforce is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/force-logout-on-session-timeout-for-salesforce

## Description

Automatically log users out of Salesforce upon session timeout to prevent unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Force logout on session timeout.
