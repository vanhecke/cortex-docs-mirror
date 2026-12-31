# Enable Attachments
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002209
FType: Attachments is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-attachments

## Description

Select to enable users in specified security groups to upload attachments from the business process toolbar for all business processes for which Workday has configured attachments. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Enable Attachments" select the suitable option Click on "OK" button at the bottom
