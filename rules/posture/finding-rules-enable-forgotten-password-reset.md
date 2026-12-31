# Enable Forgotten Password Reset
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002177
FType: Password Must Contain Uppercase Characters is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-forgotten-password-reset

## Description

Enables users to reset their password through the Forgot Password link on the sign-in to Workday page. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Forgotten Password Reset' checkbox. Select an option from the list under 'Enable Forgotten Password Reset'. Click on the 'OK' button at the bottom.
