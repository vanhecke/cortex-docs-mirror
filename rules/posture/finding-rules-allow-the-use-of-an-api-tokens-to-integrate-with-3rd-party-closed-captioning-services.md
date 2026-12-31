# Allow the use of an API tokens to integrate with 3rd-party closed captioning services
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002372
FType: Allow the use of an API tokens to integrate with 3rd-party closed captioning services is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-the-use-of-an-api-tokens-to-integrate-with-3rd-party-closed-captioning-services

## Description

Whether to allow the use of an API token to integrate with 3rd-party closed captioning services. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Closed captioning". Ensure "Closed captioning" is toggled ON (blue). This is a prerequisite. Check the box next to "Allow use of caption API Token to integrate with 3rd-party Closed Captioning services". This is the key setting that enables the API integration.
