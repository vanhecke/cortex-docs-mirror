# Enable Login / API Allowlist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002085
FType: Login / API Allowlist is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-login-api-allowlist

## Description

If enabled, access to Sumo Logic is granted only to IPs/CIDRs added to the allowlist. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Service allowlist' settings tab. Enter the IP Address and CIDR under the 'IP Address or CIDR' text box. Click on 'Add' button. Select the suggested value for the 'Enable Login / API Allowlist' checkbox.
