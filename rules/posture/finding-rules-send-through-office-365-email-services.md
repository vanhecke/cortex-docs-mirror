# Send through Office 365 Email Services.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000179
FType: Access to Send Email (Exchange Email Services) > Access level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-through-office-365-email-services

## Description

Indicates whether users can use Exchange to send emails (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to Setup > Administration > Email > Send through External Email Services. Disable 'Send through Office 365'
