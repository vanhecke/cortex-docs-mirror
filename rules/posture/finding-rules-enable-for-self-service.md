# Enable for Self-Service
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002223
FType: For Self-Service is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-self-service

## Description

Enables the Print Multiple Payslips task for self-service, so a worker can print multiple payslips to a single PDF. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Payroll". Go to "Enable for Self-Service" select the suitable option Click on "OK" button at the bottom
