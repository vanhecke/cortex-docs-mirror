# Switch on Data Entry Check everywhere
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002225
FType: Switch on Data Entry Check everywhere is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/switch-on-data-entry-check-everywhere

## Description

When enabled, Workday tracks trends in payroll input, identifies any payroll input outliers that are either above or below the average amounts typically entered, and notifies you of the discrepancy. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Payroll". Go to "Switch on Data Entry Check everywhere" select the suitable option Click on "OK" button at the bottom
