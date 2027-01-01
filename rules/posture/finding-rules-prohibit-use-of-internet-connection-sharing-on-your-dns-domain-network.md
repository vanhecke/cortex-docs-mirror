# Prohibit use of Internet Connection Sharing on your DNS domain network
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000584
FType: Prohibit use of Internet Connection Sharing on your DNS domain network is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prohibit-use-of-internet-connection-sharing-on-your-dns-domain-network

## Description

Prohibit the use of Internet Connection Sharing on your DNS domain network to prevent users from sharing their Internet connection, which can pose security risks. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
