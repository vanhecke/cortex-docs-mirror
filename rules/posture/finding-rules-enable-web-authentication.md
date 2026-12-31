# Enable Web Authentication
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002180
FType: Password Must Contain Special Characters is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-web-authentication

## Description

Enables you to specify web authentication as an allowed authentication type on authentication policies. With web authentication enabled, your users can enroll in and use web authentication for passwordless sign in to Workday on supported web browsers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Web Authentication' checkbox. Select an option from the list under 'Enable Web Authentication'. Click on the 'OK' button at the bottom.
