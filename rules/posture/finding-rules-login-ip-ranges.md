# Login IP ranges
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000756
FType: Login IP ranges is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/login-ip-ranges

## Description

This setting specifies IP ranges from which administrators can access the dashboard and dashboard API. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to the 'Security' section. Select the 'Limit Dashboard and Dashboard API access to these IP ranges' checkbox. Enter suggested values in the 'Enter one range of IP addresses per line' textbox. Click on the 'Save' button from the pop-up window at the bottom right corner.
