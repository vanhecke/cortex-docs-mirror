# Password Configurations - Google Workspace: Password Expiration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002711
FType: Password Expiration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-configurations-google-workspace-password-expiration

## Description

Settings that control what happens to a user's connected resource accounts when they are locked out or their password expires. Recommended Value: Should be equal to [ Suspend users ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Configurations' section. Update the 'Password Expiration' radio as the recommended value for all the Google Workspaces. Click 'Save' button.
