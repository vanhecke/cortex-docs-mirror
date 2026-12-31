# Invitation Settings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002886
FType: Invitation Settings is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/invitation-settings

## Description

This setting allows the management of the invitation rights. Allow all users to invite new users to join subscriptions or restrict invitation rights. Recommended Value: Should be equal to [ Owner and Admin only ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'Invitation settings' section. Select the suggested value for 'Who can invite users to this account?'. Click on the 'Save changes' button.
