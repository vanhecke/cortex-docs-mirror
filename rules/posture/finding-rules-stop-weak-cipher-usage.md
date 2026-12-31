# Stop weak cipher usage
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000312
FType: Stop weak cipher usage is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/stop-weak-cipher-usage

## Description

Stop weak cipher usage, Enhances security by preventing the use of weak ciphers for encryption. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities. Research why the identified clients and servers are using weak ciphers. Remediate the issues and disable use of RC4 and/or other weak ciphers (such as DES/3DES). To achieve a full score, you must remediate all exposed entities.
