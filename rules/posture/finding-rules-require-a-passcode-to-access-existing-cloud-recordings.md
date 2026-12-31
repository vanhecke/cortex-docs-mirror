# Require a passcode to access existing cloud recordings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002436
FType: Passcode to access existing cloud recordings is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-passcode-to-access-existing-cloud-recordings

## Description

Require a passcode to access existing cloud recordings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Recording tab). Find "Require passcode to access shared cloud recordings". This setting controls whether a passcode is required by default for cloud recordings. Check the box next to "Require passcode to access shared cloud recordings". Crucially, also check the box next to "Apply this setting to existing cloud recordings". This is the step that applies the passcode requirement to recordings that have already been created.
