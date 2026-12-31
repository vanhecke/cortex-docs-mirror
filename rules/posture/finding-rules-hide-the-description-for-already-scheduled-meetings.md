# Hide the description for already-scheduled meetings.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002449
FType: Hide the description for already-scheduled meetings. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hide-the-description-for-already-scheduled-meetings

## Description

Whether to hide the description for already-scheduled meetings. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Admins: Account Management > Account Settings > Meeting tab. Users: Settings > Meeting tab. Under "Schedule Meeting," find "Hide meeting description" and toggle it.
