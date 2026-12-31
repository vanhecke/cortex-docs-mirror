# Ensure modern authentication for SharePoint applications is required
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000633
FType: Modern authentication for SharePoint applications is required is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-modern-authentication-for-sharepoint-applications-is-required

## Description

Ensure modern authentication for SharePoint applications is required to enhance security by using stronger, more secure authentication methods. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Microsoft 365 Admin Center: Go to SharePoint Admin Center. Expand the Policies section then select Access control. Select Apps that don't use modern authentication. Select the radio button for Block access. Click Save.
