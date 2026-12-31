# Enable CSRF protection on POST requests on non-setup pages for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000389
FType: CSRF protection on POST requests on non-setup pages for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-csrf-protection-on-post-requests-on-non-setup-pages-for-salesforce

## Description

Implement CSRF protection on POST requests for non-setup Salesforce pages to safeguard against unauthorized actions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Enable CSRF protection on POST requests on non-setup pages.
