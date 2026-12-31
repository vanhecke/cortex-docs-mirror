# Enable Prism Dataset View History
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002218
FType: Prism Dataset View History is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-prism-dataset-view-history

## Description

Captures dataset view history data in the audit log. Use this data with the Workday-delivered Dataset View History report. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Reporting and Analytics". Go to "Enable Prism Dataset View History" select the suitable option Click on "OK" button at the bottom
