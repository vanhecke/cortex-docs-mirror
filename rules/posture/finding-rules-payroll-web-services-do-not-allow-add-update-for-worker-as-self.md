# Payroll Web Services - Do Not Allow Add/Update for Worker as Self
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002222
FType: Payroll Web Services - Do Not Allow Add/Update for Worker as Self is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/payroll-web-services-do-not-allow-add-update-for-worker-as-self

## Description

Prevents workers from uploading payroll input for themselves when they run Enterprise Interface Builder (EIB) integrations using any of these web services: 1.Import Payroll Input. Import Payroll Off-Cycle Payment. 3.Put Payroll Off-cycle Payment. 4.Submit Payroll Input. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Payroll". Go to "Payroll Web Services - Do Not Allow Add/Update for Worker as Self" select the suitable option Click on "OK" button at the bottom
