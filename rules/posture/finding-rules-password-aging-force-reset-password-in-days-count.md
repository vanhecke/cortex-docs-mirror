# Password Aging - Force Reset password (in days) count
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002689
FType: Password Aging - Force Reset password (in days) count is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-aging-force-reset-password-in-days-count

## Description

This is the child configuration of the above control. Can set the number value for this field. Recommended Value: Should be equal to [ 5 ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'days prior to password expiration, require password reset at login' number input as the recommended value. Click 'Save' button.
