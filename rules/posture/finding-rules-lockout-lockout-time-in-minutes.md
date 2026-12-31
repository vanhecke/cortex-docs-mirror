# Lockout - Lockout Time (in minutes)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002694
FType: Lockout - Lockout Time (in minutes) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-lockout-time-in-minutes

## Description

This is the child configuration of the above control. Can set the number value for this field. Recommended Value: Should be equal to [ 10 ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'Lockout' section. Update the 'minutes until locked account is automatically unlocked' number input as the recommended value. Click 'Save' button.
