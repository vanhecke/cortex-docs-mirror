# Sign SP-initiated Authentication Request
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002185
FType: Force Password Reset Upon Login is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sign-sp-initiated-authentication-request

## Description

Workday signs authentication request messages with the private key (x509 Private Key Pair). You need to provide the public key to your SAML providers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Sign SP-initiated Authentication Request' checkbox. Select an option from the list under 'Sign SP-initiated Authentication Request'. Click on the 'OK' button at the bottom.
