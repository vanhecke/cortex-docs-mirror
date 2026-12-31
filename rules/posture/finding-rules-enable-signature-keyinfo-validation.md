# Enable Signature KeyInfo Validation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002188
FType: Signature KeyInfo Validation is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-signature-keyinfo-validation

## Description

Workday compares the optional SAML keyInfo element in incoming SAML messages with the stored SAML public key of your tenant. If the values don't match, Workday rejects the authentication request and records an error message on the Signons and Attempted Signons report. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Signature KeyInfo Validation' checkbox. Select an option from the list under 'Enable Signature KeyInfo Validation'. Click on the 'OK' button at the bottom.
