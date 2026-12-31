# Allowed IP Addresses For API key
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: COUCHBASE_ORGANIZATION
FID: 160000871
FType: Allowed IP Addresses For API key is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allowed-ip-addresses-for-api-key

## Description

configure a list of allowed IP addresses for your API key to restrict API access. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the upper right corner. Click on 'Organizations'. Click on the 'Organization name'. Click on 'Settings' tab. Click on 'API Keys' under 'Security' section. Change 'Allowed IP Addresses' Setting for as per suggested value.
