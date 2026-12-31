# Password Aging - Max History Count
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002685
FType: Password Aging - Max History Count is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-aging-max-history-count

## Description

This is the child configuration of the 'Enable Historical Reuse' control. Can set the number value for this field. Recommended Value: At least [ 5 ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'most recent password cannot match each other' number input as the recommended value. Click 'Save' button.
