# Edit misconfigured enrollment agent certificate template (ESC3)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000292
FType: Edit misconfigured enrollment agent certificate template (ESC3) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/edit-misconfigured-enrollment-agent-certificate-template-esc3

## Description

Edit misconfigured enrollment agent certificate template (ESC3) to ensure proper configuration and prevent unauthorized delegation of certificate enrollment rights. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Identify the vulnerable certificate template. Perform at least one of the following possible remediations: Remove enrollment agent EKU. Remove overly permissive enrollment permissions, which allows any user to enroll certificate based on that certificate template. Enable “CA certificate manager approval” requirement.
