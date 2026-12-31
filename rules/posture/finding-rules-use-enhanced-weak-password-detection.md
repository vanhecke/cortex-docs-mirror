# Use enhanced weak password detection
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002276
FType: Use enhanced weak password detection is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/use-enhanced-weak-password-detection

## Description

Users will be notified if their password is weak. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Advanced' section of side navigation panel. Click 'Security' from the expanded section. Check the 'Use enhanced weak password detection' checkbox. Click the save button at the bottom of the section.
