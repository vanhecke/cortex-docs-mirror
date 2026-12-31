# Lockout - Enable Reset Lockout Counter count (in mins)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002696
FType: Lockout - Enable Reset Lockout Counter count (in mins) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-enable-reset-lockout-counter-count-in-mins

## Description

This is the child configuration of the bove control. Can set the number value of this field. Recommended Value: Should be equal to [ 30 ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'Lockout' section. Update the 'minutes until failed password attempts counter is automatically reset' number input as the recommended value. Click 'Save' button.
