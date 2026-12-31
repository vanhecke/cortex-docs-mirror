# Force reset user passwords
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002896
FType: Force reset user passwords is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/force-reset-user-passwords

## Description

This setting enforce users to reset passwords in a set time duration. Recommended Value: Should be equal to [ Every 90 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'Password Policies' section. Select the suggested value for 'Force reset user passwords'. Click on the 'Save changes' button.
