# Modifying the "analyst" role
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002103
FType: Modifying the "analyst" role is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/modifying-the-analyst-role

## Description

Modifying the "analyst" role can cause situations in which new users are created as "analysts" with elevated permissions while considered standard "analysts" as out of the box. Create a new custom role with the desired permissions instead of changing the "analyst" out-of-the-box role. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Users and Roles' section. Click on 'Roles' tab. Check role created as per suggested value.
