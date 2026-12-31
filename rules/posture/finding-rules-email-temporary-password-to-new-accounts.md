# Email Temporary Password to New Accounts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002176
FType: Password Must Contain Alphabetic Characters is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-temporary-password-to-new-accounts

## Description

Generates temporary passwords automatically and emails the password to the new worker instead of requiring new workers to get their temporary password from their Workday administrator. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Email Temporary Password to New Accounts' checkbox. Select an option from the list under 'Email Temporary Password to New Accounts'. Click on the 'OK' button at the bottom.
