# Sign language interpretation view by default in scheduler
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002388
FType: Sign language interpretation view by default in scheduler is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sign-language-interpretation-view-by-default-in-scheduler

## Description

Whether to enable sign language interpretation view by default in scheduler. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Sign language interpretation view". Toggle the setting "Sign language interpretation view" to ON (blue). This enables the basic functionality. Check the box next to "Enable sign language interpretation view by default in scheduler". This is the key setting that makes it the default.
