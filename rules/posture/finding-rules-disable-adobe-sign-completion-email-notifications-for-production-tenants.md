# Disable Adobe Sign Completion Email Notifications for Production Tenants
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002215
FType: Adobe Sign Completion Email Notifications for Production Tenants is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-adobe-sign-completion-email-notifications-for-production-tenants

## Description

Select to suppress email notifications when someone signs a document using Adobe Sign. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Disable Adobe Sign Completion Email Notifications for Production Tenants" select the suitable option Click on "OK" button at the bottom
