# Always allow access from Celonis network
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003002
FType: Always allow access from Celonis network is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/always-allow-access-from-celonis-network

## Description

This setting configures the access permission from Celonis network. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the gear icon of 'Settings' from the extended left panel. Navigate to the 'IP-based Access Restrictions' section. Toggle the 'Always allow access from Celonis network' to the suggested value. Click the 'Save' button.
