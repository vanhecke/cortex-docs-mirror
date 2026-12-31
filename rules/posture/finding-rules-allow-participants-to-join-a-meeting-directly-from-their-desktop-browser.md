# Allow participants to join a meeting directly from their desktop browser
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002384
FType: Allow participants to join a meeting directly from their desktop browser is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-participants-to-join-a-meeting-directly-from-their-desktop-browser

## Description

Whether to allow participants to join a meeting directly from their desktop browser. Note that the meeting experience from the desktop browser is limited. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", locate the setting "Show a 'Join from your browser' link". Toggle
