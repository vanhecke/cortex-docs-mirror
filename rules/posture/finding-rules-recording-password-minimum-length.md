# Recording password minimum length
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002294
FType: Recording password minimum length is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recording-password-minimum-length

## Description

Recording password requires a minimum password length. Recommended Value: Should be equal to [ 10 ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Recording tab Under set minimum passcode strength requirements section select 10 from the drop down next to 'Have a minimum password length.' Click the save button that appears below the the set minimum passcode strength requirements section.
