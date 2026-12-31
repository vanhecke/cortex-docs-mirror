# Max OpenID Connect Session Age
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002191
FType: Max OpenID Connect Session Age is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/max-openid-connect-session-age

## Description

This number is the maximum OpenID Connect session age in minutes before your OIDC provider requires users to reauthenticate. Recommended Value: At most [ 15 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Native Multi-Factor Authentication' checkbox. Select an option from the list under 'Enable Native Multi-Factor Authentication'. Click on the 'OK' button at the bottom.
