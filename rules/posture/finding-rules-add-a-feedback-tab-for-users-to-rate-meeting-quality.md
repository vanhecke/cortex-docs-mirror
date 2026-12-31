# Add a feedback tab for users to rate meeting quality
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002380
FType: Add a feedback tab for users to rate meeting quality is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-a-feedback-tab-for-users-to-rate-meeting-quality

## Description

Allow users of your org to rate meeting quality via a feedback tab. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "General" tab. Under "Other," find the setting "Feedback to Zoom" and toggle it.
