# LDAP Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001293
FType: LDAP Authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ldap-authentication

## Description

The setting allows database users to log into dedicated (M10 or higher) Atlas clusters using credentials verified by an LDAP server's control. Can configure database users in the project-level Access Manager. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'LDAP Authentication' to the suggested value. Click on 'Save'.
