# Enforce password for public filters and reports
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002556
FType: Password for public filters and reports is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-password-for-public-filters-and-reports

## Description

If enabled, users will be required to set a password when creating or updating a public filter or report. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Enforce password for public filters and reports' section. Toggle the 'Enforce password for public filters and reports' to the suggested value.
