# Type of Passcode
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002806
FType: Type of Passcode is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/type-of-passcode

## Description

Controls whether users are required to enter a 4-digit PIN or a password to access their content. When set, all content is encrypted. Options are PIN, Password, or User-Selected Passcode. Recommended Value: Should be one of these values: [ PIN ], [ Password ], [ User Selected ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Configure Device Security'. Navigate to 'Custom'. Select the suggested value from the 'Type of Passcode' dropdown. Click on 'Save' button.
