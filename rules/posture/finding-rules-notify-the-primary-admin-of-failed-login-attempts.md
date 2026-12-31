# Notify the primary admin of failed login attempts
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160001231
FType: Number of Account Admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-the-primary-admin-of-failed-login-attempts

## Description

This setting will notify the admin after multiple failed attempts of the login. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Signup and Login' section. Enable the 'Notify the primary admin of failed login attempts' checkbox. Select the suggested value from dropdown. Click on the 'Save' button.
