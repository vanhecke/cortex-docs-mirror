# Password contains at least one special character
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PIPEDRIVE_ACCOUNT
FID: 160003036
FType: Password contains at least one special character is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-contains-at-least-one-special-character

## Description

This setting allows the user to use at least one special character. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the application. Click on the 'Profile icon' in the top right corner. Click on company settings. Click on rules under the 'Security Center'. Navigate to 'password strength'. Select the suggested value for the checkbox next to 'At least one special character'. Click on 'Preview and enforce' button.
