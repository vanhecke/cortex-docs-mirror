# Enable for Administrator
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002224
FType: For Administrator is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-administrator

## Description

Enables the Print Multiple Payslips task for administrators so you can print multiple payslips for a worker to a single PDF. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Payroll". Go to "Enable for Administrator" select the suitable option Click on "OK" button at the bottom
