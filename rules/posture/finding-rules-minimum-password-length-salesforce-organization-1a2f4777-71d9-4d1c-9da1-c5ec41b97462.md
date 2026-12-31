# Minimum password length
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160001686
FType: Minimum Password Length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-length-salesforce-organization-1a2f4777-71d9-4d1c-9da1-c5ec41b97462

## Description

The minimum number of characters required for a password. The number can contain from 5 to 50 characters. Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Input the suggested value in the 'Minimum password length' box. Click 'save' at the bottom of the table.
