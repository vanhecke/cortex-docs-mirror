# Password question requirement
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000124
FType: Password question requirement is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-question-requirement

## Description

The restrictions to place on the password hint's answer. "Cannot contain password" - Restricts the answer from containing the password. Recommended Value: Should be equal to [ Cannot contain Password ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Select the suggested value from the 'Password question requirement' drop down. Click 'save' at the bottom of the table.
