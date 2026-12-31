# Lockout - Max Login Attempts count until lockout
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002692
FType: Lockout - Max Login Attempts count until lockout is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-max-login-attempts-count-until-lockout

## Description

This is the child configuration of the above control. Can set the number value for this field. Recommended Value: Should be equal to [ 4 ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Lockout' section. Update the 'failed password or failed MFA attempts (or a combination of both) until lockout' number input as the recommended value. Click 'Save' button.
