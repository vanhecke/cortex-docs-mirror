# Password Aging - Enable Password Change After Expiration
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002690
FType: Password Aging - Enable Password Change After Expiration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-aging-enable-password-change-after-expiration

## Description

Allow password change after expiration. Can check/uncheck this field. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'Allow password change after expiration' checkbox as the recommended value. Click 'Save' button.
