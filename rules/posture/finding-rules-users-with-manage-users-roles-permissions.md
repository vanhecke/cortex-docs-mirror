# Users With Manage Users & Roles Permissions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002102
FType: Users With Manage Users & Roles Permissions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-with-manage-users-roles-permissions

## Description

There should not more than 15 users with "manage users and roles" capabilities. Recommended Value: At most [ 15 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Users and Roles' section. Click on 'Users' tab. Check number of Users with 'user and Admin Roles' as per suggested value.
