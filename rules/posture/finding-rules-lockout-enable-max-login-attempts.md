# Lockout - Enable Max Login Attempts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002691
FType: Lockout - Enable Max Login Attempts is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-enable-max-login-attempts

## Description

Failed password or failed MFA attempts (or a combination of both) until lockout config. Can check/uncheck this field. This control will be enabled/disabled based on the selection. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Lockout' section. Update the 'failed password or failed MFA attempts (or a combination of both) until lockout' checkbox as the recommended value. Click 'Save' button.
