# Allow up to 25 custom languages when scheduling meetings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002387
FType: Allow up to 25 custom languages when scheduling meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-up-to-25-custom-languages-when-scheduling-meetings

## Description

Whether to allow up to 25 custom languages when scheduling meetings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Language interpretation". Below the main "Language interpretation" toggle, you'll see a checkbox that says "Allow up to 25 custom languages when scheduling meetings".
