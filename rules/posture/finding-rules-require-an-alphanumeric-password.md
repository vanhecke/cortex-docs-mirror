# Require an alphanumeric password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001385
FType: Alphanumeric password is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-an-alphanumeric-password

## Description

This setting requires that a password contains numeric and non-numeric characters. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Require an alphanumeric password'. Click on 'Save'.
