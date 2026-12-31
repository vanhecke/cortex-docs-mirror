# Restrict Constrained Security Groups Access to External Payroll Documents
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002234
FType: Constrained Security Groups Access to External Payroll Documents is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-constrained-security-groups-access-to-external-payroll-documents

## Description

Enables you to limit the access of constrained role-based security groups to workers' external payroll documents based on pay group or organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Restrict Constrained Security Groups Access to External Payroll Documents" select the suitable option Click on "OK" button at the bottom
