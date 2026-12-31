# Hide webinar description for the webinars which have already been scheduled
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002453
FType: Hide webinar description for the webinars which have already been scheduled is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hide-webinar-description-for-the-webinars-which-have-already-been-scheduled

## Description

Whether to hide webinar description for the webinars which have already been scheduled. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Webinar tab. Under "Schedule Webinar," find the setting "Hide webinar description". Toggle "Hide webinar description"
