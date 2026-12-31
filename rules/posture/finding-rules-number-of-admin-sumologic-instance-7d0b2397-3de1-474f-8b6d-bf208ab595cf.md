# Number of Admin
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160001231
FType: Number of Account Admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-admin-sumologic-instance-7d0b2397-3de1-474f-8b6d-bf208ab595cf

## Description

Control how many users have an admin role and balance between providing adequate service while preventing excessive admin permissions. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Users and Roles' section. Click on 'Users' tab and check Number of admin users.
