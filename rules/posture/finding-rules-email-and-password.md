# Email and password
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INTERCOM_ACCOUNT
FID: 160003024
FType: Email and password is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-and-password

## Description

Require your teammates to sign in to Intercom through Email and Password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' at the bottom left corner. Click on the 'Workspace' dropdown from the extended left panel. Click on 'Security'. Navigate to 'workspace' tab. Navigate to the 'Authentication methods' section. Select the suggested value for the 'Email and password' toggle button. Note: Email and Password activate in UI only when we enable 'Google sign in'.
