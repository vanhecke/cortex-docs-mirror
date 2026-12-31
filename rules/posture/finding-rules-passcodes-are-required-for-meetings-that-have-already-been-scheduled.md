# Passcodes are required for meetings that have already been scheduled
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002464
FType: Passcodes are required for meetings that have already been scheduled is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/passcodes-are-required-for-meetings-that-have-already-been-scheduled

## Description

Whether passcodes are required for meetings that have already been scheduled. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Security", find "Require a passcode for scheduling new meetings". Toggle this setting
