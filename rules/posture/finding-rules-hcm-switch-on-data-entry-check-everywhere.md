# hcm - Switch on Data Entry Check everywhere
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002235
FType: hcm - Switch on Data Entry Check everywhere is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hcm-switch-on-data-entry-check-everywhere

## Description

If selected, Workday enables the Data Entry Check (DEC) functionality for HCM. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "hcm - Switch on Data Entry Check everywhere" select the suitable option Click on "OK" button at the bottom
