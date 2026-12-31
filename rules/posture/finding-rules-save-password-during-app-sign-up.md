# Save password during app sign up
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000044
FType: Save password during app sign up is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/save-password-during-app-sign-up

## Description

This feature allows users using the Okta plugin to save usernames and passwords for apps when users sign up for a new account for that app. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Admin Console, click Settings > Features. Click on the 'Admins' tab. Select the recommended value for 'Save password during app sign up'.
