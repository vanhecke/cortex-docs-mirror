# Administrator Management
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002703
FType: Administrator Management is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/administrator-management

## Description

Give your admins the ability to use one set of credentials to access all their applications by enabling SSO with Google. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Organization Profile' tab. Navigate to the 'Administrator Management' section. Update the 'Disable SSO with Google on Admin Portal' checkbox as the recommended value. Click 'Save' button.
