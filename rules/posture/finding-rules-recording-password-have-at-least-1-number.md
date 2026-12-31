# Recording password have at least 1 number
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002296
FType: Recording password have at least 1 number is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recording-password-have-at-least-1-number

## Description

Recording password requires at least 1 number. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Recording tab Under set minimum passcode strength requirements section mark the checkbox for 'Have at least 1 number.' Click the save button that appears below the the set minimum passcode strength requirements section.
