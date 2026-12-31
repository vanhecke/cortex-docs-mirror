# Enable Access to Report Run History
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002217
FType: Access to Report Run History is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-access-to-report-run-history

## Description

Select to capture report run history data for your organization. Includes Workday-delivered and Report Writer custom reports. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Reporting and Analytics". Go to "Enable Access to Report Run History" select the suitable option Click on "OK" button at the bottom
