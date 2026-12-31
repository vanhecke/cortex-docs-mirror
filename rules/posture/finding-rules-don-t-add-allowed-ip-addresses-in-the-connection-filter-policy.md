# Don't add allowed IP addresses in the connection filter policy
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000452
FType: Don't add allowed IP addresses in the connection filter policy is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/don-t-add-allowed-ip-addresses-in-the-connection-filter-policy

## Description

Avoid adding allowed IP addresses in the connection filter policy to maintain strict security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Open Anti-spam policies page in Microsoft 365 Defender portal Remove all allowed IP addresses from the default connection filter policy
