# Allow API token to integrate with a 3rd-party device to provide closed captioning
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002394
FType: Allow API token to integrate with a 3rd-party device to provide closed captioning is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-api-token-to-integrate-with-a-3rd-party-device-to-provide-closed-captioning

## Description

Whether to allow the use of an API token to integrate with a 3rd-party device to provide closed captioning. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Closed captioning". Ensure "Closed captioning" is toggled ON (blue). This is a prerequisite. Check the box next to "Allow use of caption API Token to integrate with 3rd-party Closed Captioning services". This is the key setting that enables the API integration.
