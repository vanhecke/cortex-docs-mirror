# Who can share their screen or content during meetings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002419
FType: Who can share their screen or content during meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-share-their-screen-or-content-during-meetings

## Description

Indicates who can share their screen or content during meetings. The value can be one of the following:. Recommended Value: Should be equal to [ all ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Admins: Account Management > Account Settings > Meeting tab. Users: Settings > Meeting tab. Find "Screen sharing" under "In Meeting (Basic)". Use the "Who can share?" dropdown to choose between "Host Only" or "All Participants". Use the "Who can start sharing when someone else is sharing?" dropdown to choose between "Host Only" or "All Participants".
