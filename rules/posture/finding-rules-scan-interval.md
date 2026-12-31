# Scan Interval
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: AUTOMOX_ORGANIZATION
FID: 160002999
FType: Scan Interval is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/scan-interval

## Description

The scan interval indicates how often Automox re-inventories a device for hardware, software, system information, and available patches. Recommended Value: Should be equal to [ 24 Hour ]

## Remediation

Remediation Instructions: Login to 'Automox' application Click on 'Manage' dropdown on top menu Click on 'Groups' Edit group Select recommended option for setting for 'Scan Interval'
