# Require a passcode for meetings which have already been scheduled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002444
FType: Passcode for meetings which have already been scheduled is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-passcode-for-meetings-which-have-already-been-scheduled

## Description

Require a passcode for meetings which have already been scheduled. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings. Under "Security", enable "Require a passcode for scheduling new meetings". Critically, check the box that says "Apply this setting to existing meetings". This applies the passcode requirement retroactively.
