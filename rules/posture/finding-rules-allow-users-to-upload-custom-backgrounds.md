# Allow users to upload custom backgrounds
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002409
FType: Allow users to upload custom backgrounds is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-upload-custom-backgrounds

## Description

Allow users to upload custom backgrounds. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", locate the setting "Virtual background". Toggle setting.
