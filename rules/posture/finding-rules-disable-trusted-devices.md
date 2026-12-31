# Disable Trusted Devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002193
FType: Trusted Devices is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-trusted-devices

## Description

Opts out of the trusted devices feature for the tenant. Workday automatically enables trusted devices in the tenant. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Disable Trusted Devices' checkbox. Select an option from the list under 'Disable Trusted Devices'. Click on the 'OK' button at the bottom.
