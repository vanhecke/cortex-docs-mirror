# Allow Workplace by Facebook livestreaming
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002422
FType: Allow Workplace by Facebook livestreaming is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-workplace-by-facebook-livestreaming

## Description

Whether to allow Workplace by Facebook livestreaming. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Under "In Meeting (Advanced)", find the "Allow livestreaming of meetings" setting. Toggle "Allow livestreaming of meetings" to ON (blue). Check the box next to "Workplace by Facebook".
