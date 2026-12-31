# Lockout effective period
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000123
FType: Lockout effective period is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-effective-period

## Description

The duration of the login lockout. Recommended Value: Should be one of these values: [ 30 Minutes ], [ 60 Minutes ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Select the suggested value from the 'Lockout effective period' drop down. Click 'save' at the bottom of the table.
