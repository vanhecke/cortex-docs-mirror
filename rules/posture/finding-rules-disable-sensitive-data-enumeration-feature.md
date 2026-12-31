# Disable Sensitive Data Enumeration Feature
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002192
FType: Sensitive Data Enumeration Feature is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-sensitive-data-enumeration-feature

## Description

signs out all sessions and locks user accounts that repeatedly access these sensitive data groups over a short period of time. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Disable Sensitive Data Enumeration Feature' checkbox. Select an option from the list under 'Disable Sensitive Data Enumeration Feature'. Click on the 'OK' button at the bottom.
