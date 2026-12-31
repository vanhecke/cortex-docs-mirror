# Enable screen sharing when guests are in the meetings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002378
FType: Screen sharing when guests are in the meetings is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-screen-sharing-when-guests-are-in-the-meetings

## Description

Whether to enable the Disable screen sharing when guests are in the meetings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Basic)", locate the setting "Disable screen sharing when guests are in the meeting". Toggle setting.
