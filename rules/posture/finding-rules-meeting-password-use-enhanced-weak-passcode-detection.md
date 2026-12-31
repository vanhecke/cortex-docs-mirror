# Meeting password use enhanced weak passcode detection
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002305
FType: Meeting password use enhanced weak passcode detection is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/meeting-password-use-enhanced-weak-passcode-detection

## Description

Meeting password will use enhanced weak passcode detection. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab Under the passcode requirement section check checkbox for 'Use enhanced weak passcode detection.' Click the save button that appears below the the passcode requirement.
