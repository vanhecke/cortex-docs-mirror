# Enable Native Multi-Factor Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002190
FType: Native Multi-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-native-multi-factor-authentication

## Description

Workday-delivered multifactor authentication for OpenID Connect on authentication policies, select the Enable Native Multi-Factor Authentication check box. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Native Multi-Factor Authentication' checkbox. Select an option from the list under 'Enable Native Multi-Factor Authentication'. Click on the 'OK' button at the bottom.
