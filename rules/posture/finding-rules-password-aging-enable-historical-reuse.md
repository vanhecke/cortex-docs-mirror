# Password Aging - Enable Historical Reuse
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002684
FType: Password Aging - Enable Historical Reuse prevention is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-aging-enable-historical-reuse

## Description

Configure the password expiration and most recent password matching conditions. Can check/uncheck this field. This control will be enabled/disabled based on the selection. - most recent passwords cannot match each other (limit historical reuse). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'most recent password cannot match each other' checkbox as the recommended value. Click 'Save' button.
