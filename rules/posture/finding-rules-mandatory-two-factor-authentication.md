# Mandatory Two-Factor Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001930
FType: Mandatory Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mandatory-two-factor-authentication

## Description

Two Factor Authentication for each member of the organization adds an extra layer of security requiring members to input a verification code sent to their mobile device along with a password when signed in. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Sign-in setting' section. Select the suggested value for the 'Mandatory Two-Factor Authentication' button. Click on 'Enable' button from pop-up window.
