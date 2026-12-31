# Ensure that Auto-labeling data classification policies are set up and used
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000474
FType: Auto-labeling data classification policies are set up and used is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-auto-labeling-data-classification-policies-are-set-up-and-used

## Description

Set up and use auto-labeling data classification policies to manage and protect sensitive data. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Open Microsoft Purview compliance portal Under Solutions, click Information protection Click on Auto-Labeling tab Ensure that an Auto-Labeling policy exists and is published accordingly Make sure Auto-Labeling policies are published on all of your licensed users and group
