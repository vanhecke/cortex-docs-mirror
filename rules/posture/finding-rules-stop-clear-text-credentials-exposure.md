# Stop clear text credentials exposure
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000297
FType: Stop clear text credentials exposure is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/stop-clear-text-credentials-exposure

## Description

Prevent the exposure of clear text credentials, such as passwords or API keys, in configuration files, logs, or network traffic to avoid unauthorized access or compromise. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities. Research why those entities are using LDAP in clear text. Remediate the issues and stop the exposure. After confirming remediation, we recommend you configure the requirement of domain controller level LDAP signing. To achieve a full score, you must remediate all exposed entities.
