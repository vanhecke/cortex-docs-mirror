# Publish M365 sensitivity label data classification policies
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000479
FType: Publish M365 sensitivity label data classification policies is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/publish-m365-sensitivity-label-data-classification-policies

## Description

Publish M365 sensitivity label data classification policies to enforce data protection standards. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Open Microsoft Purview compliance portal Under Solutions click Information protection Ensure Labels exist Click on Label policies tab Ensure that a Label policy exists and is published accordingly Make sure Labels are published on all of your licensed users and groups
