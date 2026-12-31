# Default sharing link type
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001441
FType: Default sharing link type is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/default-sharing-link-type

## Description

Choose the type of link that's selected by default when users share files and folders on this site. Recommended Value: Should be equal to [ Same as organization-level setting ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on sharing. Select suggested value for 'Default sharing link type' checkbox. Click on 'Save' button.
