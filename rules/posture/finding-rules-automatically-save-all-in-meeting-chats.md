# Automatically save all in-meeting chats
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002364
FType: Automatically save all in-meeting chats is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatically-save-all-in-meeting-chats

## Description

Automatically save all in-meeting chats so that the host does not need to manually save the chat transcript after the meeting starts. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings." Click the "Meeting" tab. Under "In Meeting (Basic)", locate the setting "Auto saving chats". Toggle the setting.
