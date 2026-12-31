# Manual closed captioning
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002392
FType: Manual closed captioning is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manual-closed-captioning

## Description

Whether to enable manual closed captioning. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Closed captioning". Toggle the setting. Once "Closed captioning" is enabled, you'll see the following options: "Allow host to type": Check this box to allow the host to manually type closed captions during the meeting. "Allow host to assign a participant to type": Check this box to allow the host to assign a participant to provide closed captions.
