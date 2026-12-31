# Enforce login IP ranges on every request for Salesforce
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000392
FType: Login IP ranges on every request for Salesforce is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-login-ip-ranges-on-every-request-for-salesforce

## Description

Enforce IP range restrictions on every login request in Salesforce to control access based on approved IP addresses. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Enforce login IP ranges on every request.
