# User Bypass Status Option for User Managers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000799
FType: User Bypass Status Option for User Managers is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-bypass-status-option-for-user-managers

## Description

Duo administrators with the User Manager role may apply any of the user status options to a user. Applying "Bypass" status to a user allows that user to skip two-factor authentication when logging in to Duo-protected applications. Disable the Allow admins with User Manager role to put users in bypass status setting to prevent User Managers from applying "Bypass" status to users User Managers will still be able to change a user's status from "Bypass" to "Active" or "Disabled" with this restriction in place. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Admin Role Permissions. Go to User Bypass Status option for User Managers. Set it to Disable.
