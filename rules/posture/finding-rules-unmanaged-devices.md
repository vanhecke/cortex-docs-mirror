# Unmanaged devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001428
FType: Unmanaged devices is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/unmanaged-devices

## Description

You can block or limit access to SharePoint and OneDrive content from unmanaged devices (those not hybrid AD joined or compliant in Intune). You can block or limit access for: All users in the organization or only some users or security groups. All sites in the organization or only some sites. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Unmanaged devices' settings. Select the suggested value for 'Unmanaged devices'. Click on the 'Save' button
