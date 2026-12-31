# IP Range Restrictions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CONVO_ORGANIZATION
FID: 160002600
FType: IP Range Restrictions is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ip-range-restrictions

## Description

Enforces access by allowing listed IPs to the office network or VPN. Users who try to log in to the organization network from outside this IP range will be denied login. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' at the top right corner. Click on the 'Settings' option. Click on 'Security' from the left panel. Click on the 'IP Range Restrictions' tab. Enter the suggested value in 'IP Range Restrictions' textbox. Click on the 'Define range' button.
