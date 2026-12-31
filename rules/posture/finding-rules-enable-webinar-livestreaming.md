# Enable webinar livestreaming
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002416
FType: Webinar livestreaming is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-webinar-livestreaming

## Description

Whether to enable webinar livestreaming. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Under "In Webinar," find the "Allow livestreaming" setting. Toggle the "Allow livestreaming" setting to ON (blue).
