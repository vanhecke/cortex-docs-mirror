# Whether to allow a live transcription service to transcribe meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002370
FType: Whether to allow a live transcription service to transcribe meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/whether-to-allow-a-live-transcription-service-to-transcribe-meetings

## Description

Whether to allow a live transcription service to transcribe meetings. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Toggle "Closed captioning". Check the box for "Enable live transcription service to show transcript on the side panel in-meeting".
