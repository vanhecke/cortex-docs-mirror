# Limit Sharing by Domain
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001439
FType: Limit Sharing by Domain is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/limit-sharing-by-domain

## Description

If you want to limit the sharing of this site by domain, select the Limit sharing by domain check box by expanding Advanced settings for external sharing, and add the domains that you want to allow or block. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on sharing. Select suggested value for 'Limit Sharing by Domain' checkbox. Click on 'Save' button.
