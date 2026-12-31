# Account Creation Notification
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000706
FType: Account Creation Notification is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-creation-notification

## Description

This setting will notify the admin through email after new users are added. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Signup and Login' section. Enable the 'When new users are added, email admins' checkbox. Select suggested value for options under 'When new users are added, email admins'. Click on the 'Save' button.
