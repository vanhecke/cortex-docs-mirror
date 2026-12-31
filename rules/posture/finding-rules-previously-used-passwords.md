# Previously used passwords
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002897
FType: Previously used passwords is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/previously-used-passwords

## Description

This setting restricts users from reusing the last used password. That is, restrict the number of reused passwords. Recommended Value: Should be equal to [ Restrict 3 previous ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'Password Policies' section. Select the suggested value for the 'Previously used passwords' setting. Click on the 'Save changes' button.
