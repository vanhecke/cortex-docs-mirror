# Enable Coordination of Events for the Change Benefits Web Service
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002229
FType: Coordination of Events for the Change Benefits Web Service is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-coordination-of-events-for-the-change-benefits-web-service

## Description

Reprocesses future events created through Workday, instead of an EIB or integration, if an earlier event is created using the Change Benefits web service. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Enable Coordination of Events for the Change Benefits Web Service" select the suitable option Click on "OK" button at the bottom
