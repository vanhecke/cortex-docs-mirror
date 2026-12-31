# Password reuse
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PIPEDRIVE_ACCOUNT
FID: 160003039
FType: Password Reuse is misconfigured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reuse-pipedrive-account-ee859ac2-66a6-4689-8963-3319ccedd863

## Description

The password reuse setting determines the number of unique new passwords that must be associated with a user account before an old password can be reused. Recommended Value: Should be equal to [ Forbid current and one previous ]

## Remediation

Remediation Instructions: Log in to the application. Click on the 'Profile icon' in the top right corner. Click on 'Company Settings'. Click on 'Rules' under the 'Security Center'. Navigate to 'Password Expiration and Reuse'. Select a suggested value from the drop-down of 'Password Reuse'. Click on 'Preview and enforce' button.
