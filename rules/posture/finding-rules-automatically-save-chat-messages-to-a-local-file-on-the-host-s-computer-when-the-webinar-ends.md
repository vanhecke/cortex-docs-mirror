# Automatically save chat messages to a local file on the host's computer when the webinar ends
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002412
FType: Automatically save chat messages to a local file on the host's computer when the webinar ends is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatically-save-chat-messages-to-a-local-file-on-the-host-s-computer-when-the-webinar-ends

## Description

Whether to automatically save chat messages to a local file on the host's computer when the webinar ends. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Basic)", locate the setting "Auto saving chats". Toggle Setting.
