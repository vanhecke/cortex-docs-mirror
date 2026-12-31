# OAuth 0 Clients Enabled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002182
FType: Failed Signon Attempts Before Lockout is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/oauth-0-clients-enabled

## Description

Enables OAuth 0 clients to access the Workday API for your tenant. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'OAuth 0 Clients Enabled' checkbox. Select an option from the list under 'OAuth 0 Clients Enabled'. Click on the 'OK' button at the bottom.
