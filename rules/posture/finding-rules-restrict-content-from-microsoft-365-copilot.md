# Restrict content from Microsoft 365 Copilot
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001436
FType: Content from Microsoft 365 Copilot is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-content-from-microsoft-365-copilot

## Description

Restrict this site's content from appearing in Microsoft 365 Copilot, SharePoint agents, and organization-wide search results. When this setting is on, content will only be discoverable through the site's search box by groups with access. Recommended Value: Should be equal to [ On ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on Edit then settings. Select suggested value for 'Restrict content from Microsoft 365 Copilot' checkbox. Click on 'Save' button.
