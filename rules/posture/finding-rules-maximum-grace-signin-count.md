# Maximum Grace Signin Count
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002194
FType: Maximum Grace Signin Count is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-grace-signin-count

## Description

Sets the maximum number of times users can sign in before Workday requires them to enroll 1 of the multifactor authentication types you've enabled for them. Set to zero to enforce multifactor authentication enrollment for all users. Recommended Value: At most [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Maximum Grace Signin Count' checkbox. Select an option from the list under 'Maximum Grace Signin Count. Click on the 'OK' button at the bottom.
