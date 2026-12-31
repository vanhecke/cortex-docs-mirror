# Zoom's live transcription feature
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002390
FType: Zoom's live transcription feature is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/zoom-s-live-transcription-feature

## Description

Whether to enable Zoom's live transcription feature. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Closed captioning". Toggle "Closed captioning" to ON (blue). This is a prerequisite for live transcription. Check the box for "Enable live transcription service to show transcript on the side panel in-meeting". This specifically enables Zoom's built-in live transcription feature.
