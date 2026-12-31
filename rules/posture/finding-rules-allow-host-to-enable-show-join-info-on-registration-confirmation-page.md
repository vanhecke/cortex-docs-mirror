# Allow host to enable Show join info on registration confirmation page
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002428
FType: Allow host to enable Show join info on registration confirmation page is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-host-to-enable-show-join-info-on-registration-confirmation-page

## Description

Allow host to enable Show join info on registration confirmation page. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Under "In Meeting (Advanced)", find the setting "Show join info on registration confirmation page". Toggle the setting.
