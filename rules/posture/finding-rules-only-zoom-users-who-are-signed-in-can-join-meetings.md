# Only Zoom users who are signed in can join meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002437
FType: Only Zoom users who are signed in can join meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-zoom-users-who-are-signed-in-can-join-meetings

## Description

Only Zoom users who are signed in can join meetings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Under "Security", find "Only authenticated users can join meetings". Toggle this setting.
