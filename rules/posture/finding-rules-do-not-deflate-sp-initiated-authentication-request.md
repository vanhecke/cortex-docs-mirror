# Do Not Deflate SP-initiated Authentication Request
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002186
FType: System Users exempt from password expiration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/do-not-deflate-sp-initiated-authentication-request

## Description

Select this check box to ensure that Workday doesn't deflate the message again if the IdP deflates the authentication request message. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Do Not Deflate SP-initiated Authentication Request' checkbox. Select an option from the list under 'Do Not Deflate SP-initiated Authentication Request'. Click on the 'OK' button at the bottom.
