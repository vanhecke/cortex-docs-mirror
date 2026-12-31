# Recording password only allow numeric
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002298
FType: Recording password only allow numeric is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recording-password-only-allow-numeric

## Description

Recording password can only be made up of numeric characters. Enabling this setting will disable other recording password requirements. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Recording tab Under set minimum passcode strength requirements section uncheck the checkbox for 'Only allow numeric passcode.' Click the save button that appears below the the set minimum passcode strength requirements section.
