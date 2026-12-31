# Allow participants to save closed captions or transcripts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002371
FType: Allow participants to save closed captions or transcripts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-participants-to-save-closed-captions-or-transcripts-zoom-account-af579698

## Description

Whether to allow participants to save closed captions or transcripts. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Save Captions". Toggle the setting to ON (blue).
