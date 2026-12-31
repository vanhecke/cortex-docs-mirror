# IP based Access Restriction
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003001
FType: IP based Access Restriction is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ip-based-access-restriction

## Description

This setting blocks IP addresses other than the ones added to the list. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the gear icon of 'Settings' from the extended left panel. Navigate to the 'IP-based Access Restrictions' section. Enter the IP address or range in the 'Active configuration' textbox. Click the 'Save' button.
