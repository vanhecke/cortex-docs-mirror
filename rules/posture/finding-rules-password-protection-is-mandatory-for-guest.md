# Password protection is mandatory for guest
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002898
FType: Password protection is mandatory for guest is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-protection-is-mandatory-for-guest

## Description

This setting enforces password protection mandatory for file sharing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'External sharing policy' section. Select the check box as suggested for 'Password protection is mandatory' under 'File approvals'. Click on the 'Save changes' button.
