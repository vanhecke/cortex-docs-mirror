# Days Before Password Expire
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CONVO_ORGANIZATION
FID: 160002599
FType: Days Before Password Expire is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/days-before-password-expire

## Description

The password expiry setting determines the period (in days) a password can be used before the system requires the user to change it. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' at the top right corner. Click on the 'Settings' option. Click on 'Security' from the left panel. Click on the 'Password Policy' tab. Navigate to the 'SET PASSWORD STRENGTH' section. Enter the suggested value in 'Days before password expire' textbox. Click on the 'Apply password policy' button.
