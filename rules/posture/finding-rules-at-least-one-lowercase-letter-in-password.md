# At least one lowercase letter in password
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000895
FType: At least one lowercase letter in password is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/at-least-one-lowercase-letter-in-password

## Description

This setting allows the user to set a minimum of one lowercase letter for the password rules option. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Navigate to the 'Password Security' option. Click on the 'Show Password Rules' button. Select 'Custom' from 'Password strength' dropdown list. Select suggested values for 'At least one lowercase letter' checkbox. Click on the 'Save' button.
