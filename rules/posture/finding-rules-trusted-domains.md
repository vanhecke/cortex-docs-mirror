# Trusted domains
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002796
FType: Trusted domains is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/trusted-domains

## Description

This setting lets a user enter one or more domains to allow iframe embedding and Cross-Origin Resource Sharing (CORS). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on the 'Login & Security Policy' option. Navigate to 'Trusted domains'. Enter the suggested value in the 'Allowed Domain' textbox. Click on the 'Save' button.
