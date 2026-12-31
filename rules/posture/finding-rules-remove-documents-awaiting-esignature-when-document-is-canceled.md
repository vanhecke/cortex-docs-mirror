# Remove documents awaiting eSignature when Document is Canceled
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002214
FType: Remove documents awaiting eSignature when Document is Canceled is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-documents-awaiting-esignature-when-document-is-canceled

## Description

Select to remove documents awaiting signature when you cancel or rescind a business process containing a Review Documents step configured for Adobe Sign. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Remove documents awaiting eSignature when Document is Canceled" select the suitable option Click on "OK" button at the bottom
