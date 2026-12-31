# Bypass Login Redirect for New Accounts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160001686
FType: Minimum Password Length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/bypass-login-redirect-for-new-accounts

## Description

When enabled, Workday sends the new Workday account emails with the login redirect URL to new hires and rehires. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select the suggested value for the 'Bypass Login Redirect for New Accounts' checkbox. Select an option from the list under 'Bypass Login Redirect for New Accounts'. Click on the 'OK' button at the bottom.
