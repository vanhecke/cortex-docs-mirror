# Allow access only at specific times
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PIPEDRIVE_ACCOUNT
FID: 160003041
FType: Allow access only at specific times is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-access-only-at-specific-times

## Description

This setting will restrict access to specific time frames, such as company working hours, days or a timezone. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the application. Click on the 'Profile icon' in the top right corner. Click on 'Company Settings'. Click on 'Rules' under the 'Security Center'. Navigate to 'Advanced Rules'. Click on 'Add Time Range' next to 'Allow Access Only at Specific Times'. Enter Access time range based on requirement. Click on 'Add' button.
