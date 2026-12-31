# IP restrictions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002801
FType: IP restrictions is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ip-restrictions-sharefile-account-b514fb35-45a8-46a7-96ad-b5d89cd68856

## Description

Use IP restrictions to restrict where users can sign in to your Citrix Content Collaboration account. Contact Citrix Support to set IP restrictions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Login & Security Policy'. Navigate to 'IP restrictions'. Configure the setting as per the suggested value.
