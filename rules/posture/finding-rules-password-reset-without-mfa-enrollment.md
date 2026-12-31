# Password Reset Without MFA Enrollment
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002697
FType: Password Reset Without MFA Enrollment is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-without-mfa-enrollment

## Description

Configure to allow users to reset their password without MFA enrollment. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Reset' section. Update the 'Allow users to reset their password without MFA enrollment' checkbox as the recommended value. Click 'Save' button.
