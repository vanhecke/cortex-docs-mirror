# Administrators Can Log in as Any User
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000120
FType: Administrators Can Log in as Any User is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/administrators-can-log-in-as-any-user

## Description

Administrators Can Log in as Any User. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Login Access Policies' in the quick find box and go to it. Set the suggested value for the 'Aministrators Can Log in as Any User' check box. Click 'save' at the top of the table.
