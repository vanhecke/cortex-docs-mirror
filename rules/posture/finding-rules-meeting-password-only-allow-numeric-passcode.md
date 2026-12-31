# Meeting password only allow numeric passcode
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002306
FType: Meeting password only allow numeric passcode is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/meeting-password-only-allow-numeric-passcode

## Description

Meeting password can only be made up of numeric characters. Enabling this setting will disable other recording password requirements. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab Under the passcode requirement section uncheck checkbox for 'Only allow numeric passcode.' Click the save button that appears below the the passcode requirement.
