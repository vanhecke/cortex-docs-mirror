# Lockout - Enable Reset Lockout Counter
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002695
FType: Lockout - Enable Reset Lockout Counter is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-enable-reset-lockout-counter

## Description

This is the child configuration of the above configuration maxLoginAttempts. Can check/uncheck this field. This control will be enabled/disabled based on the selection and the selection of the parent configuration. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'Lockout' section. Update the 'minutes until failed password attempts counter is automatically reset' checkbox as the recommended value. Click 'Save' button.
