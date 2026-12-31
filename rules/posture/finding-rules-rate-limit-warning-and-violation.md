# Rate limit warning and violation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000094
FType: Rate limit warning and violation monitoring is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/rate-limit-warning-and-violation

## Description

Warnings are triggered when the organization's rate limit usage exceeds the threshold. Currently, the threshold is set at 60% for API products and at 90% for workforce products. Violations occur when the organization's rate limit usage reaches 100%. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit," then go to the Global notifications. Checkbox: rate limit warning and violation. Click "Save".
