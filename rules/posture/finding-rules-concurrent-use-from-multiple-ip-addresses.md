# Concurrent Use from Multiple IP Addresses
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002856
FType: Concurrent Use from Multiple IP Addresses is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/concurrent-use-from-multiple-ip-addresses

## Description

Concurrent use of a device from multiple locations can indicate that an account is being accessed by another user and therefore compromised. Define what measures Syncplicity should take when concurrent use of a device from multiple locations is detected. Recommended Value: Should be equal to [ Detective Response ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Settings'. Click on 'Concurrent Use from Multiple IP Addresses' under the 'Account Configuration' section. Select the suggested value for 'Concurrent Use from Multiple IP Addresses'. Select 'The user and administrators' for 'Do not disable the user account Send email notification to'. Click on the 'Save' button.
