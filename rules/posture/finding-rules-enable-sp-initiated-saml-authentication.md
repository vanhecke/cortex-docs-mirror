# Enable SP Initiated SAML Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002184
FType: Lockout Minutes is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-sp-initiated-saml-authentication

## Description

Use the SP Initiated field in the SAML Identity Providers grid to configure IdPs for SP-initiated SAML authentication. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable SP Initiated SAML Authentication' checkbox. Select an option from the list under 'Enable SP Initiated SAML Authentication'. Click on the 'OK' button at the bottom.
