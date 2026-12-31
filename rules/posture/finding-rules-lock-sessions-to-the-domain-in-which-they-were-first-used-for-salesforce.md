# Lock sessions to the domain in which they were first used for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000396
FType: Lock sessions to the domain in which they were first used for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-sessions-to-the-domain-in-which-they-were-first-used-for-salesforce

## Description

Ensure Salesforce sessions remain within the domain they were first initiated to enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Lock sessions to the domain in which they were first used.
