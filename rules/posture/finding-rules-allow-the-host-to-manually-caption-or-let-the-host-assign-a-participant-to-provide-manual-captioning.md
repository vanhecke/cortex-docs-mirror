# Allow the host to manually caption or let the host assign a participant to provide manual captioning
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002389
FType: Allow the host to manually caption or let the host assign a participant to provide manual captioning is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-the-host-to-manually-caption-or-let-the-host-assign-a-participant-to-provide-manual-captioning

## Description

Whether to allow the host to manually caption or let the host assign a participant to provide manual captioning. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Closed captioning". Toggle the setting.
