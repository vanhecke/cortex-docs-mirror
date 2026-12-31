# Enable the Hide webinar description setting
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002452
FType: Hide webinar description setting is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-the-hide-webinar-description-setting

## Description

Whether to enable the Hide webinar description setting. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Admins: Account Management > Account Settings > Webinar tab. Users: Settings > Webinar tab. Under "Schedule Webinar," find "Hide webinar description" and toggle it.
