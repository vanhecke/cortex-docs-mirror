# Require a minimum 1 day password lifetime
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000111
FType: Minimum 1 day password lifetime is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-minimum-1-day-password-lifetime

## Description

A password can't be changed more than once in a 24-hour period. This policy applies to all password changes, including password resets by Salesforce admins. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Set the suggested value for the 'Require a minimum 1 day password lifetime' check box. Click 'save' at the bottom of the table.
