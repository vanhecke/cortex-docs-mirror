# Enable Email Notification On Account Lockout
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002179
FType: Password Must Contain Numeric Digits is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-email-notification-on-account-lockout

## Description

Sends a notification to the primary email address of the user the next time they try to sign in after Workday locks their account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Security Emails' checkbox. Select an option from the list under 'Enable Security Emails'. Click on the 'OK' button at the bottom.
