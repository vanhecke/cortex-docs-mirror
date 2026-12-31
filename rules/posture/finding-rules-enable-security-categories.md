# Enable Security Categories
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002236
FType: Security Categories is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-security-categories

## Description

Displays a Security Category prompt on these tasks, enabling you to restrict access by security category segment: 1.Create Course Create Program 3.Edit Course 4.Edit Program. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Enable Security Categories" select the suitable option Click on "OK" button at the bottom
