# Data sharing opt-out
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHOPIFY_INSTANCE
FID: 160002819
FType: Data sharing opt-out is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/data-sharing-opt-out

## Description

Data sharing opt-out allows customers in specific regions to opt out of data sharing with Shopify and its analytics/marketing systems. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on Settings at bottom left. Click on 'Customer privacy'. Navigate to 'Privacy policy'>> Data sharing opt-out page Change setting 'Use automated Setting' as per recommandation.
