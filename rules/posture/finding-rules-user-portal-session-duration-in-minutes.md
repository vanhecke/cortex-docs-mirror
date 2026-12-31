# User Portal Session Duration In Minutes
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002702
FType: User Portal Session Duration In Minutes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-portal-session-duration-in-minutes

## Description

Amount of time after which idle User Portal sessions expire. Minimum: 1 minute and Maximum: 90 days. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Organization Profile' tab. Navigate to the 'User Portal Settings' section. Navigate to the 'User Portal Session Duration' section. Update the 'Days' number input as the recommended value. Click 'Save' button.
