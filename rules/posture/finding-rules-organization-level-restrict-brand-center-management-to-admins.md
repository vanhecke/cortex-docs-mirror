# Organization level: Restrict Brand center management to admins
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001282
FType: Restrict Brand center management to admins is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-restrict-brand-center-management-to-admins

## Description

Only Admins can set up and edit brand center assets for everyone in the organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Organization' from the left-hand menu. Navigate to the 'Brand center' section under Organization. Scroll down to the 'Permissions' section. Toggle the 'Restrict Brand center management to admins' option as per the suggested value.
