# Allow access for specific IP addresses
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PIPEDRIVE_ACCOUNT
FID: 160003040
FType: Allow access for specific IP addresses is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-access-for-specific-ip-addresses

## Description

This setting allows to whitelist IPs to access Pipedrive from specific locations. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log in to the application. Click on the 'Profile icon' in the top right corner. Click on 'Company Settings'. Click on 'Rules' under the security center. Navigate to 'Advanced Rules'. Click on Add 'IP Address' next to 'Allow Access Only For Specific IP Addresses'. Enter 'IP' which needs to be whitelisted based on scenario of the setting. Click on 'Add' button.
