# Allow meeting participants to send a message that is visible to all participants
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002367
FType: Allow meeting participants to send a message that is visible to all participants is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-meeting-participants-to-send-a-message-that-is-visible-to-all-participants

## Description

Allow meeting participants to send a message that is visible to all participants. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Basic)", locate the setting "Meeting chat". Toggle the "Meeting chat" setting.
