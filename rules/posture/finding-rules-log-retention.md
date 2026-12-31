# Log retention
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000813
FType: Log retention is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/log-retention

## Description

Duo authentication, telephony, and administrator action log entries are retained indefinitely. Recommended Value: Should be equal to [ Never delete logs ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on the Settings tab in the navigation menu. Select Duo Mobile App from the settings options. Navigate to the Logging section. Select Never delete logs.
