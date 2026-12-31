# User Portal Settings: Enable read-only on the user portal’s profile page for all users.
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002700
FType: Enable read-only on the user portal’s profile page for all users. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-portal-settings-enable-read-only-on-the-user-portal-s-profile-page-for-all-users

## Description

Adjust the settings that your users see in their JumpCloud portal. Give them read-only access, and/or allow your users to download the JumpCloud agent directly from their user portal. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Organization Profile' tab. Navigate to the 'User Portal Settings' section. Update the 'Enable read-only on the user portal’s profile page for all users' checkbox as the recommended value. Click 'Save' button.
