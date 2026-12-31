# IP based login control
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: IDRIVE_ORGANIZATION
FID: 160002656
FType: IP based login control is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ip-based-login-control

## Description

IP-based login control allows controlling application account access to the specific IP addresses, range of IP addresses, or subnets. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'management console' at the bottom left corner. Click on the 'Settings' option from the left panel. Click on the 'Security' tab. Navigate to the 'IP-Based Login Control' section. Click on the button as per the suggested value. Enter the IP address in the text area. Click on the 'Submit' button.
