# Lockout - Enable Lockout Time
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002693
FType: Lockout - Enable Lockout Time is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-enable-lockout-time

## Description

This is the child configuration of the above component. Can check/uncheck this field. This control will be enabled/disabled based on the selection and the selection of the parent configuration. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Lockout' section. Update the 'minutes until locked account is automatically unlocked' checkbox as the recommended value. Click 'Save' button.
