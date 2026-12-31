# Enable clickjack protection for Setup pages for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000385
FType: Clickjack protection for Setup pages for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-clickjack-protection-for-setup-pages-for-salesforce

## Description

Implement clickjacking protection for Salesforce setup pages to prevent malicious UI manipulations. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Under Clickjack Protection, select Enable clickjack protection for Setup pages.
