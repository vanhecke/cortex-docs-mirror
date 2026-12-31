# Who is allowed to start sharing screen when someone else in the meeting is sharing their screen
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002420
FType: Who is allowed to start sharing screen when someone else in the meeting is sharing their screen is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-is-allowed-to-start-sharing-screen-when-someone-else-in-the-meeting-is-sharing-their-screen

## Description

Indicates who is allowed to start sharing screen when someone else in the meeting is sharing their screen. The value can be one of the following:. Recommended Value: Should be equal to [ host ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Admins: Account Management > Account Settings > Meeting tab. Users: Settings > Meeting tab. Find "Screen sharing" under "In Meeting (Basic)". The dropdown menu labeled "Who can start sharing when someone else is sharing?" controls this behavior.
