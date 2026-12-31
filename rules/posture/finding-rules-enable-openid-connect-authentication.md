# Enable OpenID Connect Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002189
FType: OpenID Connect Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-openid-connect-authentication

## Description

Enables OpenID Connect for your tenant so that your OIDC provider can validate user credentials. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable OpenID Connect Authentication' checkbox. Select an option from the list under 'Enable OpenID Connect Authentication'. Click on the 'OK' button at the bottom.
