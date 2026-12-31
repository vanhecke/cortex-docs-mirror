# Users with admin permission redundancy
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002101
FType: Users with admin permission redundancy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-with-admin-permission-redundancy

## Description

Account should have at least 2 users with admin capabilities to avoid dependency. Also, if there is only one user with these essential capabilities, he or she can perform malicious activity without the possibility of being discovered by another admin. Recommended Value: At least [ 2 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Users and Roles' section. Click on 'Users' tab and check Number of admin users.
