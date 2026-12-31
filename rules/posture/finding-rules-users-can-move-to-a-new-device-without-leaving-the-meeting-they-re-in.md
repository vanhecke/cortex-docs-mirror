# Users can move to a new device without leaving the meeting they're in
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002423
FType: Users can move to a new device without leaving the meeting they're in is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-move-to-a-new-device-without-leaving-the-meeting-they-re-in

## Description

Users can move to a new device without leaving the meeting they're in. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Admins: Account Management > Account Settings > Meeting tab. Users: Settings > Meeting tab. Find "Allow users to transfer meetings between devices" under "In Meeting (Basic)". Toggle the setting.
