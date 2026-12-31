# Password expiry
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PIPEDRIVE_ACCOUNT
FID: 160003038
FType: Password expiry is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiry-pipedrive-account-3cbfc0ac-5705-4e4a-b22a-18d9a6ddcb53

## Description

The password expiry setting determines the period of time (in days) that a password can be used before the system requires the user to change it. Recommended Value: Should be equal to [ Every 90 days ]

## Remediation

Remediation Instructions: Log in to the application. Click on the 'Profile icon' in the top right corner. Click on 'Company Settings'. Click on rules under the 'Security Center'. Navigate to 'Password Expiration and Reuse'. Select a suggested value from the drop-down of the 'Password expires'. Click on 'Preview and enforce' button.
