# Password Recovery Email
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002698
FType: Password Recovery Email is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-recovery-email

## Description

This allows users to reset their password with a different email than their organization email. Password reset emails will be sent to both email addresses and resetting from the recovery email requires the user to authenticate with MFA. Recovery Email will always be editable by users in the User Portal. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'Password Recovery Email' section. Update the 'Enable Password Recovery Email for users' checkbox as the recommended value. Click 'Save' button.
