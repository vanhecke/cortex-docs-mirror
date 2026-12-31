# Allow users to rename themselves during a meeting or a webinar or meeting
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002359
FType: Allow users to rename themselves during a meeting or a webinar or meeting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-rename-themselves-during-a-meeting-or-a-webinar-or-meeting

## Description

If the value of this field is set to true, meeting participants and webinar panelists can be allowed to rename themselves during a meeting or a webinar. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Basic)", locate the setting "Allow participants to rename themselves".
