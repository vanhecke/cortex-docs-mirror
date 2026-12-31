# Block Public Internet Access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003122
FType: Public Internet Access is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-public-internet-access

## Description

For extra security, block access to your Fabric tenant via the public internet. This means people who don't have access to the Private Link won't be able to get in. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Allow 'Block Public Internet Access' under Advance networking settings Choose the toogle button according to the suggested recommended value .
