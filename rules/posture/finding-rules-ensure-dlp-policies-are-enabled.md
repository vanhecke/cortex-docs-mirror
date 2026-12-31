# Ensure DLP policies are enabled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000316
FType: Ensure DLP policies are is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-dlp-policies-are-enabled

## Description

Ensure DLP policies are enabled, Protects sensitive data by ensuring Data Loss Prevention policies are active. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that at least one Microsoft 365 DLP policy exists in the Microsoft 365 Compliance portal Learn more Learn about data loss prevention Microsoft Docs Create, test, and tune a DLP policy - Microsoft 365 Compliance Microsoft Docs
