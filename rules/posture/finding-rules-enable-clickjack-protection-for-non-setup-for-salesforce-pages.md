# Enable clickjack protection for non-Setup for Salesforce pages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000382
FType: Clickjack protection for non-Setup for Salesforce pages is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-clickjack-protection-for-non-setup-for-salesforce-pages

## Description

Enable clickjacking protection for non-setup Salesforce pages to safeguard against UI redressing attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Under Clickjack Protection, select Enable clickjack protection for non-Setup pages.
