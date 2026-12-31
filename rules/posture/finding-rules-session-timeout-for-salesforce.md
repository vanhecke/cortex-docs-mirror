# Session timeout for Salesforce
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000406
FType: Session timeout for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-timeout-for-salesforce

## Description

Configure session timeouts for Salesforce users to log them out after inactivity, enhancing security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Timeout Value to be 2 hours or less.
