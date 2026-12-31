# Password Aging - Enable Force Reset Password (in days)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002688
FType: Password Aging - Enable Force Reset Password (in days) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-aging-enable-force-reset-password-in-days

## Description

Configure the days prior to password expiration. This is the child configuration of the above control. Can check/uncheck this field. This control will be enabled/disabled based on the selection. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'days prior to password expiration, require password reset at login' checkbox as the recommended value. Click 'Save' button.
